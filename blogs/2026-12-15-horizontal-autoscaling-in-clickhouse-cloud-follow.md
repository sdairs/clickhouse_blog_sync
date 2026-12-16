---
title: "Horizontal autoscaling in ClickHouse Cloud: follow demand in fewer steps"
date: "2026-12-15T18:59:43.952Z"
author: "Sacheendra Talluri and Ashwath Singh"
category: "Product"
excerpt: "Horizontal autoscaling is now generally available in ClickHouse Cloud. You choose a replica size and set a minimum and maximum number of replicas."
---

# Horizontal autoscaling in ClickHouse Cloud: follow demand in fewer steps

We are excited to announce that horizontal autoscaling is now generally available in ClickHouse Cloud. You choose a replica size and set a minimum and maximum number of replicas. As traffic rises, we add replicas to share the load. When traffic subsides, we remove the extra replicas.

## TL;DR: When to choose horizontal vs vertical

* **Choose horizontal autoscaling** when individual queries fit comfortably on a replica and the number running at once is what grows. Adding replicas typically brings capacity online faster than resizing them.  
* **Choose vertical autoscaling** when a single query needs more memory than one replica can comfortably provide.

## A morning dashboard rush and a year-end join

At 9 a.m., hundreds of employees open the sales dashboard. Each query uses about 4 GB and fits comfortably on a 32 GB replica. As more people open the dashboard, new replicas can take a share of the incoming queries.

Later, an analyst joins a year of orders to their line items to find the best-selling products. The join needs 40 GB on the replica running it. Even with nine 32 GB replicas available, that replica still has only 32 GB.

