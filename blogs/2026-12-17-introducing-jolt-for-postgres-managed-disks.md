---
title: "Introducing Jolt for Postgres Managed Disks"
date: "2026-12-17T21:24:13.564Z"
author: "Josh Ventura"
category: "Engineering"
excerpt: "Introducing Jolt for ClickHouse Managed Postgres: a local NVMe writeback cache over Managed Disks that scales storage independently of compute up to 256 TiB while delivering 94–104% of bare NVMe pgbench performance."
---

# Introducing Jolt for Postgres Managed Disks

> **Highlights from this post:**
>
> - Our managed Postgres service now supports up to 256TiB of managed storage, regardless of instance size.
> - This comes with 94–104% of bare local NVMe pgbench performance while backed by EBS durability.
> - 4.7× RDS throughput at ~3.5× lower p99 on `m8gd.4xlarge` (500GiB DB), using default EBS provisioning.
> - Over 21K pgbench TPS even on a 200TB uniform random dataset (`m8idb.16xlarge`). 17K on 20TB (`4xlarge`).
> - Smooth query latency instead of EBS capacity or network latency swings.

Backing our managed Postgres service with NVMe has done wonders for our performance; we’re widely known as the fastest Postgres on the market. NVMe is great. All the same, working with NVMe on modern Cloud Service Providers comes with its own share of limitations:

- Bigger NVMe comes with more compute (RAM, cores)
- NVMe availability limits our selection of machines on CSPs
  - On AWS, NVMe instances are optimized for local storage, so network-heavy work like WAL archiving takes more care.
  - On GCP, NVMe machine shapes come in fixed vCPU-to-disk ratios that don’t fit every deployment.
- Local NVMe doesn’t persist beyond its VM, so our NVMe offering continuously archives WAL to object storage and replicates to HA standbys.

Plenty of services out there offer network-storage-based alternatives, but the industry has done a good job of maintaining a strong dichotomy between the two technologies: you can have a fast Postgres on NVMe or a scalable one on EBS/Hyperdisk. To me, “both” didn’t seem like an unreasonable stretch.

That said, my first reach, technology-wise, turned out to be from an era past, not well suited to the particular demands of a cloud environment. In hindsight, using a single bank of volatile storage for any part of your durability equation is ill-advised, but especially trying to host a writeback cache on top of one would be perilous.

To make a long story short, I found the existing cache technologies lacking (and based on the performance of other managed-disk-based Postgres services, so did everyone else), so I built a new one.

## Meet Jolt on Managed Disks

Today, we are introducing Managed Disks with Jolt, in private preview. Jolt is a device mapper module to use NVMe as a writeback cache over managed disks.

This enables us to offer NVMe-class speeds with EBS- and Hyperdisk-class scalability. In this private preview, databases can grow to 256TiB (recommended extfs inode limitation; the platform itself supports petabytes, and we plan to expand). What this means for our offering:

- **Storage now scales independently of compute.** Our endless customers wanting 20 TiB of disk driven by four VCores will at last find their salvation in this new technology. (Just don’t, like, `select count(*)` or something crazy like that—use `pg_clickhouse` with WalShadow for that).
- **Running out of disk does not mean failover.** You can resize in place without pausing Postgres.
- **More freebie IOPS/Throughput:** Larger stripe counts bring EBS baseline quota to instance baseline performance at no extra cost, and bring our maximum capacity into the petabytes range.

### How does it work

In a nutshell, writeback caches allow dirty data to accumulate on a fast cache device, flushing to a slower (or at least more latent) backing device over time:

