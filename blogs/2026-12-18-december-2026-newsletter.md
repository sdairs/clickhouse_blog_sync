---
title: "December 2026 Newsletter"
date: "2026-12-18T10:06:45.416Z"
author: "Mark Needham"
category: "Community"
excerpt: "We’re almost at the end of 2026, but before we head into the holiday season, there’s plenty happening in the ClickHouse community to catch up on."
---

# December 2026 Newsletter

We’re almost at the end of 2026, but before we head into the holiday season, there’s plenty happening in the ClickHouse community to catch up on.

We round up our AWS re:Invent announcements, including Amazon S3 Tables support going GA and ClickHouse support in dbt Platform entering public beta.

Alexey Milovidov turns aircraft-position data into an animation of the FAA outage, with frames rendered directly from SQL. Meanwhile, Schema Advisor suggests schema changes and replays your workload to check their impact before asking for approval.

Elsewhere, we meet Manik Dua from Atlys and catch up on PostgreSQL 19, replication, and durable workflows in our Postgres round-up.

## Featured community member: Manik Dua

![Manik Dua, Vice President of Data at Atlys — featured community member, December 2026.](</uploads/41ada32d558e615959bcb60f_b19f98c4f3.png>)

This month's featured community member is [Manik Dua](https://www.linkedin.com/in/manikdua-/), VP of Data at Atlys, a visa-processing platform.