![Dashboard queries spread across replicas while one large join needs more memory than a replica provides.](https://clickhouse.com/uploads/figure_1_query_fit_clear_outcomes_3418f9d587.png)

*Figure 1. Concurrent dashboard queries and a join that exceeds the memory of one replica.*

For the dashboard service, this means the team can set replica size based on the queries it runs and let the replica count vary throughout the day. This also gives the team room to handle more traffic once it reaches the largest replica size available to the service. Ingestion can also use additional replicas for concurrent inserts, and [SharedMergeTree](https://clickhouse.com/blog/clickhouse-cloud-boosts-performance-with-sharedmergetree-and-lightweight-updates) can use the replicas for concurrent merges.

We built vertical autoscaling first because larger replicas can handle both heavier queries and more concurrent work. For the dashboard, though, the queries already fit. Adding replicas lets us bring capacity online faster.

## Why horizontal scaling is faster than vertical scaling

![Horizontal and vertical replica changes across two workload peaks.](https://clickhouse.com/uploads/figure_2_scaling_day_d62b8901eb.png)

*Figure 2. An illustrative workload peaks at 1,000 queries per second. Horizontal scaling changes replica count, while vertical scaling replaces six replicas in two batches per transition. Both reach 576 GB of total memory at peak.*

In Figure 2, we follow the dashboard service through two peaks in traffic. It starts the morning with six 32 GB replicas. When the first wave of queries arrives, horizontal autoscaling adds 6 more replicas.

A second wave takes the service to 18 replicas. Across the three stages, total memory increases from 192 GB (6 x 32 GB) to 384 GB (12 x 32 GB) to 576 GB (18 x 32 GB).

When traffic first falls from the peak, both approaches reduce total memory from 576 GB to 384 GB. With horizontal scaling, six of the eighteen 32 GB replicas finish their in-flight queries and stop. With vertical scaling, ClickHouse Cloud replaces all six 96 GB replicas using the [make-before-break](https://clickhouse.com/blog/make-before-break-faster-scaling-mechanics-for-clickhouse-cloud) policy. It starts three 64 GB replicas and waits until they’re ready before retiring three 96 GB replicas. It then replaces the other three the same way.

Over the day, vertical scaling starts 24 replicas and retires 24. Horizontal scaling starts 12 and stops 12.

Across the production services we measured, the median time to add capacity was 2.2 minutes with horizontal scaling and 8.6 minutes with vertical scaling (Table 1).

Table 1. Median time in minutes from the scaling decision to completion across production services in several large regions. Timing starts at the scaling decision. The usual [interval between decisions](https://clickhouse.com/docs/products/cloud/features/autoscaling/horizontal-autoscaling#how-it-works) is 10 minutes.

| Minutes | All services | Pods up to 64 GiB | Pods of 120 GiB or more |
| :---- | :---- | :---- | :---- |
| Vertical scale-up | 8.6 | 8.4 | 11.2 |
| Horizontal scale-out | 2.2 | 0.5 | 4.0 |
| Vertical scale-down | 8.4 | 8.4 | 13.5 |
| Horizontal scale-in | 2.8 | 2.7 | 3.0 |

This ability to scale out fast makes horizontal autoscaling a good fit for bursty workloads when concurrency grows over minutes.

## How the autoscaler chooses a replica count

The timings in Table 1 begin once the autoscaler has chosen a replica count. To make that choice, it looks at concurrent queries, CPU usage, and memory pressure. Consider a smaller spike on the same six-replica service. If every replica reaches 90% CPU, it exceeds the default utilization band of 45–80%. At a target of 60%, the CPU signal calls for nine replicas.

`desired replicas = ceil(6 × 0.90 / 0.60) = 9`

The autoscaler makes this calculation over a short and a long lookback window. CPU usage, concurrent query count, and memory pressure each yield a replica count. Within each window, the highest eligible count determines the recommendation. Any one signal can justify adding replicas, but the autoscaler needs data from all three signals before it can recommend removing replicas.

The horizontal autoscaler uses the [two-window policy](https://clickhouse.com/blog/smarter-auto-scaling). When both windows call for more replicas, the autoscaler uses the long window’s count. The long window tracks the most recent high load, so the service reaches peak capacity in one step. When load falls, the short window lets the extra replicas go sooner.

![Two checks before adding replicas: uneven CPU use and a single query using most replica memory.](https://clickhouse.com/uploads/figure_3_scale_out_checks_6352a63a1c.png)

*Figure 3. Uneven CPU usage can suppress a CPU-based recommendation. High memory usage from a single query can suppress a memory-based recommendation.*

### Why are my new replicas idle?

If your service just scaled from six replicas to nine, your client may still be using its existing connections to the original six replicas. That can leave those six busy while the three new replicas sit idle.

Each new connection can reach any available replica. For HTTP, the rebalancing works automatically due to the default connection keep alive timeout of 30 seconds, so clients that reuse connections will gradually pick up the new replicas.

For both HTTP and TCP connections, it is better to set the maximum connection lifetime in your client pool to 30 seconds. This lets the traffic rebalance faster after scale-out. While traffic is still high, check query counts per replica to see whether the new replicas are picking up work.

### Why is my instance not scaling out?

For each CPU observation, the autoscaler measures the gap between the busiest and least busy replicas as a fraction of the busiest replica’s CPU usage. Only observations with readings from every active replica and a sufficiently even load can justify scale-out. The same check applies to concurrent query counts. Neither check affects scale-in.

### When one query drives memory pressure

The analyst’s join illustrates another reason to keep the replica count steady. An out-of-memory event can mean that many queries are competing for memory, or that one query needs more memory than a replica can provide. Before scaling out due to memory pressure, the autoscaler checks the peak memory per query. By default, the autoscaler suppresses the memory-based scale-out if one query consumes 80% or more of the replica’s memory.

The 80% check applies even when a large join runs alongside smaller queries that could use the extra capacity. CPU usage or query concurrency can still trigger scale-out independently.

If you expected more replicas during a memory spike, start with the largest query. Compare the highest `memory_usage` recorded for a single query in [`system.query_log`](https://clickhouse.com/docs/reference/system-tables/query_log) during the spike with the memory of one replica. If the query reached the configured threshold (80% by default), the autoscaler may have suppressed the memory-based recommendation.

## How to enable it

* Choose a fixed replica size that leaves room for your largest query, concurrent queries, and background work. We recommend at least 16 GB per replica.  
* Keep peak memory per query below a quarter of replica memory, ideally at or below an eighth. On a 16 GB replica, that means under 4 GB per query, preferably 2 GB or less.  
* Set the maximum replica count to be greater than the minimum in your service settings. Check that clients distribute new connections across the available replicas.  
* Horizontal autoscaling can be configured from the UI, API, and using Terraform.

![ClickHouse Cloud settings for horizontal autoscaling with minimum and maximum replica counts.](https://clickhouse.com/uploads/figure_4_settings_framed_dark_ui_4354415ca0.png)

```hcl
resource "clickhouse_service" "horizontal_service" {
  name           = "My Horizontally-Scaling Service"
  cloud_provider = "aws"
  region         = "us-east-1"
  idle_scaling   = true

  ip_access = [
    {
      source      = "192.168.2.63"
      description = "Test IP"
    }
  ]

  autoscaling_mode      = "horizontal"
  min_replicas          = 3
  max_replicas          = 10
  min_replica_memory_gb = 16
  max_replica_memory_gb = 16

  idle_timeout_minutes = 5

  password_hash = "n4bQgYhMfWWaL+qgxVrQFaO/TxsrC4Is0V1sFbDwCgg=" # base64 encoded sha256 hash of "test"
}
```

Horizontal autoscaling is available on the Scale and Enterprise plans. The [horizontal autoscaling setup guide](https://clickhouse.com/docs/products/cloud/features/autoscaling/horizontal-autoscaling) covers replica limits and client connection settings.
