---
title: "ClickHouse release 26.11"
date: "2026-12-01T15:03:06.046Z"
author: "ClickHouse"
category: "Engineering"
excerpt: "ClickHouse 26.11 brings a fully static binary, Vortex support, a new default JOIN optimizer, faster aggregation, a Parquet columns cache, and INSERT ... RETURNING."
---

# ClickHouse release 26.11

The release arrived before the turkey. The blog post took a little longer, but now that we’ve worked our way through the leftovers, it’s time to explore ClickHouse 26.11.

<p>The ClickHouse 26.11 release contains 95 new features &#129383; 364 performance optimizations &#127805; and 932 bug fixes &#129507;.</p>

This month, ClickHouse becomes a fully static binary and adds support for reading and writing Vortex files. The new default JOIN optimizer finds more efficient ways to join your tables, while improvements to the adaptive aggregator help speed up `GROUP BY` queries.

We also extend the experimental columns cache to Parquet, cut unnecessary requests when reading Iceberg tables, and introduce `INSERT ... RETURNING` so you can inspect or summarise data as it’s ingested. There are new functions for working with arrays, JSON strings, and geographic data, plus quotas that let you limit resource use across queries using profile events.

## New contributors

<!-- Add the 26.11 new contributors. -->

[Watch the release presentation](https://clickhouse.com/videos/clickhouse-release-26-11) or [view the slides](https://presentations.clickhouse.com/2026-release-26.11/).

## A fully static binary

### Contributed by Konstantin Bogdanov

## Faster adaptive aggregator

### Contributed by Nihal Miaji

<!-- Section to be written by Zheguang Zhao. -->

## New default JOIN optimizer

### Contributed by Fisnik Kastrati

## Columns cache for Parquet

### Contributed by Alexey Milovidov

## Reading and writing Vortex files

### Contributed by Alexey Milovidov and Maksim Dergousov

## Array permutations and combinations

### Contributed by Michael Artemov

## Functions for JSON strings

### Contributed by Minh Vu and Rohit

## New geo functions

### Contributed by Pulkit Chauhan

## Random ordering with SHUFFLE

### Contributed by kaguya sama and koz9va

## INSERT ... RETURNING

### Contributed by Tyler Hannan and Alexey Milovidov

## Quotas over profile events

### Contributed by Alexey Milovidov

## Fewer requests when reading Iceberg tables

### Contributed by Groene AI, Alexey Milovidov, and Konstantin Vedernikov

## Try it out

<!-- Add the conclusion. -->

---

## Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-cta-3227-get-started-today-sign-up&utm_blogctaid=3227)

---