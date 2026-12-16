---
title: "A deep-dive into exactly-once ingestion in Kafka ClickPipes"
date: "2026-12-15T20:16:52.855Z"
author: "Geoff Genz"
category: "Engineering"
excerpt: "Explore how Kafka ClickPipes uses replayable inserts and ClickHouse deduplication to deliver exactly-once ingestion, including failure recovery and performance trade-offs."
---

# A deep-dive into exactly-once ingestion in Kafka ClickPipes

Over the past year, our team has been heads-down hardening the managed streaming connectors in [ClickPipes](https://clickhouse.com/cloud/clickpipes) to run harder, better, faster. So much so that we’re now moving over 350TB of data from streaming systems into ClickHouse Cloud every day, across hundreds of customer environments. 📈

For our fastest growing streaming connector, the [Kafka ClickPipe](https://clickhouse.com/docs/integrations/clickpipes/kafka), *exactly-once* processing has been one of the most requested features, to allow higher-fidelity ingestion in failure scenarios. And that’s what we’re excited to dive into today: *exactly-once* mode for Kafka ClickPipes, already battle-tested by some of our largest production customers.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/kafka_exactly_once_dec2026_image1_dac3beeffb.mp4" type="video/mp4" />
</video>

## The mechanics of exactly-once {#the_mechanics_of_exactly_once}

*Exactly-once* semantics is the guarantee that any single event from a streaming data source is inserted once and only once into the destination store. The contract is that every message will be delivered, and once delivered, will never be duplicated. While the concept seems simple and inherently desirable, implementing *exactly-once* delivery for distributed systems can be intimidating.

For Kafka, multiple components must coordinate over unreliable network connections to ensure that no message is lost, and no message is recorded more than once: the producer, the Kafka cluster, the consumer, and the downstream store. Let’s look at the moving parts in a typical Kafka *exactly-once* pipeline.

### Idempotent producer

The starting point of a Kafka streaming pipeline is the producer: the application responsible for collecting messages and sending them to the Kafka cluster. Under normal circumstances, the Kafka broker quickly acknowledges an insert, and the producer can move on. The Kafka broker can also respond that the insert has failed, and the producer can safely retry after a delay to allow the temporary failure state to clear. A permanent failure state requires some external intervention to repair the pipeline.

However, when neither success or failure is returned, guaranteeing *exactly-once* delivery becomes…complex. Eventually, the producer must retry the insert, and the broker is expected to acknowledge the retry, again with success or failure. But critically, if the data was written successfully after the first insert, it must not be written to the Kafka partition log again. To support this core requirement, Kafka introduced built-in support for “idempotent producers” in 2017 with [KIP-98](https://cwiki.apache.org/confluence/spaces/KAFKA/pages/66854913/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging).

![](https://clickhouse.com/uploads/kafka_exactly_once_dec2026_image2_f4b0cfce38.png)

### At-least-once consumer

The next actor in the chain is the Kafka consumer, which pulls the data from Kafka brokers. The idempotent producer has guaranteed that the source messages are written once and only once to the Kafka topic; now, the consumer must ensure that all of these messages are forwarded to the destination. This is accomplished through offset tracking: the consumer requests data from each partition starting at a stored offset, and when each batch has been processed, that stored offset is updated via a commit operation.

There are three possible failure scenarios at this stage:

- The fetch request itself can fail due to *e.g.,* network connectivity or a Kafka broker failure.  The consumer must retry these requests with the same (stored) starting offset to ensure *at-least-once* delivery.

- Regardless of retries, processing the fetch batch can eventually fail.  When that happens, the consumer must not mark the offsets committed.

- The commit operation that advances the stored “start from here” offset can fail.

The recovery mechanism is the same for all three. Once the failure has been remedied (*e.g.,* the Kafka cluster is fixed, or the destination database connectivity is restored), the consumer starts processing again from the tracked starting offset for each Kafka partition.  All messages on the Kafka topic will eventually be delivered (assuming the integrity of the offset storage mechanism and the Kafka partition data).

All major Kafka consumer libraries support *at-least-once* semantics by employing Kafka consumer groups to manage offset tracking and partition assignment.

### Preventing duplication

While the offset tracking of the *at-least-once* consumer ensures delivery, the recovery approach of rereading and reprocessing the fetched offsets does **not** protect against duplicate entries.  Without knowing that a specific set of offsets has been successfully processed, the same batch of messages can, for example, be reinserted into the target database. To convert a Kafka streaming application from *at-least-once* to *exactly-once* semantics, the final “sink” step must avoid reinserting previously processed messages.

There are two established approaches to the duplication problem:

- **Combine the insert and offset checkpoint in an atomic operation.**  In this model, the starting fetch offset advance is atomically coupled to the actual data insert. Accordingly, by contract the data inserted is never “ahead” of the offset checkpoint, and retries are always started from a clean slate.

- **Make the reinsert idempotent.**  With this strategy, the write operation is retried, but if the data has already been inserted, the write operation has no effect.  On the first insert, the new event is first persisted with a primary key.  On subsequent inserts, the record identified by the key is updated, but since the source is the same Kafka message, the “update” makes no changes.

The canonical example of the transactional coupling of offset tracking and destination durability is Kafka itself. When transferring data from a source topic to a destination topic within the same partition, Kafka can preserve *exactly-once* semantics if the producers and consumers on both sides participate in a transaction. The offset tracking for the source partition is updated in the internal `_consumer_offsets` topic atomically with the log writes to the destination topic.  A similar mechanism is available in Flink with “XA”-compliant JDBC drivers, where Flink handles offset tracking and coordinates via JDBC in a distributed XA transaction to update offsets and insert data atomically.

Idempotent inserts, perhaps because they avoid the complexity of transactions, are arguably the more popular option for *exactly-once* pipelines which write to an external database. This is the default approach in Kafka Connect connector implementations when the destination database supports idempotent inserts. Mainstream databases such as PostgreSQL and Oracle implement this via the SQL `MERGE` command.

## Getting to exactly-once in ClickPipes {#getting_to_exactly_once_in_clickpipes}

This is just a glimpse into the careful design and engineering required to achieve *exactly-once* semantics when handling Kafka streams. Like most systems sitting downstream of Kafka, ClickPipes started simple by relying on existing, proven approaches to ensure *at-least-once* delivery guarantees:

- While we don’t control our customers’ producers, almost every widely available producer library reliably implements KIP-98 and its producer protocol improvements to ensure *exactly-once* idempotent behavior on the producer-to-Kafka path.

- For offset tracking, we use Kafka’s own consumer groups, which track consumed offsets within the Kafka cluster itself, and have been part of core Kafka functionality since the first open source release in 2011.

- For basic consumer and retry behavior, we rely on [`franz-go`](https://github.com/twmb/franz-go), a Go language Kafka library that has been extensively tested against many flavors of Kafka.

This meant that customers were expected to handle deduplication in their ClickHouse data model (*e.g.,* via `ReplacingMergeTree`). Given that the [ClickHouse Kafka Connect sink](https://clickhouse.com/docs/integrations/connectors/data-ingestion/kafka/kafka-clickhouse-connect-sink) has supported *exactly-once* semantics for a long time, many customers chose to trade-off the convenience of a fully managed connector for the out-of-the-box consistency provided by the self-managed sink connector. What stopped the Clickpipes team from offering the best of both worlds?

### The failure gap

The ClickPipes workflow inserts the data into ClickHouse first, then advances the offset marker by committing those offsets to the Kafka group.  Each of these steps can result in an inconsistent state if the acknowledgement never arrives:

- If the insert result is never received, the data may or may not be in ClickHouse.

- If the commit attempt is never acknowledged, the consumed offset location may have been updated to match the inserted data, or it may still be behind.

Unless these two steps are synchronized atomically, it’s impossible to know whether the Kafka offset marker matches the data inserted into ClickHouse. Due to ClickHouse’s architecture, ClickPipes cannot rely on transactions or merge-style insert idempotence to prevent duplicates, so the key to achieving *exactly-once* is to make inserts “replayable”.

### Leveraging ClickHouse deduplication

ClickPipes has always relied on ClickHouse’s native [insert deduplication](https://clickhouse.com/docs/concepts/features/operations/insert/deduplicating-inserts-on-retries) to prevent duplicate rows when a single ClickPipes insert request times out or returns with some other indeterminate error. This mechanism works at the insert block-level: a unique deduplication token is assigned to each insert request by hashing the binary format insert payload. This token is then compared to previous tokens stored in ClickHouse Cloud’s state store (Keeper) and either rejected as a duplicate, if it already exists, or added to the stored list.[1](#footnote_1)

![](https://clickhouse.com/uploads/kafka_exactly_once_dec2026_image3_a0a547627c.png)

However, this deduplication mechanism is not enough to ensure *exactly-once* delivery guarantees on its own. Repeated timeouts of the insert request or repeated failures of Kafka commit will eventually result in a fetch retry. Because the Kafka consumer group is our offset tracker, that retried fetch will start from previously committed Kafka offsets. If the triggering failure was the Kafka commit, data starting from those offsets has in fact already been inserted; if it was a timeout, the insert status is unknown. Starting from a retried fetch will often result in a different insert block[2](#footnote_2), and therefore a different hash. In that case, ClickHouse’s native insert deduplication will not recognize the new token as duplicate.

### Building replayable inserts

The challenge then becomes tracking and recreating previous inserts when fetching is rewound after an insert or commit failure. Since the metadata we have about fetched data is the topic, partition, and offset range, the natural "replayable" unit is an insert block containing contiguous, ordered offsets from a single topic partition.

That's exactly what ClickPipes does in the new *exactly-once* mode: we concatenate fetches serially by partition, transform the accumulated messages into a single insert block, and record the block's metadata in a transactional metastore *before* attempting the insert into ClickHouse. On insert success, we clear the pending metadata and advance a high watermark (*i.e.* the highest offset we know has been successfully inserted for that partition).

When preparing new fetches for processing, we retrieve the stored state for the partition from the metastore. This allows ClickPipes to handle the most common scenarios easily: if newly retrieved offsets exceed the high watermark and any pending offsets[3](#footnote_3), we know that the data is truly new and can be inserted with a freshly constructed insert block. If the new fetch offsets are all before the high watermark, we know this data has previously been inserted and the new fetches can be dropped.

A less common but possible scenario is where one or more pending fetches are never acknowledged and remain listed in the metastore, and then a restart or partition reassignment causes refetches from the committed offset.  Take the situation where three insert blocks are in flight, but the ClickHouse service seems unreachable and the ClickPipes replica eventually fails and is restarted.  The three recorded fetches cover offset ranges `1000-1999`, `2000-2999`, and `3000-3999`. Two new fetches for the same partition, covering offsets `1000-2499`, and `2500-4499`, are retrieved in sequence.

![](https://clickhouse.com/uploads/kafka_exactly_once_dec2026_image4_e43e0a4816.png)

To replay these blocks in a way that ensures rejection if they are already present, we must resegment the incoming fetches in a way that matches the original insert attempts.  The incoming fetches are cut at the pending insert boundaries, resulting in four new blocks: `1000-1999`, `2000-2999`, `3000-3999`, and `4000-4499`. Each block is stamped with the corresponding descriptive deduplication token, and if any of the first three were in fact successfully inserted into ClickHouse initially, they will be dropped on the retry attempt.

## Understanding the performance impact of exactly-once {#understanding_the_performance_impact_of_exactly_once}

At this point, you might have started to wonder about the performance implications of the new *exactly-once* mode. Why wouldn’t we enable this by default?

A ClickPipe with the default *at-least-once* semantics is optimized to use parallel processing threads: data from *multiple* partitions is accumulated in a single worker thread until a flush condition (insert size, number of rows, or a timeout) is met. This allows creating large insert blocks, which are essential for optimal ClickHouse performance.

Replayable inserts complicate the process of forming large insert blocks, because each insert must now contain ordered offsets from a *single* partition. At the same time, processing threads should be assigned approximately equal workloads to avoid idle or capped CPU threads. As an example: if the ClickPipes replica has two processing threads and is assigned three partitions, permanently assigning each partition to a thread leaves one thread with twice the work, and throughput on those partitions may fall behind.

In *exactly-once* mode, ClickPipes mitigates this by dynamically assigning partitions to worker threads. Fetches from a partition are pinned to a single accumulating worker until the batch is flushed to the writer thread, and the next fetch is then assigned to the least busy worker. This allows a single hot partition to be balanced among workers, while partitions with less throughput can still accumulate to larger block sizes before a flush.

![](https://clickhouse.com/uploads/kafka_exactly_once_dec2026_image5_4df233b49b.png)

For a well-partitioned pipe, the throughput cost of *exactly-once* mode is estimated at ~4–5%. It’s important to pay attention to your partition count and balance: each partition now creates a separate stream of insert blocks (and therefore ClickHouse parts), so too many low-traffic partitions lead to an inefficient pipeline. For high-throughput pipes, we recommend vertical scaling over horizontal scaling: a single ClickPipes vCPU can achieve 130MB/sec or more depending on format, compression, and payload shape, and larger replicas form large insert blocks more efficiently than multiple small replicas, which add Kafka coordination overhead.

## Getting started {#getting_started}

Hundreds of customers, like [Clay](https://clickhouse.com/videos/openhouse-nyc-clay), rely on the Kafka ClickPipe for reliable, scalable data ingestion from Kafka (and Kafka API-compatible) services. If you’ve been waiting for *exactly-once* mode to migrate your heavy-duty Kafka pipelines to a low-maintenance, high-performance solution integrated into ClickHouse Cloud, we encourage you to try ClickPipes! Check out the [Kafka ClickPipe](https://clickhouse.com/docs/integrations/clickpipes/kafka) [documentation](https://clickhouse.com/docs/integrations/clickpipes/kafka) to get started.

<a id="footnote_1"></a>

1. This is atomic because ClickHouse Cloud records the inserted part storage path (making it visible to ClickHouse queries) and the associated deduplication token in ClickHouse Keeper as part of a ClickHouse Keeper transaction.

<a id="footnote_2"></a>

2. ClickPipes adjusts fetch sizes as part of internal memory management, so the initial fetch could return a different number of messages.  Also, in normal operation ClickPipes combines fetches from multiple partitions into larger insert blocks to reduce ClickHouse part creation and merge pressure, and those fetches may be of different sizes and ordering than the original insert.  Finally, code or metadata changes might result in varying binary payloads.  Any of these variations will result in a different binary payload, a different hash, and failed ClickHouse deduplication.

<a id="footnote_3"></a>

3. For high throughput pipes, there can be multiple pending ranges because ClickPipes parallelizes writes to improve throughput

---

## Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-cta-3401-get-started-today-sign-up&utm_blogctaid=3401)

---