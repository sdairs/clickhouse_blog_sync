---
title: "Inside WalListener: Open sourcing and technical deep-dive"
date: "2026-12-28T18:42:51.567Z"
author: "Manan Gupta and Andrey Chudnovskiy"
category: "Engineering"
excerpt: "WalListener, the small Rust process that takes the place of a second standby in ClickHouse Managed Postgres, is now open source. Here is how it persists WAL, tracks the primary, handles failover, and runs on Kubernetes."
---

# Inside WalListener: Open sourcing and technical deep-dive

Full data durability across availability zones requires redundancy. On open-source Postgres, synchronous replication makes each commit wait until a standby in another zone has written it to disk. This provides durability, but if the standby is unavailable, commits stall. A second standby keeps commits flowing during that outage, bringing the setup to three servers. Shared storage systems offer an alternative, but they run customized Postgres engine code on multi-tenant first-party backends, which limits the portability of the deployment. In our [last post](https://clickhouse.com/blog/why-postgres-synchronous-replication-doesnt-have-to-cost-3x), we introduced a cheaper option: one standby, plus WalListener, a small Rust process that takes the place of a second standby: it keeps a durable copy of the primary's WAL and counts toward synchronous commit, without running Postgres. It’s lightweight, supports physical replication and we’ve open-sourced it (yay!). The code is on [GitHub](https://github.com/ClickHouse/wal-listener) under the Apache 2.0 license.

In this post, we'll cover its main features and how we run it on Kubernetes for ClickHouse Managed Postgres.

## WAL stream persistence

The listener's job is to persist the WAL stream from the primary. There are existing ways to do this:

- The first is `pg_receivewal`, which already receives WAL and writes it locally. It doesn't know the state of the primary or the standby, and it doesn’t archive WAL, so we would need another set of controllers around it to make those decisions.
- The other option in the industry is a distributed log service, which the shared storage systems use. This approach requires patching the Postgres WAL writer and replacing physical replication with a custom protocol. In contrast, ClickHouse Managed Postgres uses 100% open-source Postgres, and all its high availability options work with the native physical replication.

We decided to build WalListener—a single component which can efficiently handle the full WAL path from primary to object storage and make decisions along the way.

WalListener connects to the primary over a replication connection, just like a standby, so it uses the same protocol, authentication and connection direction, from the replica to the primary. The primary treats the standby and listener as an `ANY 1` pair: a commit is acknowledged as soon as either one has written it to disk.

The listener never parses WAL, instead it converts the WAL data size to Log Sequence Numbers to know the segment name and the offset to write to. On disk WalListener writes the same 16 MiB WAL segments that PostgreSQL or `pg_receivewal` would write. That means a commit going through the listener costs just a write and an fsync on local NVMe, which is why it can run on a small fraction of a CPU.

### Batching and sole-acker mode

The goal for WalListener was to match the latency and throughput of the two-standby setup. Whenever the standby can't ack transactions, every commit waits on the listener. In that case, the listener has to fsync WAL as fast as a standby on local NVMe would, even while sharing its disk with other listeners.

When the standby is healthy, the listener batches WAL instead of syncing every commit. Listeners share disks, so this keeps one busy database from becoming a noisy neighbor. If the listener parsed WAL, it could fsync only when it sees a transaction commit, like Postgres does itself, but it adds complexity and runtime cost, and ties the listener to a specific Postgres version as WAL is not a stable format. We decided to go with the simpler approach for WalListener.

If the standby goes down or gets stuck, the batch window becomes a problem as every commit now waits on the listener alone. The batching window would add to the commit latency on the primary, pushing it beyond the 1 millisecond we target for our HA service. To prevent additional commit latency, WalListener switches to **sole-acker** mode: it stops batching and fsyncs every frame. The sole-acker mode is disabled once the standby is healthy again.

| Primary and workload | Listener mode | WAL rate | Listener CPU | Listener IOPS | Listener fsyncs/s |
| --- | --- | --- | --- | --- | --- |
| 64 vCPU, bulk inserts | Batching | 368 MB/s | 0.46 vCPU | 3,536 | 343 |
| 64 vCPU, bulk inserts | Sole acker | 381 MB/s | 0.51 vCPU | 8,753 | 2,915 |
| 2 vCPU, small commits | Batching | 1.3 MB/s | 0.018 vCPU | 612 | 255 |
| 2 vCPU, small commits | Sole acker | 1.4 MB/s | 0.026 vCPU | 1,684 | 1,125 |

The WalListener stays cheap on CPU in both modes, about half a vCPU even at roughly 375 MB/s of WAL. What sole-acker mode really costs is disk: roughly 2.5 times the IOPS for the same work. That's why the WalListener batches whenever a standby is healthy.

To know when to switch between the two modes, WalListener needs to know what the primary is up to.

## Keeping track of the primary

To make the behavior decisions correctly, WalListener needs to know three things: whether the other standby is healthy, how far the WAL archiver has progressed, and the state of the primary. There are several ways to get this:

- The listener learns it itself, from the primary.
- The control plane pushes updates to the listener.
- The primary runs an extension that calls the listener.

We went with the first option. Since the listener is on the commit path, its decisions shouldn't depend on the control plane, which can be slower to react. Having the listener connect to the primary, and not the other way around, also keeps security simple: a single-tenant primary never needs a connection into the shared environment running the listeners.

The listener runs two loops, and both connect to the primary with the same credentials over the same network path. The async control loop runs on tokio and keeps track of the primary: every 500 ms it reads the standby's flush LSN from `pg_stat_replication`, and every 30 s it reads the archiver's progress from `pg_stat_archiver`.

The synchronous replication loop connects to the primary, streams WAL records and writes those to segment files. For the synchronous replication loop organization we prioritized simplicity: It runs on its own thread with blocking I/O: read WAL from the socket, write it at its offset, `fdatasync`, and ack. Since there is no async runtime on the commit path, a commit waiting on the listener never waits on the tokio task scheduler, and local NVMe is fast enough that the system doesn’t need a custom async runtime to be efficient.

![WalListener's synchronous replication loop receives, writes, fsyncs and acks WAL, while its async control loop polls pg_stat_replication and pg_stat_archiver on the primary](https://clickhouse.com/uploads/inside_wallistener_open_source_technical_deep_dive_wal_listener_two_loops_9be6d7e0c0.gif)

### Proactive tail upload

When the primary fails, the standby may be missing commits that the listener already acknowledged. The listener uploads that missing WAL to object storage, and the standby replays it before it is promoted. The control plane requests this upload during a failover, but we also upload proactively when the listener can’t reach the primary for 30 secs. This adds redundancy: As soon as the WalListener suspects the primary can be down, it makes sure the tail WAL exists in two places, on its local disk and in object storage. The fast upload minimizes the durability risk in case the primary fails.

Along with the WAL itself, the WalListener writes a small stamp file with its timeline and the flushed LSN. This way the listener's own failure case is covered: a new listener which might start on an empty disk reads the stamp and reports the same LSN, so the control plane knows how far the WAL has been flushed.

WAL is uploaded to object storage with [wal-rus](https://github.com/ClickHouse/wal-rus), our Rust port of WAL-G. Read more about it in this [blog](https://clickhouse.com/blog/walrus-postgres-backups-in-rust).

![When the primary is down, the listener uploads the WAL that only it has to object storage so the standby can replay it](https://clickhouse.com/uploads/inside_wallistener_open_source_technical_deep_dive_wal_listener_tail_upload_5cc05ae4ea.gif)

### Handling a torn WAL segment

When the primary fails, the WAL stream may stop partway through a 16 MiB segment, even in the middle of a WAL record. The final segment then contains valid WAL followed by zero-padding. Because the listener doesn’t parse WAL, it can’t identify the last complete record. It uploads the segment unchanged and lets Postgres validate it during replay.

As the standby replays the segment, Postgres checks each record’s length, link to the previous record, and checksum before applying it. Complete records pass validation. An incomplete final record fails its checksum, and the trailing zeroes fail the length check. Replay stops at the last valid record.

Before promoting the standby, we check where replay stopped. If it stopped in an earlier segment than the latest LSN acknowledged by the listener, we block failover.

![Failover goes ahead when the standby replays into the same segment as the listener's LSN, and is blocked when the standby's WAL ends a segment early](https://clickhouse.com/uploads/inside_wallistener_open_source_technical_deep_dive_wal_listener_torn_segment_replay_0dcc52caed.gif)

## Disaster recovery and backpressure

WalListener is designed to rely on the local disk of the node it runs on. That means it must manage a shared resource, and its local state can also be used to recover in case of failure.

One listener’s WAL should not grow without limit. Every 30 seconds, the listener checks what the primary has already archived and deletes the redundant WAL. The primary’s archiver can get stuck, causing WAL to pile up on the listener. When that happens, the listener archives the segments itself without overwriting anything the primary has already uploaded. Each listener has a disk budget (sized to the primary). If it exceeds that budget, it applies backpressure: it keeps writing WAL but stops acknowledging new WAL to the primary until enough has been archived and deleted.

Keeping WAL on the local disk also lets a listener recover its own state. When it shuts down cleanly or loses its connection to the primary, it writes a small recovery mark containing the last segment and the LSN it has fsynced up to, along with a checksum. If it restarts on the same node, the WAL is still on disk, and the mark identifies exactly how much of it is valid. The listener resumes from that point and can upload any missing WAL archives. If it restarts on a different node, the disk is empty and there is no local mark. The listener instead reads its last position from the stamp in object storage; any WAL it uploaded earlier is already there.

## Running it on Kubernetes

Since the listener needs only a fraction of a CPU, giving it its own VM is inefficient. We run listeners as pods on Kubernetes, with multiple listeners sharing each node’s local NVMe. Kubernetes also lets us pin each pod to a zone and set CPU and memory limits per listener. Our operator manages the listeners as a StatefulSet, with one pod per database. The pods run on a dedicated node pool with local NVMe, in a zone separate from both the primary and the standby.

Kubernetes can move pods during node drains, cluster upgrades, and listener releases. But evicting a listener in sole-acker mode would stall commits on the primary. Before moving a pod, the operator asks the listener through its admin API whether it’s safe to do so. If not, the operator sets the listener’s PodDisruptionBudget to 0 to prevent Kubernetes from evicting it. The operator also manages listener upgrades: it stages the new version, then checks with the listener again immediately before restarting the pod.

A failover can leave the listener in the same zone as the new primary or standby. Once the new standby has caught up, the control plane tells the Kubernetes operator which zones host the primary and standby. The operator moves the listener to the third zone as soon as sole-acker mode ends. This restores one copy of the WAL in each of the three zones.

![The operator waits to move the listener to a free availability zone until it is no longer the sole acker](https://clickhouse.com/uploads/inside_wallistener_open_source_technical_deep_dive_wal_listener_kubernetes_move_4f3e0b4e75.gif)

## Summary

WalListener is built to reduce durability costs without sacrificing performance in any Postgres deployment. It's open source, and just like a standby, it can run on its own machine or be shared with other tenants with most of its timing windows and limits, like the batching window and the disk budget, configurable. It writes WAL to a local directory, archives to S3 or GCS through our open-source wal-rus project, and because it never parses WAL, it works with recent open-source Postgres versions without needing to rebuild for each one.

Try it today in ClickHouse Cloud by selecting one standby with synchronous replication when you provision a database, or later from its Settings page. The [high availability docs](https://clickhouse.com/docs/products/managed-postgres/high-availability) cover all the options.

*Thanks to our colleague Kevin Biju for their extensive review of this post.*


---

## Get started with ClickHouse Managed Postgres today

Interested in seeing how ClickHouse Managed Postgres works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?intent=pg&loc=blog-cta-3529-get-started-with-clickhouse-managed-postgres-today-sign-up&utm_blogctaid=3529)

---