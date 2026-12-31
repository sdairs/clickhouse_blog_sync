---
title: "A database written in blood"
date: "2026-12-30T17:27:24.821Z"
author: "Al Brown"
category: "Engineering"
excerpt: "Over the holidays I let a $110/month agent swarm port ClickHouse into an 11-day-old programming language called Blood without reading a single line of code—and four optimizations made it back into ClickHouse C++."
---

# A database written in blood

Over the holidays, I started messing around with a stupid side project.

A company called [Anomaly](https://github.com/anomalyco/blood) had just released a brand-new ~~systems~~ *everything* programming language called [Blood](https://blood-lang.org). I wanted to try it out. I'd already seen plenty of toy projects built in it, so I wanted to throw something much bigger and meatier at it and see what happened. The obvious choice was to port ClickHouse. I called it [BloodHouse](https://github.com/sdairs/bloodhouse).

I did not share this internally at ClickHouse because, although I have worked with databases my entire career, I am not a database engineer, I wouldn't even call myself a software engineer. On top of that, I had no intention of actually reading the code or turning this into a production database. Honestly, I fully expected this to just be embarrassing slop that I'd immediately delete.

Then Alexey Milovidov, the creator of ClickHouse, sent a message in Slack:

![Alexey Milovidov's Slack message about BloodHouse and three ClickHouse PRs](https://clickhouse.com/uploads/alexey_slack_message_d7174c4e36.png)

So here we are (and I have no idea how he found BloodHouse in the first place).

Before we go any further, let's get two disclaimers out of the way.

First, **BloodHouse is not a production database, and it never will be.** ClickHouse is, and will stay, written in C++, backed by years of hardening, security work, and real-world battle scars. BloodHouse has none of that.

Second, **I have not read a single line of the code.** There are 557,529 lines of pure Blood across 331 files, written in 626 commits over a week, and I don't know what Blood syntax even looks like.

This blog is quite long, and covers my AI setup, how BloodHouse was put together, and my general thoughts on AI development and progress. I hope it's worth reading.

## One hundred tiny ducks

I think most people building software with AI right now default to throwing the biggest, most expensive frontier model at every step. Many people use Opus or Astra exclusively, often hoping they can one-shot or at least few-shot things and accomplish whatever they're building in a handful of turns.

Even with frontier models, there's a ceiling to what you can get done in a few turns. They're impressive and can do a lot, just not everything, and the side effect is that **people shrink their vision down to what they can achieve in one shot.**

There was no way I was going to one-shot a port of a massive project like ClickHouse. I wanted to try out this new Blood language and also show what you can actually achieve using a frontier model sparingly, combined with an incredibly cost-efficient, small open-weight model. I did all of this using my personal AI subscriptions, not even the top-tier $200/month plans:

- **The orchestrator - Gemini Neon** running in Antigravity on the $100/month Google AI Ultra tier. I genuinely thought Google was out of the AI race, and Neon came out of nowhere. Anyone in earshot at ClickHouse has been hearing me go on about how fantastic Neon is, and it is truly the best model we have seen in 2026. Neon handled architecture, task decomposition, benchmark analysis, and diff review, and even running around the clock I struggled to exhaust the quota.
- **The worker swarm - DeepSeek v4.1 Flash** running through OpenCode Go ($10/month). DeepSeek is an extraordinary model, and way too many people are sleeping on its price-performance efficiency. For $10 a month in OpenCode Go, you can get shockingly far with it. DeepSeek wrote the Blood code, fought the compiler, fixed tests, and profiled bottlenecks.

To wire the two together, I created a plugin for agy to dispatch and interact with OpenCode workers: [agy-opencode-workers](https://github.com/sdairs/agy-opencode-workers).

I've been banging the drum about this orchestrator-plus-DeepSeek-swarm pattern for a while, and it's nice to see I'm in good company - sounds like the Anomaly team used a similar pattern to create Blood itself! You know the old joke, *would you rather fight one horse-sized duck, or a hundred duck-sized horses?* For ambitious, open-ended engineering, you want the hundred tiny ducks.


<video autoplay="0" muted="0" loop="0" controls="1">
  <source src="https://clickhouse.com/uploads/hundred_tiny_ducks_23c6f4f4ab.mp4" type="video/mp4" />
</video>

*This video (and its audio) was written in Blood and rendered with Anomaly's [Bloodshot](https://github.com/anomalyco/bloodshot) ([source](https://github.com/sdairs/bloodhouse/tree/main/tools/media/bloodshot/bloodhouse_ducks)).*

### What "not reading the code" actually looked like

I did not just open a chat, type *"rewrite ClickHouse in Blood,"* and walk away from my laptop. My MacBook Pro ran 24/7 for five days, and every few hours I'd spend 20 minutes to an hour in front of it reviewing output, asking questions, and challenging results. I wasn't reading the code or digging into the algorithms themselves, just trying to understand what happened and where to push next.

All work on BloodHouse was done using agent swarms, but with no elaborate "software factory", fake project boards, or fancy meta-harnesses. I worked exclusively through Antigravity (its good, just use it. OpenCode would also work.) Building a swarm isn't complex. It really is as simple as just describing it to the orchestrator model.

I also don't type prompts, I voice-dictate everything using [Hex](https://anoma.ly/hex/), opening the mic and talking through everything. Usually I'll work with a single Neon session first to challenge ideas and ground things in reality, and put together a plan for a swarm to work on. 

One quirk I ran into with Neon (as great as it is, and generally much nicer to talk to than Opus) is that it gets dense and jargon-heavy very quickly, which can make it hard to keep everything in your head. Quite often I'd just say:

> *"I'm too stupid to understand this. Explain it more stupidly to me."*

It does a great job of putting things back into plain English, and then I carry on.

### From prescriptive plans to lightweight charters

If you browse the `docs/` [folder](https://github.com/sdairs/bloodhouse/tree/main/docs) in the repo, you can see how my plans changed over the five days. Early on, I worked with Neon and a research swarm to write huge, exhaustive specs before handing them to an implementation swarm. It worked well, but I realised I was being too prescriptive upfront - by the time the first half shipped and hit real tests and benchmarks, assumptions baked into the second half were stale.

Midway through, I switched to short, ~50-line **charters** focused on outcomes instead of the *how* (what I was trying to achieve, what good looked like, exit criteria, areas of focus, and what to ignore). Working with Neon to benchmark and nail down a tight charter, then handing it straight to a DeepSeek swarm to research and build together, was noticeably faster and produced results that were at least as good.

## Five days of hill-climbing to 100M ClickBench

The journey of BloodHouse is roughly in three parts: getting something real working fast, getting distracted by some shiny baubles, and focusing on optimising the foundation.

### Day 1 - zero to 100M ClickBench in ~nine hours

To start with, I was really only thinking of a straight-up port from C++ into Blood (MergeTree and whatever else was needed to get the 43 ClickBench queries working) while trying to limit the scope because ClickHouse is a massive codebase. I gave the swarm an idea of where to focus, and what to ignore (RMT, distributed queries, integrations, etc.)

- **Hours 0-2** - eight parallel branches landed NONE/LZ4/ZSTD block framing, CityHash64/128 and SipHash128, columnar types, a SQL parser, MergeTree Compact parts, an HTTP interface, and a vectorized executor. Within ~70 minutes, `bloodhouse-local` and `bloodhouse-server` were running queries.
- **Hours 5-7** - Once those 43 ClickBench queries passed on small data, curiosity kicked in and I wanted to see whether Parquet and other features could actually work. Instead of worrying about performance yet, I started bolting things on just because it was cool to see if they would work, starting with a native streaming Parquet. I got a bit carried away.
- **Hours 7-9** - Wide MergeTree parts, `KeyCondition` pruning, `PREWHERE` with late materialization, a work-stealing `MergeTreeReadPool`, parallel Parquet ingest, and disk spilling. By 21:11 UTC on Day 1, BloodHouse ingested all 99,997,497 rows and passed 100M ClickBench 43/43 in 115.24 s.

It was slow, over 10× slower than ClickHouse, but it was real, end-to-end, and verified byte-for-byte against ClickHouse 27.1.

From day one, keeping the agents honest was a core premise. LLMs love to cheat on benchmarks, and ClickBench has already had to [remove vibe-coded entries](https://github.com/ClickHouse/ClickBench/pull/2165) that hardcoded per-query plans instead of building a real query engine. Even though ClickBench was my main focus for finding optimisations, BloodHouse ran randomised SQL fuzzing and mutated queries against ClickHouse 27.1 so the engine still had to execute arbitrary plans rather than 43 memorised queries.

From there, I sat down with Neon for a first attempt at profiling, trying to find where the hot paths were and where the latency was actually coming from. The first optimization swarm was a big overnight run - LTO, unboxed arithmetic, SwissTable hash maps, a zero-alloc SIMD regex engine, consolidated per-wave spill files (ending a btrfs directory-lock storm caused by 10,000 tiny spill files), and overflow-safe linear `SUM(a ± c)` decomposition.

By the next morning, 100M ClickBench had dropped from 115.24 s to 15.20 s in-memory (and 16.78 s when capped at 3 GiB of RAM, spilling to disk), with Q29 dropping 243× from 22.2 seconds down to 91.3 ms, and Q28 dropping 8.3× from 9.79 seconds to 1.18 seconds.

### Days 2-4 - playing fair, adding real features, and hitting a wall

On Day 2, I wanted some fun charts to play with (more on how those were rendered in Blood [below](#even-the-visuals-are-written-in-blood)). Looking at the numbers on those charts is actually what made me spot a problem with how I was benchmarking. I had been ingesting the data separately into ClickHouse and BloodHouse and then running queries, except BloodHouse didn't have compaction yet. It was querying 909 uncompacted parts while ClickHouse queried 39 compacted parts.

That led to two decisions. First, actually build background MergeTree compaction, multi-codecs (Delta, T64, DoubleDelta, Gorilla), and `PARTITION BY`. Second, stop muddying query benchmarks with ingest. Inserts can be benchmarked separately, and for queries it makes much more sense to write the data out once through ClickHouse and attach ClickHouse 27.1's exact on-disk parts directly into BloodHouse so the test is purely query performance on identical data.

On ClickHouse's identical 27 ZSTD+T64+Sparse parts (where ClickHouse 27.1 ran in 8.58 s), BloodHouse started at 12.57 s. On ClickHouse's identical single-part LZ4 table (where ClickHouse ran in 5.74 s), BloodHouse started at 10.96 s.

Over Days 3 and 4, I steered the swarm into fleshing out the rest of a real analytical engine:

- **Pure-Blood Arrow & Parquet** - Standalone `packages/arrow` (verified against pyarrow 27.0) and full-spec `packages/parquet` reader/writer with `INTO OUTFILE` and `file()`.
- **Storage durability & ingest** - Atomic `.sql` catalog, 2-phase vertical K-way merge, and open-once parallel Parquet ingest (cutting 100M-row ingest + compaction 4.3×, from 683 s to 158.7 s, using less peak RAM than ClickHouse).
- **Real client compatibility** - Concurrent streaming HTTP with compression, `KILL QUERY`, mid-stream TCP cancellation, 13 `system.*` tables, and supporting the Python `clickhouse-connect` driver.
- **Unified planner & parallel execution** - Replaced the early legacy planner with a proper AST → QueryTree → LogicalPlan → PhysicalPlan pipeline (`bh_plan`), added morsel-driven parallel lanes, external merge-sort `ORDER BY`, spillable `DISTINCT`/`LIMIT BY`, parallel Grace Hash `JOIN` and `ASOF JOIN`, parallel O(N) `WINDOW` functions with `QUALIFY`, and `TopKKeyGate` pushdown (which dropped Q17 from 533.9 ms / 3,045 MiB down to 72.5 ms / 90 MiB).

### What went wrong along the way

Letting hundreds of agent runs loose on a database codebase is messy. They over-engineer things, introduce regressions, and occasionally fool themselves unless you put guardrails in place.

- **Agents reverting their own "clever" optimizations** - On Day 2, a swarm merged L2 sub-batching, benchmarked it, realized it hurt, and ripped it back out 34 minutes later. Right after that, they reverted a hash table change and restored SIMD SwissTable. Earlier they had deleted `MapCache` because caching was slower than decoding directly, and later they ditched `mmap` on files over 16 MiB because `mmap_lock` and TLB churn were costing more than `pread`.
- **Classic performance regressions** - Swapping out a SwissTable set for a custom `U64FlatSet` with separate `slots` and `keys` arrays doubled cache misses per probe and regressed Q4 from 1,003 ms to 1,625 ms. Setting a 1-mark morsel floor on wide scans caused worker threads to repeatedly re-decompress the same compressed blocks, regressing Q22 and Q23 until the floor was raised to 4 marks and scan stripes were aligned to compressed block boundaries.
- **Blowing past the memory cap by 2×** - When capped at 3 GiB of RAM (to test disk spilling), peak memory usage initially hit 6.37 GiB from four compounding bugs (loading all 18 workers' spills at once, decoding every wave before merging, holding up to 324 worker-buckets live, and burning 16.5% CPU LZ4-compressing temp spill already served from page cache). Fixing all four eventually brought peak memory down to 2.91 GiB.
- **When a no-regression rule backfires** - I told the swarms they could rip out and rewrite anything, with one strict rule that nothing could regress (no breaking queries that used to work, and no stopping on a slower query - iterate or roll back). That worked great until an early run marked some unrunnable queries as passing. Later swarms spotted the mistake, but wouldn't fix it because turning a "pass" into a "fail" violated the no-regression rule. I had to update the policy to explicitly allow turning bogus passes back into failures (Code: 48), which immediately removed 34 to 71 misclassified tests per suite.
- **Cutting dead ends agents won't let go of** - At one point the swarm added Profile-Guided Optimization (PGO), and it actually made 100M ZSTD+T64 *slower* (13.59 s vs 12.54 s). Even so, the agents kept trying to optimise PGO alongside non-PGO and running benchmarks for both variants on every pass. It was pure wasted effort, so I told them to drop it and added a rule to not explore PGO.

## You can't optimize what agents can't see

By late Day 4, BloodHouse was a remarkably complete engine, and yet its 100M ZSTD+T64 ClickBench total was 12.54 s, practically identical to Day 2's 12.57 s.

I ran several optimisation passes, and agents kept finding little things here and there to tweak, but nothing actually moved the needle. I ended up just asking Neon along the lines "Performance isn't improving. Are we able to profile as deeply as we need? What aren't you able to see that we need?" and just investigating what observability we had into the engine.

The early tracing skeleton had dead and miswired timers, `prewhere` was double-counting I/O, `io_read` lumped actual disk reads, `mmap` faults, codec decompression, and column decoding into one bucket, worker-thread allocations were invisible because only the coordinator thread was measured, and there was no way to see the difference between coordinator wall time and summed 18-worker CPU time or thread skew.

So on Day 5 I stopped optimizing and dedicated a batch of work entirely to observability:

- A zero-overhead-when-disabled `TraceLevel` (Off / Stages / Operators) with stack-local per-worker counters merged once on exit.
- 15 exclusive, non-overlapping stage timers (parse, plan, key_prune, io_read, decompress, decode, prewhere, filter, project, aggregate, spill, topk_sort, join, window, format).
- Coordinator wall time vs. summed worker CPU, min/max worker duration, effective parallelism, worker skew ratio, per-worker heap allocations, buffer copies, and 20 dense `PE_*` cache/block profile events.
- Full `EXPLAIN ANALYZE` (and `EXPLAIN ANALYZE json = 1`) printing an aligned `OperatorProfile` tree across all 15 physical plan operators, plus a 24-column `system.processors_profile_log`.

This made a huge difference, the amount of detail available when profiling and digging into query performance was night and day. After landing observability, the next optimisation passes were able to drop 100M ZSTD+T64 from 12.54 s down to 7.97 s, and 1-part LZ4 dropped from 11.78 s down to 6.40 s.

Some examples of bottlenecks `EXPLAIN ANALYZE` handed straight to the swarm:

1. `EXPLAIN ANALYZE` showed Q08 had 11.89× worker skew and 274 threads spawned inside nested parallel loops. Switching to pair-hash partitioning and bounded atomic worker pools cut skew to 1.89×, threads to 36, aggregation CPU by 28%, and wall time from 326.8 ms to 242.8 ms.
2. Q39 was running at 1.71× effective parallelism on an 18-core machine while holding 2.05 GiB of heap because high-cardinality single-level merges weren't being promoted to parallel merge. Promoting merges above 131k groups to a 256-bucket parallel merge jumped parallelism to 9.61×, cut heap to 524 MiB, and dropped wall time from 274.1 ms to 80.9 ms.
3. Running `EXPLAIN ANALYZE` across all 43 queries on LZ4 exposed 50.03 million heap allocations, 20.21 million buffer copies, and 7.96 seconds of summed worker I/O wait, with Q23 alone burning 14 million allocations while global mutexes on `ReadMapCache` and `FdCache` throttled warm scans. Sharding caches, adding single-flight `MarksCache`, `SelectionView`, and `HAVING` pre-filtering cut LZ4 allocations -75.9%, buffer copies -95.2%, and I/O wait -55.1%.

### The local numbers (and caveats)

After a few more rounds of aggregation and storage optimisations (L2-adaptive hash tables, sound Bucket Top-K pruning, 4-stage `RadixUniqExact`, and zero-copy Scan → HashAgg), here is where BloodHouse landed on the M5 Max:

![BloodHouse vs ClickHouse 27.1 100M ClickBench totals](https://clickhouse.com/uploads/clickbench_total_c30e4359e0.png)

- **ZSTD+T64+Sparse** (27 identical parts, in-memory)
  - BloodHouse 5.85 s (6.40 GiB)
  - ClickHouse 8.58 s (6.30 GiB)
- **ZSTD+T64+Sparse** (capped at 3 GiB RAM, spilling to disk)
  - BloodHouse 6.98 s (2.70 GiB)
  - ClickHouse 10.05 s (2.89 GiB)
- **LZ4** (1 identical part, in-memory)
  - BloodHouse 5.51 s (6.44 GiB)
  - ClickHouse 5.74 s (6.05 GiB)

*Above numbers were tested against ClickHouse 27.1.*

![Per-query 43 ClickBench scoreboard on identical ZSTD+T64 parts](https://clickhouse.com/uploads/clickbench_43_fee076f647.png)

But benchmarks are always more than just the numbers:

1. The benchmarks shown above is run on a Linux VM running on an M5 Max MacBook. ClickHouse is built to run on all sorts of different hardware, while BloodHouse was built and tuned for this specific VM.
2. The results in the charts above use the local CLI mode (`bloodhouse-local` and `clickhouse local`). BloodHouse is tiny compared to ClickHouse, with nowhere near its complexity or feature set: a 20 MB binary vs a 711 MB binary. Around 20 to 50 ms per query of ClickHouse's totals here is startup overhead. In persistent server mode, where that overhead disappears, BloodHouse runs in 4.11 s vs ClickHouse's 3.85 s.
3. BloodHouse is almost certainly riddled with bugs, security holes, and missing features that make it unusable in reality.

Even with those caveats, getting an agent-written database in an 11-day-old language within 7% of ClickHouse was way beyond what I expected when I started.

### BloodHouse on ClickBench

BloodHouse is now on the official [ClickBench](https://benchmark.clickhouse.com/) leaderboard, and the first run was a great reality check.

BloodHouse was developed entirely inside a Linux VM running in OrbStack on an M5 Max MacBook, so every single test, profile, and optimisation was tuned for that one setup. Production ClickHouse has to be fast everywhere, across x86 and ARM, Linux and macOS, different kernel versions, and massively different hardware profiles. When Alexey first added BloodHouse to ClickBench ([PR #4570](https://github.com/ClickHouse/ClickBench/pull/4570)), running it on real EC2 hardware exposed everything my laptop had hidden. On c6a.4xlarge, BloodHouse ran in 56.17 s hot and 141.38 s cold (15.25 GB on disk) vs ClickHouse's 9.09 s hot and 89.30 s cold (9.04 GB), and concurrent load was awful (0.818 QPS with a 99.8% error rate).

So I spun up an EC2 c6a.4xlarge box and turned the swarms loose on real server hardware for 24 hours.

Under concurrency, BloodHouse was burning through thousands of redundant syscalls per query, hitting Linux's default 1024 open-file limit, and starving its HTTP workers. Fixing those, capping live file descriptors, and adding a heavy-query gate took the concurrent error rate straight to zero. On the storage side, adding ClickHouse-compatible sparse columns, ZSTD compression, and block and condition caches shrank the dataset and cut both cold and hot query times sharply.

On ClickBench, c6a.4xlarge hot runs dropped from 56.17 s to 14.71 s, cold runs dropped from 141.38 s to 87.42 s, disk shrank from 15.25 GB to 9.83 GB, and concurrent load jumped to 2.93 QPS with 0% errors (on c8g.metal-48xl, hot runs fell from 61.18 s to 10.30 s).

![ClickHouse vs BloodHouse on the official ClickBench leaderboard across c8g.metal-48xl, c7a.metal-48xl, and c6a.4xlarge](https://clickhouse.com/uploads/clickbench_official_88637be85e.png)

Two more EC2 rounds followed, as well as an upgrade to Blood 0.0.28, focusing on hot-path string scanning, smarter caching under concurrent load, and high-cardinality aggregations. (The swarm even tried writing a custom pure-Blood ZSTD decoder on x86-64, profiled it, proved Blood's built-in ZSTD library was 1.39× faster, and threw the custom decoder away.)

In my own EC2 c6a.4xlarge runs using the exact ClickBench methodology and default flags, that latest build hits 56.87 s cold, 8.53 s hot, and 4.10 QPS under sustained 10-client concurrency with 0% errors. That run is pending in ClickBench ([PR #4636](https://github.com/ClickHouse/ClickBench/pull/4636)).

![BloodHouse vs ClickHouse on EC2 c6a.4xlarge across cold, hot, concurrent QPS, and disk size](https://clickhouse.com/uploads/clickbench_ec2_c6a_4xlarge_cacf2d7634.png)

Still, keep the reality check in mind. On the massive 192-vCPU metal instances, ClickHouse still beats BloodHouse by 10x. Real database engineering goes far deeper than 43 benchmark queries. 

We may well get to a point where a vibe-coded database is a genuine contender, and that will probably happen eventually, but right now there are still no vibe-coded databases worth your time in production (including BloodHouse.)

## BloodHouse is ported back to ClickHouse?

The most unexpected outcome of this whole project is that ideas from BloodHouse actually made it back upstream. Between the swarm's work on window functions and the ClickBench aggregation work, Alexey opened four PRs porting optimisations from BloodHouse into ClickHouse C++. All four are now merged into 27.1:

1. **[ClickHouse/ClickHouse#147840](https://github.com/ClickHouse/ClickHouse/pull/147840) (Compute window `count` directly from frame bounds)** - Instead of resetting state and walking input blocks for plain/non-nullable `count()`, just subtract the frame boundaries directly (up to 11.5× faster, 275 ms → 24 ms in Alexey's benchmarks).
2. **[ClickHouse/ClickHouse#147841](https://github.com/ClickHouse/ClickHouse/pull/147841) (Update integer window `sum` and `avg` as rows enter and leave)** - Adapts BloodHouse's wrapping integer prefix-sum trick to ClickHouse's streaming model, adding entering rows and subtracting leaving rows while keeping floats on the existing path (up to 2.1× faster, 140.5 ms → 67 ms).
3. **[ClickHouse/ClickHouse#147842](https://github.com/ClickHouse/ClickHouse/pull/147842) (Read numeric `first_value` and `last_value` at frame boundaries)** - Reads the first or last row of a sliding frame directly on non-nullable numbers instead of walking blocks or maintaining aggregate stacks (100.5 ms → 61.5 ms).
4. **[ClickHouse/ClickHouse#148295](https://github.com/ClickHouse/ClickHouse/pull/148295) (Skip repeated empty strings in radix `uniqExact`)** - Compacts `ColumnString` offsets before radix routing on blocks full of empty strings instead of checking each one in the loop (202 ms → 178.5 ms, and 92 ms → 72.5 ms with columns cache enabled).

Since I claimed earlier that I haven't read a single line of Blood, here is `wnav_count_plain` from `packages/bh_exec/bh_exec_window_nav.blood`, the exact function Alexey linked in [PR #147840](https://github.com/ClickHouse/ClickHouse/pull/147840). Pasting this into this post is literally the first time I've looked at it.

```blood
priv fn wnav_count_plain(bounds: WinFrameBounds) -> bh_types.ColumnData {
    let plen = bounds.starts.len()
    let plen_i = plen.to_i64()
    let out: Vec<u64> = Vec.with_capacity(plen)
    let p = 0u64
    while p < plen {
        let s = bounds.starts[p]
        let e = bounds.ends[p]
        if s >= 0i64 && e >= s && e < plen_i {
            out.push((e - s + 1i64).to_u64())
        } else {
            out.push(0u64)
        }
        p += 1u64
    }
    .UInt64(out)
}
```

### Throwaway ports as an R&D sandbox

ClickHouse is the most popular open-source OLAP database in the world. Thousands of teams depend on it in production. While ClickHouse ships at an astonishing pace, it *has* to stay disciplined around backwards compatibility, security, stability, thousands of edge cases, and a huge C++ codebase that cannot just be torn apart on a whim.

A silly port like BloodHouse has none of that weight. Nobody is running it in production. There is no legacy to preserve and no backwards compatibility to break.

That gives you a completely different kind of playground. You can let agents rip, run wild hypotheses, refactor aggressively, benchmark continuously against ClickHouse itself, and accept that a lot of what they try will be complete garbage. Every now and then, buried inside the chaos, they land on something clean, inventive, and genuinely useful. And then a real ClickHouse engineer can take that proven idea and port it cleanly into production C++.

## Designing languages for agents (and a challenge to Rust)

Let's step back from databases for a minute.

Blood ([anomalyco/blood](https://github.com/anomalyco/blood)) was created by [Kit Langton](https://github.com/kitlangton) and the team at Anomaly, and first published on GitHub on December 12, 2026, eleven days before BloodHouse's first commit. There is zero chance it is in any model's training weights. Massive credit to Kit and Anomaly for having the ambition to try something new. Eleven days after launch, models that had never seen a single line of Blood during training picked it up cold, wrote over half a million lines of pure Blood and built something database-ish that holds its own against ClickHouse.

Yes, Blood leans on familiar ideas from Rust, Go, and Zig. And no, Blood's runtime performance isn't magic you couldn't achieve in C, C++, or Rust if you knew what you were doing. Blood just makes sane performance defaults easy to hit out of the box.

What *is* remarkable is the agent experience Kit and Anomaly built into the language and CLI from day one. Getting agents to work this consistently with something brand new isn't easy. Normally new tooling is a bit iffy while it waits for examples to accumulate in model training data, and none of that has happened in 11 days. That comes down to genuinely thoughtful design.

We are entering a world where a huge amount of code is written by agents, and increasingly not even read line-by-line by humans. You don't have to think that's a good future to recognize that *if* this is where software engineering is heading, **designing for agents matters.**

### Even the visuals are written in Blood

Because Blood ships visual and audio tooling out of the box as an *everything* language, I wanted to try that side of it too. I handed the swarm the box art for *Hexen II* (a game I played as a kid, was terrible at and never got very far, but has stuck in my head) and told them to match it. Everything in `tools/media/`, the banner, the ClickBench charts, and the launch video below, music and all, is Blood code rendered straight out of the language.


<video autoplay="0" muted="0" loop="0" controls="1">
  <source src="https://clickhouse.com/uploads/bloodhouse_launch_aad5e26a7f.mp4" type="video/mp4" />
</video>

*This video is written in Blood, too ([source](https://github.com/sdairs/bloodhouse/tree/main/tools/media)).*

### A letter to Rust

I write [`clickhousectl`](https://github.com/ClickHouse/clickhousectl) in Rust. I write various side projects in Rust. I genuinely like Rust, and I think it is a great language for coding agents.

But Rust is not perfect. One thing that constantly drives me mad is disk space.

I have blown up my disk more times than I can count. You could say, *"Al, that's a skill issue, just clean up your caches."* Maybe. Except the agents are writing most of this software now, and the agents blow up my disk too. I shouldn't have to babysit disk usage, the toolchain should be helping me here. (This has not been a problem at all with Blood.)

I don't know what Blood's long-term future is. It's pre-alpha, unaudited, and very young. Maybe Blood grows into a genuine production language for the agent era. Or maybe it doesn't.  Maybe instead it just pushes ecosystems like Rust to adopt better agent ergonomics like cleaner caches, built-in profiling and regression gates, and tighter agent-native CLI surfaces.

Honestly, it's up to the Rust community whether they take lessons from experiments like Blood or reject them. Either way, developers win. Either Rust gets even better for agents, or Blood finds its own community and users.

## Mix your models, think bigger, and keep breaking things

If I had to boil the AI side of this experiment down to one piece of advice, it's to **look outside the frontier, and stop going for one horse-sized duck.**

Six months ago, my setup was GPT 5.6 orchestrating DeepSeek. Three months ago, it was Opus 5.5 orchestrating DeepSeek. Today, it's Gemini Neon + DeepSeek v4.1 Flash (okay, there's a bit of a theme here with DeepSeek).

That's also why we need a healthy ecosystem that includes open models. **Pairing a sharp orchestrator with cheap worker models is how you unlock ambitious projects,** and open models help to make ambition accessible to everyone.

## Wrapping up

BloodHouse will never be a production database, though I do plan to keep pushing it as a hobby project to see how far it can go without me ever reading a line of the code, and maybe turn up a few more optimisations that can make it back into ClickHouse along the way. If you want a proper real-time analytics OLAP database you can run in production, use ClickHouse. You can [sign up for ClickHouse Cloud](https://clickhouse.com/cloud) and get $300 in free credits.

If you want to have a poke around BloodHouse:
- **BloodHouse:** [github.com/sdairs/bloodhouse](https://github.com/sdairs/bloodhouse)
- **The ClickHouse PRs:** [#147840](https://github.com/ClickHouse/ClickHouse/pull/147840), [#147841](https://github.com/ClickHouse/ClickHouse/pull/147841), [#147842](https://github.com/ClickHouse/ClickHouse/pull/147842), [#148295](https://github.com/ClickHouse/ClickHouse/pull/148295)
- **The Antigravity + OpenCode swarm plugin:** [github.com/sdairs/agy-opencode-workers](https://github.com/sdairs/agy-opencode-workers)
- **Blood:** [blood-lang.org](https://blood-lang.org) / [github.com/anomalyco/blood](https://github.com/anomalyco/blood)
