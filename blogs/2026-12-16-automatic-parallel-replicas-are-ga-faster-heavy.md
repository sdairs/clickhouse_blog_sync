---
title: "Automatic parallel replicas are GA: Faster heavy queries without per-query tuning"
date: "2026-12-16T15:55:48.077Z"
author: "Andriy Yakovlev and Nikita Taranov"
category: "Product"
excerpt: "Automatic parallel replicas, or AutoPR, is now generally available in ClickHouse 26.10."
---

# Automatic parallel replicas are GA: Faster heavy queries without per-query tuning

Automatic parallel replicas, or AutoPR, is now [generally available](https://clickhouse.com/docs/products/cloud/features/infrastructure/automatic-parallel-replicas) in ClickHouse 26.10.

[Parallel replicas](https://clickhouse.com/docs/products/cloud/features/infrastructure/parallel-replicas) allow a single query to use every replica in your ClickHouse cluster simultaneously. Turning them on for every query speeds up some queries, yet slows down others. AutoPR removes that trade-off: ClickHouse tracks statistics from earlier runs of each query and switches to parallel replicas only when the parallel plan is expected to be faster.

On the ClickBench `hits` dataset with 100 million rows and 3 replicas, AutoPR is 8% faster overall than running on one replica, with zero query regressions. By contrast, forcing parallel replicas on every query makes the benchmark 16% slower overall and causes 12 query regressions. In a production market-data research workload on 2 replicas, AutoPR switched only 4% of queries to parallel replicas and cut total workload time by 19%.

If you run repeatable, read-heavy analytical queries over changing data, such as log analytics, recurring reports, or research queries, you can turn AutoPR on for those workloads today.

## The problem: one setting is not enough

In ClickHouse Cloud, every replica in a service reads from the same shared object storage. Even so, a query normally runs only on the replica that received it, while the other replicas in the service stay idle for that query.

Parallel replicas change that execution model. The replica that receives the query acts as the initiator: it plans the query, dynamically distributes the read work across all replicas, and merges the partial results. Each replica reads its share of the data, filters or partially aggregates it locally, and sends its intermediate results back to the initiator.

Quick reminder about Parallel Replicas architecture:

![Parallel replicas architecture: one query distributes reads across three replicas and merges partial results](https://clickhouse.com/uploads/parallel_replicas_architecture_clickhouse_surgical_c_b758810c5f.png)

And here is the catch: when parallel replicas are unconditionally enabled for all queries, the results can split in opposite directions. On the ClickBench `hits` dataset with 100 million rows and 3 replicas, 7 queries ran faster, and 12 queries ran slower.

Two queries from the [ClickBench](https://github.com/ClickHouse/ClickBench/) `hits` benchmark illustrate the difference:

| Query | Compressed data read | Partial results sent back | 1 replica | Forced parallel replicas | Change |
| --- | --- | --- | --- | --- | --- |
| Q23: search phrases on Google pages | 428 MB | 0.2 MB | 222 ms | 97 ms | 2.3x faster |
| Q33: `GROUP BY` on `WatchID, ClientIP` | 0.94 GB | 706 MB | 499 ms | 1,396 ms | 2.8x slower |

Static heuristics such as table size and row count cannot reliably distinguish these cases. Even queries with identical SQL text can perform differently, for example, depending on predicate selectivity or GROUP BY cardinality. What matters is whether the speed-up from parallelizing the query would offset the overhead of sending partial results back to the initiator and finalizing them there. Prior to ClickHouse 26.10, enabling parallel replicas meant applying them to all queries, which required tuning each query one by one.

## Enter Automatic Parallel replicas - one feature to rule them all

AutoPR makes the parallel-vs-single-replica choice per query, without requiring changes to your SQL:

- Faster heavy queries without manual tuning. Queries that read a lot of data and return compact intermediate results automatically run across all replicas.
- Conservative switching behavior. The first run of a query on a replica always executes locally. ClickHouse switches to parallel replicas only when the cost model predicts a speedup and read duplication stays within limits, preferring to keep a query on one replica rather than risk a slowdown.
- Better use of the replicas you already have. Replicas that would stay idle during a heavy query share the reading and partial aggregation work.
- Low overhead when a query stays local. A minimum per-replica read threshold and the cache of previous decisions skip the extra planning work for small queries and for queries already kept on one replica.

## How it works

AutoPR separates measurement, cost evaluation, and execution across four stages:

![Automatic parallel replicas stages: collect, decide, reuse, and collect again](https://clickhouse.com/uploads/autopr_four_stages_clickhouse_reuse_yellow_lockup_spaced_dd65debddf.png)

1. **Collect**. If the estimated read per replica meets the threshold (`automatic_parallel_replicas_min_bytes_per_replica`), the first execution on a replica runs locally as usual. During execution, ClickHouse samples two metrics: `input_bytes`, representing compressed bytes read from storage, and `output_bytes`, representing compressed bytes that replicas would send to the initiator at the parallel execution boundary. Statistics are keyed by a hash of the query plan and stored in an in-memory `SLRU` cache on each replica with a capacity of up to 1 million entries.
2. **Decide**. On subsequent executions of the same query plan, a cost model compares single-replica execution against execution across cluster. The model compares the expected parallel read speedup against the cost of transferring `output_bytes` back to the initiator. On top of that, if more than half of the total read volume would be duplicated across replicas, e.g. in case of a multi-table JOIN where only the left-most table is split between replicas, AutoPR keeps the query on one replica.
3. **Reuse**. Subsequent executions reuse the cached statistics without re-sampling. Later executions evaluate the cost model directly against the cached statistics and skip building the parallel candidate plan.
4. **Collect again** and re-measure on drift. Before reusing cached statistics, ClickHouse checks the number of rows selected by the index analysis, it includes Query Condition Cache, skip indexes, etc. If the selected row count changes beyond the ratio (`automatic_parallel_replicas_statistics_drift_ratio`), the cached statistics are treated as stale and re-collected.

This is what the decision flow for each query looks like if it doesn’t have a cached decision:

![Automatic parallel replicas decision flow from plan eligibility through cost comparison and switching](https://clickhouse.com/uploads/autopr_decision_flow_clickhouse_centered_2c6e33d22d.png)

## Workload fit and limitations

> ✅ AutoPR works best for repeatable queries over changing data that scan large volumes and return small results relative to the input volume. Common examples include logs and operational analytics, and recurring reporting queries with selective `WHERE` filters or low-to-mid-cardinality `GROUP BY` aggregations.

By design, it is not aimed at every kind of workload:

- Queries that run only once. Because the first run on a replica executes locally to gather statistics, one-off ad-hoc queries stay on one replica.
- High-cardinality `GROUP BY` aggregations. When grouping keys have almost as many distinct values as rows, such as in ClickBench Q33, replicas cannot shrink the data locally and would have to ship large partial aggregation states back to the initiator. AutoPR detects the high `output_bytes` cost and keeps these queries on one replica, so workloads dominated by high-cardinality `GROUP BY` queries will not see parallel speedups.
- Small or short-range queries. These often fall below the per-replica read threshold and stay local, even when parallel replicas would help.
- `JOIN`-heavy data warehouse queries. Multi-table `JOIN` plans split only one table across replicas while every replica reads the remaining tables in full. Joining a large fact table with small dimension tables works well because duplicated reads stay small.

And some are not yet supported, but are planned to be addressed in future versions:

- Unsupported query shapes. Queries using `FINAL` remain on one replica because parallel replicas do not support `FINAL`. In addition, AutoPR currently skips query plans containing `UNION`, `DISTINCT`, `ARRAY JOIN`, `GLOBAL IN`, or `GLOBAL JOIN`.
- Compute-bound queries on small datasets. The cost model evaluates bytes read and bytes transferred rather than CPU execution time. Queries that perform expensive computation over small read volumes may remain on one replica. As a workaround, set `enable_parallel_replicas = 2` on those queries.

## Main functionality

AutoPR builds on the standard parallel replicas setup with one additional setting, `automatic_parallel_replicas_mode = 1`, so to enable it, you will need to set the following:

```sql
SET enable_parallel_replicas = 1;
SET cluster_for_parallel_replicas = '<cluster_name>';
SET max_parallel_replicas = <cluster_size>;
SET automatic_parallel_replicas_mode = 1;
```

In ClickHouse Cloud, `cluster_for_parallel_replicas` is set to `'default'`, and `max_parallel_replicas` is capped at the number of replicas in the service.

As an example, to turn AutoPR on for every query run by an analytics or reporting user in ClickHouse Cloud, add the settings to a settings profile:

```sql
CREATE SETTINGS PROFILE automatic_parallel_replicas SETTINGS
    enable_parallel_replicas = 1,
    cluster_for_parallel_replicas = 'default',
    max_parallel_replicas = 1000,
    automatic_parallel_replicas_mode = 1
TO analytics_user;
```

When running in ClickHouse Cloud, keep two operational details in mind about how the statistics cache behaves across replicas.

- First, the `SLRU` cache lives independently on each replica rather than being shared across the service, so when client connections route across replicas, each replica treats a query as new and runs it locally on its first visit until every replica has populated its own cache.
- Second, the cache is stored only in memory and is not persisted. If a replica restarts or a new replica joins during scaling, that replica starts with an empty cache, so the first run of each query landing on it will execute on one replica to re-collect statistics before subsequent runs switch to parallel execution.

You can override the decision on individual queries at any time: `SETTINGS enable_parallel_replicas = 2` forces parallel replicas, while `SETTINGS enable_parallel_replicas = 0` keeps execution on one replica. You can also inspect every decision in `ProfileEvents` inside `system.query_log`, including `AutoParallelReplicasApplied`, `AutoParallelReplicasNoStatistics`, `AutoParallelReplicasRejectedByCostModel`, and `AutoParallelReplicasRejectedByDuplicatedReads`.

For the complete settings reference and troubleshooting guide, see the [Automatic parallel replicas documentation](https://clickhouse.com/docs/products/cloud/features/infrastructure/automatic-parallel-replicas).

## Performance - How fast will it be?

Across our benchmarks, we ran on 26.10, AutoPR preserves the speedups from parallel replicas while removing regressions.

### ClickBench

Here are the results on the ClickBench `hits` dataset with 100 million rows and 3 replicas (16 threads each):

| Mode | Geometric mean vs. 1 replica | Queries faster | Queries slower |
| --- | --- | --- | --- |
| Forced parallel replicas | 16.0% slower | 7 | 12 |
| Automatic parallel replicas | 7.8% faster | 7 | 0 |

Forcing parallel replicas speeds up high-reduction scans such as Q23 from 222 ms to 97 ms, yet slows down high-cardinality aggregations such as Q33 from 499 ms to 1,396 ms along with small queries, increasing the geometric mean by 16.0%. AutoPR keeps Q33 and small queries on one replica while parallelizing the queries that benefit, yielding a 7.8% overall speedup with zero regressions.

### Star Schema Benchmark

ClickBench shows that AutoPR prevents regressions on a mixed workload. The [Star Schema Benchmark](https://clickhouse.com/docs/get-started/sample-datasets/star-schema) tests the opposite case: a workload where parallel replicas already perform well on most queries. Here the key question is whether AutoPR still captures the full parallel speedup without leaving gains on the table, and whether it avoids coordinating short queries that do not benefit.

We ran both suites of the benchmark: queries on the denormalized `lineorder_flat` table in SSB flat, where parallel replicas already perform well on almost every query, and multi-table `JOIN` queries on the normalized `lineorder` table in SSB star. All tests ran on ClickHouse Cloud on AWS across 3 replicas, each with 30 vCPU, 120 GB of memory, and `max_threads` set to 30. Each query ran 5 warm-up rounds followed by 9 timed rounds.

| Benchmark | Mode | Geometric mean vs. 1 replica | Queries faster | Queries slower |
| --- | --- | --- | --- | --- |
| SSB flat, 13 queries | Forced parallel replicas | 40.4% faster | 9 | 0 |
| SSB flat, 13 queries | Automatic parallel replicas | 40.2% faster | 9 | 0 |
| SSB star, 13 queries | Forced parallel replicas | 16.0% faster | 4 | 0 |
| SSB star, 13 queries | Automatic parallel replicas | 16.5% faster | 3 | 0 |

AutoPR matches forced parallel replicas on the heavy scans while skipping coordination on the shortest queries. On SSB flat, AutoPR delivers the same 9 accelerated queries and virtually the same fastest-run geometric mean, 40.2% vs. 40.4%, while running only 10 of the 13 queries across replicas.

On median latency (not shown in the table) across all 13 SSB flat queries, AutoPR is actually a bit ahead of forced parallel replicas, 37.7% faster vs. 33.8% faster, because keeping the 3 smallest queries on one replica avoids coordination overhead.

On the 13 SSB star `JOIN` queries, AutoPR beats forced parallel replicas overall: 16.5% faster vs. 16.0% faster on fastest-run geometric mean, and 16.3% faster vs. 13.8% faster on median latency.

### Our internal tests based on production workloads

Synthetic benchmarks only tell part of the story, so we also tested two real production workloads in ClickHouse Cloud: log analytics and market-data research. Each ran on a 2-replica service with 12 vCPU and 48 GiB of memory per replica. For switched queries, both speedup columns compare against a single-replica run:

| Workload | Queries | Switched (>300 ms) | Geometric mean speedup | Median speedup (>1 s) | Time saved |
| --- | --- | --- | --- | --- | --- |
| Log analytics | 376 | 26% | 44% faster | 1.94x | 20.4% |
| Market-data research | 2,972 | 4.2% | 46% faster | 1.92x | 19.1% |

Across both workloads, queries that AutoPR switched to parallel replicas came close to the 2-replica ideal: 44% to 46% faster by geometric mean on queries over 300 ms, and roughly a 1.9x median speedup on queries over 1 second, with zero slowdowns and zero result differences. Non-switched queries stayed within normal run-to-run variance, showing 1.2% to 5.7% drift against the single-replica baseline.

> ✅ It saved roughly **20%** of overall workload time on queries lasting more than 1 second and switched by AutoPR.

These results also show where savings are limited today: some query shapes are not yet supported. The remaining queries stayed on one replica because of query-shape checks that cover some `JOIN` plans, window functions, and views. We saw the same pattern in our dashboard tests, where AutoPR captured only a portion of the available speedups. Expanding support for additional queries is a key focus for upcoming releases.

## Try it yourself on one repeatable workload

You can test AutoPR on a single repeatable workload and check the effect directly on your ClickHouse 26.10+:

- Create a settings profile with the four AutoPR settings and assign it to a user that runs recurring analytical queries.
- Check `system.query_log` for `ProfileEvents['AutoParallelReplicasApplied']` and compare query latencies against single-replica runs using `SETTINGS enable_parallel_replicas = 0`.