![Writeback cache scanning and flushing dirty blocks from local NVMe to backing storage](https://clickhouse.com/uploads/managed_disk_for_clickhouse_managed_postgres_disk_scanner_loop_c6f3d76ccc.gif)

As I mentioned, however, storing a writeback cache on a volatile device jeopardizes the data integrity of the remote copy. Just sending data out in any old order risks inconsistent filesystem metadata or Postgres commit data. So in reality, the dance looks more like this:

![Consistent ordered writeback cache draining from local NVMe to backing storage](https://clickhouse.com/uploads/managed_disk_for_clickhouse_managed_postgres_drain_animation_slide_theme_a757a24abc.gif)

This way, the backing volume can be kept consistent, whether for snapshotting alone, or on a continuous basis for fast transfer on failover (on instances where the fabric can keep up with NVMe’s ***throughput***).

### So what about performance?

Well, I wanted to tell you that our managed disk service comes in at exactly the 26KTPS we see in PostgresBench, but actually, possibly as a consequence of our recent upgrade to Ubuntu 26, I am getting closer to the 24-25K range on bare NVMe, and in the 22-23K range with Jolt (`m8gd.4xlarge`):

| Technology | TPS | p95 | p99 |
| :--- | ---: | ---: | ---: |
| Bare NVMe, worn in then trimmed | 23,821 | 19 | 26 |
| Bare NVMe, worn in, not trimmed | 21,444 | 22 | 31 |
| Managed Disk, as offered today | 22,343 | 24 | 36 |
| Amazon RDS (just for contrast) | 4,706 | 100 | 128 |

Put next to Amazon RDS on the same `m8gd.4xlarge` with a 500GiB dataset and our platform’s default EBS provisioning, our Managed Disk delivers 4.7× the throughput at about 3.5× lower p99. Latency stays smooth instead of swinging when an instance hits its EBS quota. Striping gives us higher IOPS out of the box, and smart caching keeps the hot data close. Next to bare NVMe, the managed disk is currently falling a bit short, which I also attribute to our recent kernel jump. In the meantime, we sit right between the performance of a trimmed and untrimmed NVMe drive (trimming is a kind of garbage collection done so that NVMe can quickly grab free blocks after a lot of writes land). I’m hoping to restore the performance into the higher band shortly.

Mind you, `m8gd` isn’t a great fit for EBS. That’s why I generally choose it as proving grounds: if Jolt can keep up on an instance with a quarter the network IOPS as its NVMe IOPS, it’s doing reasonably well. Architecturally, the whole trick there is to accomplish about 4x more work per backing operation (we take about 0.9 I/Os per transaction against RDS’s 3.4), which comes down to redirty and coalescence.

It’s a good party trick, and it’s completely crucial to keep parity on these smaller instances. An EBS or Hyperdisk volume comes with 3,000 IOPS of freebie quota (and thanks to RAID striping under the hood, we get to cash in on that several times over), but the instance itself has an independent IOPS ceiling across all attached volumes. So if you provision 8 stripes, that’s 24,000 IOPS—but the base ceiling on `m8gd` is 20,000, so those extra 4K count against your burst credits until you can’t use them at all (pending your next reset).

For serious workloads, though, the best equivalent of `m8gd` for pairing with managed disk is going to be `m8idb`. While `m8gd` bursts at 40K IOPS for the 4xlarge class, `m8idb`’s floor is 60K (and it bursts to twice that). There’s no `m8gdb` instance in the lineup. But on `m8idb`, we can sustain good performance well into the hundreds of terabytes range:

| Access Pattern | 90% Hot Set | Hot Set fits in… | TPS (pgbench) | Average Latency |
| :--- | :--- | :--- | ---: | ---: |
| Uniform random | 200 TB | (Instance cannot hold) | 21,079 | 24.3 ms |
| 90% → 5% of data | 10 TB | (Instance cannot hold) | 23,045 | 22.2 ms |
| 90% → 3% of data | 6 TB | (Instance cannot hold) | 23,065 | 22.2 ms |
| 90% → 1.5% of data | 3 TB | NVMe cache (3.8 TB) | 21,820 | 23.5 ms |
| 90% → 0.75% of data | 1.5 TB | NVMe cache (3.8 TB) | 23,835 | 21.5 ms |
| 90% → 0.1% of data | 200 GB | RAM (225 GB) | 39,274 | 13.0 ms |
| 90% → 0.03% of data | 60 GB | `shared_buffers` (59 GB) | 41,648 | 12.3 ms |

As I’m talking `m8idb` up, though, I should level with you: those numbers are from a `16xlarge` instance. Not because we needed the CPU, but because we needed the IOPS. At `4xlarge` class, we are seeing figures in the 15-17K range instead (outside of the fits-in-RAM cases, of course). I’m still digging into what’s going on there, but the 17K mark required provisioning more paid IOPS and then made CPU the bottleneck.

To further level with you, this table also highlights the limitations of pgbench (modeled after TPC-B) as a disk benchmark. Even when the hot set grows well past the 3.8TiB NVMe cache, from 1.5TiB all the way to 200TiB uniform random, throughput stays nearly flat at 21–24K TPS. This technology is magic, but magic has rules and you would still expect a clearer drop once the working set dwarfs the cache… and pgbench isn’t exposing that here.

In light of that, I’ve been working to bolt TPROC-C (HammerDB) to our benchmarking platform. The integration isn’t ready yet, but we plan to include both Managed Disk and TPROC-C in upcoming PostgresBench releases.

For right now, we’re prioritizing this private preview launch, as it will bring us something that new benchmark software cannot: real performance data under real customer workloads. So while my natural inclination is to make the numbers we already have bigger, it’ll be helpful to source some genuinely important numbers from the field (and make those bigger as well). If you’d like to try Managed Disk in private preview, email [postgres-team-support@clickhouse.com](mailto:postgres-team-support@clickhouse.com).

Follow along for more; I’m looking forward to showing you how the figures above leave so much room for improvement.


---

## Get started with ClickHouse Managed Postgres today

Interested in seeing how ClickHouse Managed Postgres works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?intent=pg&loc=blog-cta-3455-get-started-with-clickhouse-managed-postgres-today-sign-up&utm_blogctaid=3455)

---