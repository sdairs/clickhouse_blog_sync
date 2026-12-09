---
title: "Why Postgres synchronous replication doesn't have to cost 3x"
date: "2026-12-09T17:32:58.915Z"
author: "Andrey Chudnovskiy and Gülçin Yıldırım Jelínek"
category: "Engineering"
excerpt: "ClickHouse Managed Postgres uses a lightweight WalListener alongside one standby to provide synchronous high availability with zero data loss, lower compute costs, and NVMe performance."
---

# Why Postgres synchronous replication doesn't have to cost 3x

Synchronous HA with one standby is now in public beta for ClickHouse Managed Postgres. Zero-data-loss Postgres across availability zones usually means paying for three full servers; with this option, you need only a primary and one standby. It provides the durability and availability guarantees of our two-standby option at a lower cost and using less capacity, without slowing down NVMe-backed Postgres.

**What it is:** A primary, one full standby, and a lightweight WAL persistence component we call WalListener. The WalListener is a lightweight container running on a small fraction of primary vCPU (typically about 1/16 of the primary's vCPUs, up to 2 vCPUs), that receives the WAL stream and fsyncs it before acknowledging a commit. It doesn't run a full Postgres engine, which is where most of the cost and capacity savings come from.

This post explains how it works and how we kept the NVMe speed and throughput for Postgres.

## Why two standbys is the standard {#why_two_standbys_is_the_standard}

Two standbys is the most common option for a cross-AZ high availability experience. Many cloud PaaS PostgreSQL services support it, and open source Kubernetes Postgres operators recommend two standbys as the default high availability deployment.

The high availability journey in relational database systems started with a single standby, supported by Oracle, SQL Server, and other enterprise players for many years. With a two-server setup, a standby failure or network partition forces a [partition decision](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/): block write transactions (lose availability) or acknowledge it on one node only (risk durability and consistency).

Switching from two to three servers, spread across failure domains (e.g., cloud deployments are VMs, hosts, racks, or a whole availability zone), eliminates the single-standby limitation. Now the system can sustain the failure of one domain and continue operating without losing availability and durability guarantees by requiring a quorum in which a commit is acknowledged once two of the three nodes have durably written the WAL. Thus one failure never blocks writes and at least one standby has every acknowledged commit so that it can take over if the primary fails.

Two standbys also improve the latency and throughput for synchronous replication, as described in a previous post: [PostgresBench: Measuring the impact of High Availability on Managed Postgres performance](https://clickhouse.com/blog/postgresbench-ha).

However, two standbys come with increased costs:

* **Higher compute cost:** A second standby makes multi-AZ durability with zero [RPO](https://en.wikipedia.org/wiki/IT_disaster_recovery#Recovery_Point_Objective) more expensive, exceeding the price offered by shared-storage deployments.  
* **Multi-AZ capacity requirement:** Many public cloud regions face severe capacity shortages, so allocating compute in three different AZs takes longer.

## Replacing the second standby {#replacing_the_second_standby}

When both standbys are fully functional PostgreSQL servers, each one does all of the following:

1. Persists WAL locally, acknowledging it to the primary so it can consider the transaction durable.  
2. Replays the changes and materializes all Postgres database objects.  
3. Remains ready to step up as a primary when promoted.

The first point ensures data durability; the others allow the server to become primary. For two standbys across different AZs, the second standby does all this work to cover the extremely unlikely scenario of two failure domains going down.

A reasonable trade-off is to allow one hot standby to do full PostgreSQL work while the other focuses solely on WAL persistence. This setup maintains full multi-AZ durability guarantees and keeps redundancy to sustain the failure of any single component without losing the availability or a write quorum.

The idea of separating WAL persistence from the rest of Postgres processing is not new:

* PostgreSQL has shipped the `pg_receivewal --synchronous` mode designed to support durability improvements since PostgreSQL 9.5 (as `pg_receivexlog` until PostgreSQL 10).  
* Shared-storage PostgreSQL offerings, such as Amazon Aurora, Databricks Lakebase, and Azure HorizonDB, separate WAL persistence from other database work and replicate it across failure domains.

We’re introducing this option for Postgres deployments running on locally attached NVMe disks. Single-standby HA on [ClickHouse Managed Postgres](https://clickhouse.com/cloud/postgres) maintains sub-millisecond commit times, faster page access, and other local NVMe disk advantages, while dramatically reducing the cost of uncompromised durability. 

![](https://clickhouse.com/uploads/postgres_sync_replication_dec2026_image1_f1453841a5.gif)

## WalListener {#wallistener}

WalListener is a lightweight component we built for synchronous HA with one standby. We built it to ensure the durability of the Postgres WAL stream at minimal compute cost, without latency or throughput trade-offs.

WAL segments are persisted on the listener's container drive. We use locally attached NVMe, so commit latency and throughput remain consistently under 1ms, even when the standby is degraded.

WalListener can run on isolated VMs or Kubernetes operators. For ClickHouse Managed Postgres we opted for the Kubernetes operator, which:

1. Keeps costs low, allowing us to offer a single standby HA option for price sensitive use cases, where multi-AZ, instant durability is nonetheless a hard requirement.  
2. Allows dynamic placement of the listeners on the availability zones alternative to the primary and standby. If a replacement standby lands on the same AZ as the WalListener, the operator moves the listener to a different zone.  
3. Maintains isolation with reasonably-guaranteed resources and limits based on server size.

We’ll cover the internals of WalListener in a future post, along with the open source release of the codebase.

## Fault tolerance with WalListener {#fault_tolerance_with_wallistener}

In this section, we review how one standby and WalListener reacts to system failures to guarantee data durability and minimize disruptions when a failure occurs. In **normal operation**, WalListener runs in **two-acker mode**: the standby and WalListener both receive the WAL stream, and the primary confirms a commit as soon as either of them acknowledges it.

### What happens in the event of a network blip on the standby?

WalListener continues acknowledging WAL records, maintaining throughput. 

The listener also learns from the primary that the standby has disconnected, and switches to **sole-acker mode**, where it is the only node acknowledging commits:

* WalListener stops batching fsyncs and acknowledges each WAL record as soon as it’s on disk, to maintain sub-millisecond commits.  
* The Kubernetes operator holds off node drains, cluster upgrades and listener upgrades while the listener is in solo-acker mode.

![](https://clickhouse.com/uploads/postgres_sync_replication_dec2026_standby_network_v2_1cf32149dc.gif)

When the standby recovers, it catches up with the primary on its own, without involvement of any external control plane components. The WalListener moves back to **two-acker mode**.

### What happens if the primary fails while the standby is ahead?

![](https://clickhouse.com/uploads/postgres_sync_replication_dec2026_standby_ahead_v2_1b326ea6e5.gif)

When the primary fails, the control plane compares the standby's LSN with WalListener's. The primary confirms a commit only after one of them has acknowledged it, so if the standby is at or ahead of WalListener, it already has every acknowledged transaction. The standby is promoted right away, nothing needs to be uploaded, and no acknowledged commit is lost. WalListener then reconnects to the new primary and keeps acknowledging commits, in sole-acker mode until a new standby comes up.

### What happens if the primary fails while the standby is behind?

![](https://clickhouse.com/uploads/postgres_sync_replication_dec2026_standby_behind_v2_fe7e6dd88c.gif)

WalListener detects the primary failure and uploads the accumulated WAL segments to the archive. Failover machinery has the standby replay the uploaded WAL then promotes it without losing the most recent transactions.

### What if the standby never recovers?

WalListener continues operating in **sole-acker mode** until a new standby comes up.

### What if the primary fails while no hot standby is ready?

This is highly unlikely, but it does mean downtime while a new primary comes up. WalListener still uploads the failed primary’s WAL, so the new primary will recover with the latest acknowledged transactions.

## Summary {#summary}

Synchronous HA with one standby is an important addition to ClickHouse Managed Postgres deployment options. Along with Async HA, it gives customers a choice between two replication models. Asynchronous replication confirms a commit before the standby has received it, which keeps commits fast, but the most recent transactions may not have reached the standby yet if it has to take over. Synchronous replication waits for that confirmation, giving a full durability guarantee with zero RPO.

For business-critical workloads that need the strongest availability, we still recommend two standbys. With two, a hot standby is still ready when one fails, and you stay protected during a prolonged zone outage, when provisioning replacements can be slow.

Synchronous HA with one standby is now available in public beta in all ClickHouse Managed Postgres public regions across AWS and GCP. Try it today in ClickHouse Cloud by selecting one standby with synchronous replication when you provision a database, or later from its Settings page. The [high availability docs](https://clickhouse.com/docs/products/managed-postgres/high-availability) cover all the options.

*Thanks to our colleagues David Wheeler and Manan Gupta for their extensive review of this post.*

---

## Get started with ClickHouse Managed Postgres today

Interested in seeing how ClickHouse Managed Postgres works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?intent=pg&loc=blog-cta-3335-get-started-with-clickhouse-managed-postgres-today-sign-up&utm_blogctaid=3335)

---