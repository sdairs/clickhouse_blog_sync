---
title: "Lessons From Strict Overcommit on Postgres"
date: "2026-12-22T16:34:02.966Z"
author: "Amog Iska"
category: "Engineering"
excerpt: "Strict memory overcommit protects ClickHouse Managed Postgres from the OOM killer, but every process on the VM shares the commit limit. Here is how a Ruby upgrade and preloading pg_tokenizer hit it, and how we fixed both."
---

# Lessons From Strict Overcommit on Postgres

We run ClickHouse Managed Postgres with strict memory overcommit (`vm.overcommit_memory=2`). When an allocation would take the VM over its commit limit, Linux can refuse it up front. In [Why strict memory overcommit matters for Postgres](https://clickhouse.com/blog/strict-memory-overcommit-for-postgres), we explain why we chose this setting and how we tested it. With strict overcommit, only the query that asked for too much memory failed. Under the default policy, Linux killed a backend and every client lost its connection.

The catch is that every program on the VM shares that limit. Even with plenty of RAM free, Linux can refuse to start a new process. We’ve run into a couple of interesting problems as a result.

## How an Ubuntu upgrade ate into our Postgres memory budget

In October, we noticed a couple of our smaller Postgres VMs had stopped reporting metrics while the larger ones were fine. Our collector runs every 15 seconds. On one VM it had been running for 15 minutes without opening a socket.

Looking at the kernel logs, we saw that Linux had refused a 920 MB allocation from the [`pg_stat_ch`](https://github.com/ClickHouse/pg_stat_ch) exporter and another 128 KiB from Ruby. The memory pressure was temporary, but somehow a single failed allocation had stopped metrics collection altogether.

We isolated the issue to Ruby on our smaller VMs running Ubuntu 26.04.

Moving from Ubuntu 22.04 to 26.04 also took us from Ruby 3.0.2 to 3.3.8. To see how much memory Ruby itself needed at startup, we ran this on both images:

<pre><code type='click-ui' language='bash'>
ruby -e 1
</code></pre>

![Peak virtual memory for ruby -e 1: 77 MB on Ruby 3.0.2 vs 472 MB on Ruby 3.3.8, both ~11 MB resident](https://clickhouse.com/uploads/lessons_from_strict_overcommit_on_postgres_image1_hires_5ac9010b68.png)

Both used about 11 MB of RAM, to see where the extra virtual memory was from:

<pre><code type='click-ui' language='bash'>
strace -e trace=mmap ruby -e 'exit'
</code></pre>

Ruby 3.3.8 asked for 384 MiB in a single `mmap`. Linux charged the full amount against the commit limit because the mapping was [private and writable](https://docs.kernel.org/mm/overcommit-accounting.html).

### Could we shrink the mapping?

With the help of the Ubicloud team, we started looking into ways to reduce Ruby’s memory footprint.

We first tried limiting the number of memory arenas glibc could create by setting `MALLOC_ARENA_MAX` to 2 and then 1. Neither made a difference. Switching to `jemalloc` actually increased virtual memory usage from 464 MiB to 480 MiB. We then spent some time tuning Ruby’s garbage collector and managed to go from 463.83 MiB to 463.84 MiB.

While trying to reduce Ruby’s memory footprint, we also managed to reproduce the hang locally. It matched a [known bug in Ruby’s out-of-memory handler](https://bugs.ruby-lang.org/issues/20942), which could cause Ruby to loop indefinitely after a failed allocation. The fix hadn’t made it into Ruby 3.3.8, so we wondered if upgrading Ruby would solve both problems.

Running the same `strace` command on Ruby 4.0.7 gave us our answer. The bug had been fixed, but the 384 MiB allocation was still there.

### Giving Ruby less memory at startup

Looking at Ruby’s [`shape.c`](https://github.com/ruby/ruby/blob/7ad8db2311523bc1af6a97154a65bb56758d8f7a/shape.c#L1245-L1255), we found this comment just below the 384 MiB allocation.

<pre><code type='click-ui' language='c'>
// If mmap fails, then give up on the redblack tree cache.
</code></pre>

So we wrote a launcher that capped Ruby’s address space at 256 MiB during startup. That forced the allocation to fail. Ruby skipped the cache, and we restored the original limit before our script ran.

We configured `systemd` to run the collector every 15 seconds, but hadn’t accounted for a run that never finished. Adding a 60-second startup timeout allowed subsequent scrapes to continue.

With both changes in place, the affected VMs were reporting metrics again without any memory issues.

We also [proposed adding an environment variable](https://bugs.ruby-lang.org/issues/22466) so we could tell Ruby to skip the cache. Six weeks later, [Ruby merged the change](https://github.com/ruby/ruby/pull/19499).

<pre><code type='click-ui' language='bash'>
RUBY_SHAPE_REDBLACK_CACHE=disable
</code></pre>

## How preloading `pg_tokenizer` blocked new connections

In December, we added `pg_tokenizer` to [`shared_preload_libraries`](https://www.postgresql.org/docs/18/runtime-config-client.html#GUC-SHARED-PRELOAD-LIBRARIES) on a 7.5 GiB VM running one of our internal databases. Within seconds of restarting Postgres, new connections started failing.

<pre><code type='click-ui' language='text'>
could not fork new process for connection: Cannot allocate memory
</code></pre>

![After the Postgres restart, committed memory jumped from 1.9 GiB to the 6.5 GiB limit while 4.5 GiB of RAM was still free](https://clickhouse.com/uploads/lessons_from_strict_overcommit_on_postgres_image2_2ad7ad6d23.gif)

On that VM, committed memory had jumped from 1.9 GiB to the 6.5 GiB limit in seconds. The kernel log showed Linux refusing to commit another 276 MiB for a single fork.

By default, `pg_tokenizer` loads the [`llmlingua2`](https://github.com/supervc-stack/pg_tokenizer.rs/blob/0.1.1/src/model/builtin.rs#L21-L25) tokenizer and the [Jieba dictionary](https://github.com/supervc-stack/pg_tokenizer.rs/blob/0.1.1/src/pre_tokenizer/jieba.rs#L75-L77) once at startup. Together, they can take up hundreds of megabytes in the parent Postgres process. When Postgres [forks a process](https://www.postgresql.org/docs/18/connect-estab.html) for a new connection, parent and child share those pages until one writes to them. Linux has to [budget for those copies](https://docs.kernel.org/mm/overcommit-accounting.html#how-it-works) on every fork.

Even with 4.5 GiB free, SSH and `sudo` were failing. We relaxed overcommit long enough to restart Postgres, then moved to a 16 GB VM with `pg_tokenizer` and strict overcommit enabled.

For `pg_tokenizer`, we recommend choosing a higher-memory VM and test it at peak connection count, including idle sessions.

If you rarely use `llmlingua2`, leave `pg_tokenizer` loaded and [skip preloading the model](https://github.com/supervc-stack/pg_tokenizer.rs/blob/0.1.1/src/model/mod.rs#L153-L165). Run this once, then restart Postgres.

<pre><code type='click-ui' language='sql'>
SELECT tokenizer_catalog.remove_preload_model('llmlingua2');
</code></pre>

Connections that never use the model save memory. On the others, the first query that uses it takes longer.

## Why we still recommend strict overcommit

We still run strict overcommit on both of these setups. What we underestimated was how much the software running alongside Postgres could influence the memory budget, even when its actual memory usage appeared negligible.

What’s far more common is a query consuming considerably more memory than you’d expect. And that’s where strict overcommit continues to make a lot of sense. In most cases, Postgres can abort the query that requested too much memory and carry on serving everyone else. Recovering from the kernel killing one of its backends is a much more expensive affair, as every other connection to the database is affected.


---

## Get started with ClickHouse Managed Postgres today

Interested in seeing how ClickHouse Managed Postgres works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?intent=pg&loc=blog-cta-3501-get-started-with-clickhouse-managed-postgres-today-sign-up&utm_blogctaid=3501)

---