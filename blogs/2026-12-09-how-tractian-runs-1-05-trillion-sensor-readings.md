---
title: "How Tractian runs 1.05 trillion sensor readings, and all the analytics around them, on ClickHouse Cloud"
date: "2026-12-09T14:29:44.964Z"
author: "ClickHouse"
category: "User stories"
excerpt: "Tractian uses ClickHouse Cloud to power analytics over 1.05 trillion sensor readings, cut a three-hour fleet-wide analysis to under a second, and deliver live operational data to customers."
---

# How Tractian runs 1.05 trillion sensor readings, and all the analytics around them, on ClickHouse Cloud

## Summary

- Tractian uses ClickHouse to store and reduce more than 1.05 trillion industrial sensor readings and to run the warehouse behind its analytics products.
- A fleet-wide temperature analysis that took 290,000 queries and about three hours on ScyllaDB runs as a single ClickHouse query in under a second.
- Its SQL Connector product, built on the ClickHouse warehouse, replaced close to 120 hand-built enterprise reports a year with about three hours of weekly support.

[Tractian](https://tractian.com/en) builds monitoring hardware and the software that runs on top of it for industrial maintenance teams. Its sensors and AI models flag machine failures before they happen, helping over 2,000 U.S. and global manufacturers eliminate unplanned downtime.

That starts with an enormous amount of data. A single asset can produce more than a million readings a day (about a dozen every second), covering the current on each of the motor’s three power phases, voltage, power draw, vibration, temperature, and process variables. “Multiply that across the fleet of devices we run in our customers’ plants,” the team says, “and we get more than a trillion readings so far, with tens of thousands more arriving every second.”

Before ClickHouse, those 1.05 trillion readings lived in ScyllaDB, a wide-column NoSQL database that’s fast at pulling one asset’s data for one window, but slow at anything that looks across the fleet. One routine analysis, a temperature histogram across every sensor for the last month, meant reading hundreds of thousands of partitions individually and assembling the result in memory, about three hours of work. On ClickHouse, it’s a single query that returns in less than three seconds when cold, and under a second once the data is warm.

Today, ClickHouse does two jobs for Tractian. It stores and reduces all of the company’s sensor data, which is what its IoT metrics engine, Aurora, is built on. And it holds the warehouse that every other analytics product reads from, fed in real time from the Postgres and MongoDB instances behind the backend. In this story, we’ll look at how both work.

## Reading sensor data with Aurora

For all the volume Tractian collects, a single raw reading rarely tells you much on its own. As the team puts it, “The useful questions live a level up, like how much energy a machine used over a shift, or how one of its signals behaved across that shift.” Answering them means turning long streams of readings into something compact.

![](https://clickhouse.com/uploads/05_aurora_global_device_ingestion_1_05_trillion_baca1fb09a.png)

*Devices stream readings from everywhere into Aurora, Tractian’s ClickHouse-based metrics engine.*

### Reducing a single series

Take one sensor reporting active power in kW once a second. Over a day, that’s around 86,000 points. What someone really wants from them is usually one number, like how much energy the machine used. Energy is power integrated over time, so the answer is already in the data, spread across the whole series.

![](https://clickhouse.com/uploads/04_daily_power_energy_integral_1_f57538c8c2.png)

*A day of active power readings, integrated into one kWh figure. Energy is the area under the curve.*

The question is where that reduction happens. Pulling all 86,000 points back to a client to add them up moves a lot of data to produce a single value. Instead, Aurora asks ClickHouse to reduce the series and return only the result.

Aurora exposes these reductions as functions, each of which compiles to ClickHouse SQL. A trend becomes [`avg(value)`](https://clickhouse.com/docs/reference/functions/aggregate-functions/avg) grouped by [`toStartOfInterval`](https://clickhouse.com/docs/sql-reference/functions/date-time-functions#toStartOfInterval). Energy becomes a trapezoidal integral built from [`sum`](https://clickhouse.com/docs/reference/functions/aggregate-functions/sum) and the [`dateDiff`](https://clickhouse.com/docs/reference/functions/regular-functions/date-time-functions#dateDiff) across consecutive readings. The running time of an on/off signal uses a [`lagInFrame`](https://clickhouse.com/docs/reference/functions/window-functions/lagInFrame) window function to measure how long each state lasts. Reductions that need to look at neighboring rows resolve in a single pass over data already sorted by time, so the client sends a small request and gets back an answer rather than the underlying series.

Across the fleet, tens of thousands of readings arrive every second. “Reducing all of that inside ClickHouse, rather than shipping it out to be summarized somewhere else, is what keeps a question like the energy used this shift cheap to answer,” the team says.

A prime example of this is the temperature histogram from earlier. “To get the same result with Scylla, we had to scan a very large number of separate partitions and handle all the logic in memory,” the team explains. In ClickHouse, it’s one statement:

```sql
SELECT histogram(10)(temperature) AS fleet_histogram
FROM vibration.vibration_samples
WHERE sampled_at >= now() - INTERVAL 30 DAY;
```

The `histogram` aggregate buckets the values inside the database and returns a handful of summary rows instead of the 613 million the old approach pulled into memory.

### Combining signals with composite metrics

The most useful questions typically involve more than one signal. Total active power on a three-phase motor, for example, is the sum of its three per-phase readings. Plants want that total as a metric in its own right. “Differences behave the same way,” the team explains. “Two readings from the same machine can each be unremarkable while the gap between them is the thing somebody actually wants on a screen.”

Aurora handles this with composite metrics, defined in terms of other metrics. These are formulas: plain arithmetic over signals lined up in time. Total three-phase power is `A + B + C`, and the same idea stretches to anything expressible as arithmetic over aligned series.

![](https://clickhouse.com/uploads/03_two_signals_and_their_sum_1_e713fdab6c.png)

*Two signals A and B and their sum A + B: adding works whatever shape the signals take.*

There are two steps to every formula. Each input series gets reduced by an operator first (an average, a max, an integral), and the reduced series get combined with arithmetic. The average of A plus the max of B, for example, is two reductions and then an addition.

The reductions run in ClickHouse, and the arithmetic on top runs in a small evaluator. Because every reading is stored as a plain number regardless of which sensor produced it, two different kinds of signal can appear in the same expression (e.g. steam flow plus gas flow) and Aurora doesn’t need to know the difference.

![](https://clickhouse.com/uploads/02_three_phase_power_1_98dfb06416.png)

*Three-phase power as a composite metric: each phase reduced in ClickHouse, then summed.*

### One query interface, compiled to SQL

All of these queries go through a single gRPC API defined in protobuf. A request says what to select (fields or functions), which metric and time range to read, any filters, and an optional grouping. It can carry several queries at once, each tagged with an ID, since a screen usually needs a few related cuts of the same data.

Rendered as JSON, one query looks like this:

```json
{
    "queries": [
        {
            "select": [
                { "type": "function", "name": "integral" },
                { "type": "field", "name": "timestamp" }
            ],
            "from": "<company>",
            "where": {
                "eq": { "metricId": "<power metric>" },
                "gt": { "timestamp": "2026-07-01T00:00:00Z" },
                "lt": { "timestamp": "2026-07-02T00:00:00Z" }
            },
            "groupBy": [
                { "type": "time", "value": "1h" }
            ],
            "queryId": "energy-by-hour"
        }
    ]
}
```

Each request is parsed into an abstract query, which is just a flat list of actions: one for every selected field or function, one for each filter, and one each for the grouping, limit, and range. That intermediate form keeps the translation simple.

Instead of stitching SQL together from strings, the engine walks the list and maps each action to the ClickHouse construct that does the same job. Functions become aggregates like [`avg`](https://clickhouse.com/docs/reference/functions/aggregate-functions/avg), [`sum`](https://clickhouse.com/docs/reference/functions/aggregate-functions/sum), or [`argMax`](https://clickhouse.com/docs/sql-reference/aggregate-functions/reference/argmax), the grouping becomes a [`toStartOf…`](https://clickhouse.com/docs/reference/functions/regular-functions/date-time-functions#toStartOfInterval) bucket, and filters become the [`WHERE`](https://clickhouse.com/docs/reference/statements/select/where) clause, so only the columns actually named get read. Duplicate writes get resolved in the same statement with `argMax(value, created_at)`. Queries in a batch are grouped by the kind of computation and run in parallel, each compiled to its own compact statement.

A formula metric is queried just like a raw one, with the same request shape and response shape. As the team says, “Whether the number came straight off disk or was assembled from a few other signals on the spot is the engine’s concern, not the caller’s.”

### Computing just in time

That leaves one more design decision: when should a derived metric be assembled?

Aurora’s answer is the same every time. It computes a derived metric the moment a query asks for one, and never before. “Nothing is precomputed, nothing is materialized, and there’s no second copy of a formula’s output sitting in a table somewhere,” the team says. “Each read pulls the raw inputs for the window, lines them up in time, and evaluates the expression over the whole array in one vectorized pass.”

![](https://clickhouse.com/uploads/01_windowed_vector_sum_1_b3a154f851.png)

*Resolving a formula on read: A and B are pulled for the window and summed in one vectorized pass.*

The alternative is to run formulas on a schedule, store the results, and serve reads from that copy. On a small dataset, that works fine. But at billions of readings, it starts to bite. A stored copy goes stale between runs, so a dashboard and an alert can disagree about the current value. Windows and operators have to be decided up front, so anything a user asks for outside that set has nothing to serve. And the moment someone edits a formula, every value computed from the old definition is wrong, leaving a choice between serving stale numbers and reprocessing the entire history.

“Computing just in time sidesteps all of it,” the team says. With nothing stored, editing a formula changes its entire history at once, since there was never a written-down history to go stale. A live view or an alert always reads current data. The same query over the same data always returns the same answer, because there’s no state to fall out of sync. “The raw readings are the only copy we keep,” the team says, “and every metric is a particular way of reading them.”

| | Precompute and store | Compute just in time |
| --- | --- | --- |
| Freshness | As old as the last batch run | Always current |
| Cost | Pays up front for every metric | Pays only for what’s asked |
| Definition change | Rebuild the stored history | Applies to all history at once |
| Failure modes | Retries, ordering, silent gaps | Stateless, nothing to reconcile |

But a clean design alone will only take you so far. As the Tractian team puts it, “Computing on read only pays off if reads are cheap, and with ClickHouse they are.”

Cheap, in Aurora’s case, means 1.05 trillion readings in about 8.7 TiB on disk, roughly 13x smaller than the 112.7 TiB of raw data, thanks to ClickHouse’s [columnar storage](https://clickhouse.com/docs/resources/support-center/knowledge-base/general-faqs/columnar-database) and [compression](https://clickhouse.com/docs/guides/clickhouse/data-modelling/compression/compression-in-clickhouse). Around 8 billion readings land every two days (about 4 billion a day), a steady 46,000 or so a second. Each write is acknowledged in about 43 microseconds at the 95th percentile. Queries return in roughly 300 milliseconds at p95, with an error rate below 0.1%. Each Aurora instance runs on a single vCPU and 2 GB of memory, using about a third of the core and a few hundred megabytes as load swings.

## The warehouse behind everything else

The other, operational half of Tractian’s data (work orders, assets, inventories, inspection results, the people doing the work) is not time-series. It lives in many separate Postgres and MongoDB instances behind a microservices backend. “Analytics needs all of it in one place, joined and fresh,” the team says.

That place is a single ClickHouse warehouse that powers most of the analytics products Tractian sells. Two services keep it running: one that gets data in, and one that gets data back out to customers.

### Kup: change data capture (CDC) into ClickHouse

Kup is Tractian’s CDC service. It knows the schema of the data the team wants in ClickHouse, listens for changes in the source databases, cleans them up, and writes them across. Engineers declare which tables to sync in a config file, and Kup takes it from there, reconciling the warehouse catalog, loading an initial snapshot, and streaming changes.

The upshot is that analytics and data engineers never touch a DDL, table engine, or sort key. Kup works out the best way to store the data from the schema it was given, along with the source catalog when the source is Postgres, and lands everything in [ReplacingMergeTree](https://clickhouse.com/docs/reference/engines/table-engines/mergetree-family/replacingmergetree) tables so updates are transparent behind [`FINAL`](https://clickhouse.com/docs/reference/statements/select/from#final-modifier).

Kup currently keeps 248 tables and Mongo collections in sync, landing as 320 tables in the warehouse, with p95 latency around 200 milliseconds. Write rates are roughly 2,000 rows a second, peaking at 40,000 rows a second. Writes use a mix of [async inserts](https://clickhouse.com/docs/optimize/asynchronous-inserts) and client-side batching, which holds down both the number of parts created and the number of RPC calls made. “That buffering is where nearly all of the 200 milliseconds goes,” the team says.

Today, those tables feed exports, analytics dashboards, and real-time reports across the whole backend. Altogether, they cut the number of hand-written ETLs in the system by more than 60%. “Adding a new table is easy enough that we wrote an agent skill to run the queries and produce the configuration file,” the team adds.

### SQL Connector: a live Postgres per customer

SQL Connector is one of Tractian’s most popular analytics products. “Each tenant gets a dedicated Postgres instance holding all of their non-time-series data, updated in real time, in a data model they can build dashboards, reports, and custom tooling against without involving us at all,” the team says. About 60 of these instances are in sync today, covering data from 150 industrial plants.

The service sits on the ClickHouse side of the warehouse, where it uses [materialized views](https://clickhouse.com/docs/concepts/features/materialized-views) and specialized table engines to pick up each write and route it to the right tenant database. It exposes 270 tables drawn from nearly every product Tractian builds, with latency well below 10 seconds, at write rates anywhere from 5,000 to 80,000 rows a second.

The tables it creates in tenant databases are declaratively configured, too, and can be sourced from any table in the warehouse, not just from Kup. When a table is added or changed, the service updates the catalog on every tenant database, creates the tables and views it needs in ClickHouse, and starts routing writes. “Again, nobody on the analytics side has to think about how data gets exposed to users,” the Tractian team says.

Before SQL Connector, the analytics team manually built close to 120 reports a year for enterprise customers. A skilled engineer needed around 30 hours to build a single report (less if the data was already modeled), with two engineers dedicated to this kind of work. With SQL Connector, the team has stopped building custom reports manually altogether, and engineers spend only around three hours a week helping customers work with the datasets.

While that’s a major time saver for Tractian’s analytics team, the bigger effect is on the customer side. “Anything that depends on one plant’s own logic is hard for us to build well and easy for the customer to build once they have the raw data in a database they control,” the team says. “A lot of the reports our customers run today exist only because SQL Connector does.”

## ClickHouse underneath both workloads

ClickHouse handles two very different shapes of data for Tractian. On the sensor side, the raw readings are the only copy, and every question is answered by reading them on the spot. On the operational side, one warehouse absorbs writes from dozens of microservice databases and fans them back out to 60 customer-facing Postgres instances in seconds.

“Both paths came down to the same bet,” the team says, “that we could keep the data in one place and compute on it when asked, and it has held up as the fleet has grown.”

---

## Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-cta-3321-get-started-today-sign-up&utm_blogctaid=3321)

---