At Open House Bangalore, Manik [shared how Atlys rebuilt its data stack around ClickHouse](https://clickhouse.com/blog/atlys-rebuilds-data-stack-on-clickhouse-cloud). He explained how product events, visa applications and fulfilment data had ended up across five separate pipelines, making it difficult to answer questions that crossed those systems.

The Atlys team brought that data together in ClickHouse, then moved from self-hosting to ClickHouse Cloud over 30 days. They used parallel writes, backfills and validation before switching reads over. Following the migration and the team's query tuning, one dashboard's load time came down from 8.1 seconds on the self-hosted cluster to just 1.15 seconds using ClickHouse Cloud.

Fulfilment teams can now spot groups of visa applications stuck waiting for an appointment and act sooner, with alerts that combine processing events, application records, and key dates.

## ClickHouse raises $500 million Series E

![ClickHouse raises $500 million Series E](</uploads/491290f6f0fc595b4718201f_993e021711.png>)

We've raised $500 million in a Series E round led by Growth Equity at Goldman Sachs Alternatives, valuing ClickHouse at $25 billion. Nikesh Arora, Chairman and CEO of Palo Alto Networks, has also joined our board.

The funding will support further investment in our core real-time analytics and data warehousing business, alongside ClickHouse Managed Postgres, ClickHouse Observability, Langfuse, and ClickHouse Security.

➡️ [Read the article](<https://clickhouse.com/blog/clickhouse-raises-500-million-series-e>)

## ClickHouse release 26.11

![ClickHouse release 26.11](</uploads/4b4c63f77c1e9f52c16b0c0d_9b37fadc2d.png>)

Our penultimate release of 2026 enables the cost-based JOIN optimizer by default. It compares possible join orders and chooses the one with the lowest estimated cost.

INSERT ... RETURNING lets you calculate a summary of an incoming batch of data as you insert it, without querying the whole destination table.

We've also added support for the Vortex file format, there are improvements for querying data in Parquet and Iceberg, the experimental columns cache now supports Parquet, and more!

➡️ [Read the article](<https://clickhouse.com/blog/clickhouse-release-26-11>)

## ClickHouse announcements at AWS re:Invent 2026

![ClickHouse announcements at AWS re:Invent 2026](</uploads/936f040c35fcf24d370752bb_eecd2c6376.png>)

Alex Francoeur and Aditya Chidurala round up our announcements from AWS re:Invent. 

Amazon S3 Tables support is now generally available and ClickHouse support in dbt Platform has entered public beta.

The recap also covers a waitlist for Iceberg CDC and private previews for cross-region replication on AWS and outbound AWS PrivateLink.

➡️ [Read the article](<https://clickhouse.com/blog/aws-reinvent-2026>)

## The day the sky emptied: rendering the FAA outage with ClickHouse FORMAT PNG

![The day the sky emptied: rendering the FAA outage with ClickHouse FORMAT PNG](</uploads/3662dc213d9ca4b7c33c4286_4396cd6587.png>)

Alexey Milovidov uses aircraft-position data to reconstruct the recent FAA outage as an animation. 

The walkthrough shows how to turn latitude and longitude into pixels and use ClickHouse’s FORMAT PNG to render frames directly from SQL.

➡️ [Read the article](<https://clickhouse.com/blog/faa-outage-clickhouse-format-png>)

## Postgres Round-up

![Postgres Round-up](</uploads/postgres_roundup_december_2026_3178807317.png>)

- [PostgreSQL 19 on ClickHouse Managed Postgres, from day one](<https://clickhouse.com/blog/postgresql-19-on-clickhouse-managed-postgres-from-day-one>) — ClickHouse Managed Postgres supports PostgreSQL 19, with a look at the release’s new capabilities and the work behind day-one availability.
- [Why Postgres synchronous replication doesn’t have to cost 3x](<https://clickhouse.com/blog/why-postgres-synchronous-replication-doesnt-have-to-cost-3x>) — WalListener adds a lightweight WAL durability participant to Managed Postgres synchronous replication, reducing the need for a second full standby.
- [Postgres to ClickHouse: 5 Proven Ways to Move or Sync Data](<https://selfhost.dev/blog/postgres-to-clickhouse-ways-to-move-data/>) — Dr. Somya Hallan wrote a guide to pairing PostgreSQL transactions with ClickHouse analytics, comparing loading, replication and query-pushdown options.
- [Durable and auditable workflows with DBOS and ClickHouse Managed Postgres](<https://clickhouse.com/blog/dbos-clickhouse-managed-postgres-durable-workflows>) — Qian Li combines DBOS, Managed Postgres, and WalShadow to recover interrupted workflows and analyze their execution history in ClickHouse.
- [Hints and hazards: pg\_plan\_advice in PG19](<https://clickhouse.com/blog/pg-plan-advice-postgresql-19>) — Colton Shepard demonstrates when `pg_plan_advice` helps PostgreSQL 19 and how previously useful hints can become performance problems.
- [Follow the WAL: Postgres to analytics on ClickHouse, Snowflake and Databricks](<https://clickhouse.com/blog/follow-the-wal-postgres-to-analytics>) — Lionel Palacin and Gülçin Yıldırım Jelínek explain the difference between fast row ingestion and complete transaction visibility when moving Postgres data into analytics systems.
- [Catching Postgres cliffs early with PostgresAI on ClickHouse Managed Postgres](<https://clickhouse.com/blog/postgresai-clickhouse-managed-postgres>) — ClickHouse Managed Postgres now works with PostgresAI. Nik Samokhvalov shows how to use it for historical performance evidence and capacity forecasting.
- [pg\_clickhouse 0.11.1: Now with pgvector, UPDATE, DELETE pushdown](<https://clickhouse.com/blog/pg-clickhouse-0-11-1>) — David Wheeler introduces vector-query and write-operation pushdown in pg_clickhouse 0.11.1.

## ClickHouse forecasting and anomaly detection with time series foundation models

![ClickHouse forecasting and anomaly detection with time series foundation models](</uploads/9eb5b2070b97b591c40b5f0b_1b0c801383.png>)

Gil Raphaelli demonstrates how to do forecasting and anomaly scoring in ClickHouse, by connecting it to an external TimesFM model server.

The tutorial includes a Docker Compose example and shows how known events can influence forecasts. It is a local evaluation exercise: the model weights restrict commercial and production use.

➡️ [Read the article](<https://clickhouse.com/blog/clickhouse-time-series-foundation-models>)

## How we built an AI agent you can trust with your production tables

![How we built an AI agent you can trust with your production tables](</uploads/a0c104e39360e853c700cc18_79ee8a4ae1.png>)

Amy Chen introduces Schema Advisor, an  agent that uses your query log to suggest schema changes. 

It turns those recommendations into explicit SQL plans and replays your workload to check their impact before asking you to approve execution.

It's out in private-preview at the moment and we're always looking for people to help test it out.

➡️ [Read the article](<https://clickhouse.com/blog/how-we-built-an-ai-agent-you-can-trust-with-your-production-tables>)

## Quick reads

- Al Brown shows how [clickhousectl 1.0 lets agents request scoped cloud permissions](<https://clickhouse.com/blog/clickhousectl-1-0-agent-permission-negotiation>) for people to approve.
- The [Grafana plugin 4.25](<https://clickhouse.com/blog/clickhouse-grafana-plugin-4-25>) adds an OpenTelemetry metrics browser, better JSON and Map exploration, and SQL editor improvements.
- ClickStack’s [latest round-up](<https://clickhouse.com/blog/whats-new-in-clickstack-november-2026>) adds richer trace charts, reusable dashboard filters, and more ways to retain context during investigations.
- Hannah Igboke shares [lessons from her certification attempt](<https://medium.com/@HannahIgboke/i-didnt-pass-the-clickhouse-certified-developer-exam-here-s-how-to-prepare-better-than-i-did-7f74395b1b02>) and an unofficial hands-on lab for practicing ClickHouse under time pressure.
- Mohammad Lareb Zafar explores how roughly [5 TiB of GitHub event columns occupy 423 GiB in ClickHouse](<https://medium.com/@zlareb1/ran-it-on-clickhouse-1-5-tib-of-github-events-in-423-gib-6eaa660b05d4>), using queries readers can try on the public playground.
- Alex Georgiev tests when [scan-time string filtering reduces query memory](<https://dev.to/alexgeorgiev17/clickhouse-2610s-string-filter-during-scan-cuts-a-selective-like-querys-memory-25-fold-228j>) and shows how PREWHERE, predicate choice, and selectivity affect the result.
- Orestis Ioannou introduces [Quarry, a ClickHouse-native TypeScript query builder](<https://dev.to/oorestisime/introducing-quarry-type-safe-clickhouse-queries-for-typescript-7en>) with composable SQL, inferred result types, and an experimental schema-introspection CLI.

## Upcoming events

### Global virtual events

* [v26.12 Community Call](https://riverside.com/w/tyler-hannans-studio/26-12-clickhouse-release-call) - Dec 17, 2026
* [Webinar: Run Complex JOINs on ClickHouse: Fast, Reliable, and Modern](https://clickhouse.com/company/events/20270120-AMER-WBN-JOINS) - Jan 20, 2027 (AMER)

### Virtual training

* [ClickHouse Fundamentals: Getting Started with ClickHouse on AWS](https://clickhouse.com/company/events/202612-AMER-ClickHouse-Fundamentals-Getting-Started-on-AWS) - Dec 17, 2026
* [ClickHouse Fundamentals](https://clickhouse.com/company/events/202612-APJ-EMEA-ClickHouse-Fundamentals) - Dec 22, 2026
* [ClickHouse Fundamentals: Getting Started with ClickHouse on AWS (APJ)](https://clickhouse.com/company/events/202701-APJ-ClickHouse-Fundamentals-Getting-Started-on-AWS) - Jan 6, 2027
* [ClickHouse Fundamentals: Getting Started with ClickHouse on AWS (EMEA)](https://clickhouse.com/company/events/202701-EMEA-ClickHouse-Fundamentals-Getting-Started-on-AWS) - Jan 6, 2027
* [Building and Improving Voice AI Agents with Langfuse](https://clickhouse.com/company/events/20270119-APJ-WBN-Voice-AI-Agents-Langfuse) - Jan 28, 2027

### Events in AMER

* [Holiday House](https://clickhouse.com/company/events/202612-AMER-Holiday-House-Salt-Lake-City) - Salt Lake City - Dec 17, 2026
* [Good Work Hackathon](https://luma.com/clickh-j96d) - Virtual, - Jan 4, 2027 (kickoff) 
* [Bellevue Data Engineering Meetup with ClickHouse](https://luma.com/clickh-xsfr) - Bellevue, WA - Jan 19, 2027
* [Hands-on training: Agent Observability with Langfuse](https://luma.com/rw5088ly) - San Francisco - Jan 20, 2027
* [San Francisco Data Engineering Meetup with ClickHouse](https://luma.com/sjlte6rf) - San Francisco - Jan 21, 2027
* [Boston Data Engineering Meetup with ClickHouse](https://luma.com/c3coavvj) - Boston - Jan 26, 2027
* [New York Data Engineering Meetup with ClickHouse @ Modal](https://luma.com/5skuoir5) - New York - Jan 28, 2027
* Utah Tech Week - Salt Lake City - Feb 1-6, 2027
* [Microsoft AI Summit](https://frontiertour.microsoft.com/flow/microsoft/tour/globallanding/page/globalhome) - Chicago - Feb 2, 2027
* [RMCS 2027](https://rmcs27.myexpoonline.com) - Colorado Springs - Feb 8–11, 2027
* [WEST 2027](https://www.westconference.org) - San Diego - Feb 16–18, 2027
* FABCON & SQLCON - Atlanta - Mar 8–12, 2027
* Google Cloud Next - Las Vegas - Apr 13–15, 2027
* ClickHouse Meetup - Curitiba, BR - Jan 28, 2027
* PGDay By ClickHouse - Recife, BR - Jan 30, 2027
* ClickHouse Meetup - São Paulo, BR - Feb 25, 2027

### Events in EMEA

* [AI Builders and Databases Meetup Dubai](https://luma.com/clickh-35zf) - Jan 14, 2027
* [Build it. Trace it. Ship it. a Demo Night with Langfuse](https://luma.com/clickh-1tj5) - Paris - Jan 21, 2027
* [Langfuse Meetup Tel Aviv](https://luma.com/h4iy2d5c) - Tel Aviv - Jan 25, 2027
* [Langfuse Hands-on Workshop Tel Aviv](https://luma.com/05j6f6io) - Tel Aviv - Jan 26, 2027
* [Scaling Data Systems Amsterdam — a meetup with ClickHouse](https://luma.com/clickh-bom3) - Amsterdam - Jan 26, 2027
* [AI Builders and Databases Meetup London](https://luma.com/clickh-9wm2) - London - Jan 28, 2027
* FOSDEM PGDay 2027 - Brussels - Jan 28–29, 2027
* FOSDEM 2027 – Brussels (ClickHouse Stand) - Brussels - Jan 30–31, 2027
* [Models Meet Data — a Techarena Lunch Panel by ClickHouse](https://luma.com/clickh-mudw) - Stockholm - Feb 4, 2027
* [Build it. Trace it. Ship it. — London AI Demo Night with Langfuse](https://luma.com/clickh-gg11) - London - Feb 9, 2027
* [Middle East Banking & AI Analytics Summit](https://mebankingai.com/) - Dubai - Feb 4, 2027
* CERN PGDay 2027 - Geneva - Feb 12, 2027
* Booster Conference 2027 - Bergen - March 18, 2027
* DevOps Pro Europe 2027 - Riga - May 26-28, 2027

### Events in APJ

* [Builder Show & Tell with Langfuse](https://luma.com/skl64qf9)
* [ClickHouse for Starters : Realtime Applications - Japan - Jan 20, 2027](https://clickhouse.com/ja/company/events/202701-APJ-Webinar-Japan-ClickHouseForStarters-AgenticAnalytics)
* Webinar: [Building and Improving Voice AI Agents with Langfuse](https://clickhouse.com/company/events/20270119-APJ-WBN-Voice-AI-Agents-Langfuse) - Jan 28, 2027
* Microsoft Frontier Tour Sydney - 04 Feb, 2027
* Microsoft Frontier Tour Mumbai - 10 Feb, 2027
* AWS Summit Sydney - Apr 21-22, 2027
* AWS Summit Bengaluru - Apr 28-29, 2027
* AWS Summit Singapore - Apr 28, 2027
* AWS Summit Seoul - May 19-20, 2027
* AWS Summit Mumbai - May 24, 2027
* AWS Summit Hong Kong - May 26, 2027
* AWS Summit Japan - Jun 16-17, 2027

---

## Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-cta-3462-get-started-today-sign-up&utm_blogctaid=3462)

---