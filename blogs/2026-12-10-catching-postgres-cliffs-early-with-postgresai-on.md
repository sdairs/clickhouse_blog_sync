---
title: "Catching Postgres cliffs early with PostgresAI on ClickHouse Managed Postgres"
date: "2026-12-10T20:29:06.152Z"
author: "Nik Samokhvalov"
category: "Engineering"
excerpt: "PostgresAI now supports ClickHouse Managed Postgres, adding continuous health checks, Cliffs & Walls forecasting, and agent-friendly root cause analysis for your Postgres service."
---

# Catching Postgres cliffs early with PostgresAI on ClickHouse Managed Postgres

> This is a guest post from Nik Samokhvalov, founder of PostgresAI.

AI coding agents ship more code, which means more concurrent queries, faster schema churn, and harder-to-catch Postgres regressions. When latency spikes overnight, autovacuum falls behind, or you test a risky migration on ClickHouse Managed Postgres, Query Insights and Performance Advisor in the ClickHouse Cloud console are the first place to look. For teams that also want longer-term health analysis and forecasting, PostgresAI is an external tool they can connect -- without risking production data.

Today we are announcing PostgresAI support for **ClickHouse Managed Postgres**.

> ClickHouse Managed Postgres already includes Query Insights and Performance Advisor (coming soon) in the ClickHouse Cloud console for query performance, monitoring and recommendations. PostgresAI is an external tool that teams can connect to their ClickHouse Managed Postgres service for continuous health analysis and forecasting.

With this support, we bring PostgresAI's continuous database health analysis and Monitoring v4 engine right alongside ClickHouse Cloud host metrics.

This goes beyond raw charts. Once connected, you get:

- **Proactive problem forecasting (Cliffs & Walls):** Forecasts for storage and bloat walls, XID limits, and performance cliffs before production hits them.
- **Automated health checks and prioritized Issues:** Concrete fixes for unused or redundant indexes, bloat, autovacuum lag, `xmin` horizon holds, and risky settings, plus weekly health reports.
- **Deep Postgres telemetry in Parquet:** Continuous Active Session History (ASH), Average Active Sessions (AAS) for database SLOs, `pg_stat_statements` rates and workload share, lock chains, and ClickHouse Cloud host stats -- all queryable with standard DuckDB SQL.
- **An agentic troubleshooting loop:** Native CLI (`npx pgai`) and MCP tools so coding agents can investigate incidents and compare torn-down test clusters without touching production data.

We have been running this stack internally for months across our own database experiments, including the benchmarks behind recent [Postgres.FM](https://postgres.fm) episodes. Every time we spin up a test cluster, run a workload, and tear it down, the Parquet archive stays in S3 (stored on the PostgresAI side) so we can compare wait events, buffer hits, and host I/O side by side later. Now that same workflow works directly on ClickHouse Managed Postgres.

## Three ways teams use PostgresAI on ClickHouse Managed Postgres

1. **Root cause analysis after a spike already recovered.** Point-in-time `pg_stat_activity` checks miss short spikes that end before anyone opens `psql`. PostgresAI records continuous wait-event history (with honest `CPU*` wait-gap labels), lock-blocker chains, `pg_stat_statements` deltas, and ClickHouse Cloud host CPU, memory, and disk stats in one Parquet archive. Hours later, you or your agent can trace a spike down to the exact blocking `queryid` and normalized SQL in seconds.
2. **Catching cliffs before they page you.** Your first automated health check runs within 30 minutes, followed by weekly health reports and **Cliffs & Walls** forecasting. PostgresAI tracks trajectories toward storage walls, bloat limits, XID wraparound, and saturation cliffs, then opens prioritized Issues with evidence and concrete SQL fixes.
3. **Comparing database experiments after you tear down the test cluster.** When you test a new index, migration, or parameter change on a staging or temporary ClickHouse Managed Postgres cluster, `pgai-mon` writes wait events, buffer hits, WAL volume, lock waits, and host I/O to S3 Parquet. Because the archive stays queryable for your plan's full retention window, you and your agent can inspect torn-down clusters in the Console UI, `npx pgai mon sql`, or MCP as if they were still running.

![PostgresAI Monitoring v4 and ClickHouse Managed Postgres architecture diagram](https://clickhouse.com/uploads/postgresai_clickhouse_managed_postgres_pgai_architecture_0ab0962e4b.png)
*PostgresAI Monitoring v4 + ClickHouse Managed Postgres architecture: single Rust collector (pgai-mon), day-partitioned Parquet in S3, and embedded DuckDB SQL shared by Console dashboards, CLI, and MCP.*

## What Monitoring v4 collects

Classic Prometheus and Grafana stacks carry heavy container overhead and force engineers (or coding agents) to write brittle PromQL just to link a slow `queryid` with wait events and host CPU. We rebuilt Monitoring v4 around a single Rust binary (`pgai-mon`), day-partitioned Parquet files, and embedded DuckDB.

| Domain | What is collected | Why it matters |
|---|---|---|
| **Active Session History (ASH)** | Continuous wait-event sampling by `wait_event` and `query_id`, with honest `CPU*` wait-gap labels ([gaps.wait.events](https://gaps.wait.events)) | Exposes short spikes and lock storms even after recovery |
| **Query workload** | Full `pg_stat_statements` coverage (execution, planning, buffers, WAL) plus normalized query texts | Per-second rates, per-call averages, and workload share |
| **Locks & transactions** | Lock-wait chains (blocker and blocked queries, transaction age), long transactions, `idle in transaction` | Links blocked queries straight to the exact blocking SQL |
| **Autovacuum, bloat & wraparound** | Active workers, vacuum queue, dead tuples, `xmin` horizon holders, table/index bloat estimates, unused/redundant/invalid indexes | Flags XID/MultiXact wraparound risk and index waste before incidents |
| **WAL, checkpoints & I/O** | WAL generation rate, checkpoint timing and buffers, `pg_stat_io`, replication lag, replication slots, archive lag | Correlates write spikes and I/O stalls with host disk metrics |
| **ClickHouse Cloud host telemetry** | Unified `host_*` vCPU, memory, storage, and network metrics | Stored in the same Parquet archive as Postgres internals |
| **Safety & agent guardrails** | Dedicated read-only `postgres_ai_mon` (`pg_monitor`), metadata-only (no table rows), isolated read-only SQL worker | Annotated MCP tools with zero arbitrary SQL against production Postgres |

## Built for both humans and AI coding agents

- **Standard SQL and dashboard digests:** Inspect any Console dashboard URL via `npx pgai mon dashboard`, run read-only SQL with `npx pgai mon sql`, or register the MCP server in one command (`npx pgai mcp install`) so your agent reads prioritized Issues and telemetry directly.
- **Open-source Postgres 17-19 skills (`npx pgai skills`):** One command installs our PostgresAI observability skill and our Postgres 17-19 engineering skills. Ranked #1 across Codex/GPT, Claude, and Gemini in our [public benchmark](https://postgres.ai/blog/20261207-postgres-agent-skills), they guide how your agent troubleshoots incidents and verifies fixes before touching production.

## Connect ClickHouse Managed Postgres in minutes

PostgresAI detects ClickHouse Managed Postgres automatically from your `.pg.clickhouse.cloud` hostname in both the CLI and the MCP server (`deploy_monitoring`):

<pre><code type='click-ui' language='bash'>
npx pgai auth login

# Pass credentials via environment variables (or ~/.pgpass for Postgres)
export CLICKHOUSE_KEY_ID='&lt;key-id&gt;'
export CLICKHOUSE_KEY_SECRET='&lt;key-secret&gt;'
export PGPASSWORD='&lt;password&gt;'

# Deploy monitoring with ClickHouse Cloud host metrics
npx pgai mon deploy 'postgresql://&lt;admin_user&gt;@&lt;host&gt;.pg.clickhouse.cloud:5432/postgres?sslmode=require'
</code></pre>

Or install the skills (`npx pgai skills`) and ask your coding agent to set up PostgresAI for your ClickHouse Managed Postgres cluster -- it knows the steps.

Two details built for ClickHouse Managed Postgres:

- **Automatic ClickHouse Cloud host metrics:** Pass a ClickHouse Cloud Basic Service API Reader key via `CLICKHOUSE_KEY_ID` and `CLICKHOUSE_KEY_SECRET` (never in CLI arguments). PostgresAI resolves your organization and service automatically and pulls vCPU, memory, and disk stats alongside Postgres telemetry. See the [ClickHouse docs](https://clickhouse.com/docs/products/cloud/features/admin-features/api/openapi) for how to create an API key.
- **IP allowlist friendly:** If your service restricts inbound IPs, run `npx pgai mon deploy '<url>' --ip-first`. PostgresAI reserves the monitoring host's static IP first and prints the exact `/32` CIDR to allow, then finishes deployment with `--ip-allowed`.

![PostgresAI Console v4 native Active Session History dashboard](https://clickhouse.com/uploads/postgresai_clickhouse_managed_postgres_pgai_console_ash_dashboard_v2_43f56192a4.png)
*PostgresAI Console v4 native dashboard: flush Active Session History (ASH) wait-event bars with CPU\*, hover Window p95 · p99, pinned Total AAS and per-wait-event percentile legend, per-chart >\_ handoff, and top-right >\_ Work with AI button.*

## What an agentic investigation looks like

When you inspect dashboards in `console.postgres.ai`, you can hand off to an AI agent at any point. Every chart has a `>_` icon, and every dashboard has a **Work with AI** button in the top-right corner.

You can also ask Claude Code, Codex, Cursor, or Antigravity directly: *"Why did latency spike overnight on my ClickHouse Managed Postgres cluster?"* With `npx pgai` installed, the agent runs a read-only loop without touching production data:

1. **Check active findings:** `npx pgai issues list` surfaces open health Issues (bloat, index waste, autovacuum lag).
2. **Read the dashboard digest:** `npx pgai mon dashboard "<console-url>"` pulls a compact baseline-vs-peak summary and the exact SQL behind each chart.
3. **Drill into raw telemetry:** `npx pgai mon sql --project my-ch-pg "..."` traces the wait-event spike to the blocking `queryid`, normalized SQL, and host CPU/I/O, then drafts a fix or migration for your review.

## Free-form incident forensics with pgai mon sql

You do not have to write telemetry SQL by hand. Your coding agent writes these queries (or grabs the filled SQL from any dashboard via `npx pgai mon dashboard`) and runs them against the Parquet archive:

**Agentic flow via CLI / MCP:**

<pre><code type='click-ui' language='bash'>
# Top 5 wait events and up to 5 query_ids per event over the last hour
npx pgai mon sql --project my-ch-pg "
  select
    concat_ws(':', nullif(labels['wait_event_type'], 'CPU*'),
              labels['wait_event']) as wait_event,
    sum(value)::int as samples,
    array_to_string(list(distinct labels['query_id'])[:5], ', ')
      as top_queryids
  from pgai_samples('pgwatch_wait_events_total',
    [['datname', '!=', 'server_process']],
    epoch_ms(now() - interval 1 hour), epoch_ms(now()))
  where not stale
  group by 1 order by 2 desc limit 5
"

wait_event          samples  top_queryids
------------------  -------  -----------------------------------------
Lock:transactionid      171  -7514152763537218973, -2835399305386018931
LWLock:LockManager       38  482910447182930112, -7514152763537218973
CPU*                     31  881203419901283741, 482910447182930112
IO:DataFileRead          14  -370359998942231564
Client:ClientRead         8  881203419901283741
</code></pre>

From there, the agent joins `query_text_names` to print the blocking SQL and propose a fix (see the full [SQL reference](https://postgres.ai/docs/monitoring/sql-reference)). Every query runs in an isolated, read-only SQL worker with strict resource limits, so ad-hoc exploration never disrupts collection.

## What to expect in the first hour (and after)

- **Within 5 minutes:** Native Console dashboards populate ASH wait-event timelines, top queries, buffer cache efficiency, and ClickHouse Cloud host stats.
- **Within ~30 minutes:** Your first automated health check opens prioritized Issues for index waste, bloat, autovacuum lag, `xmin` horizon holds, and risky settings.
- **After 24 hours and weekly:** Ongoing checks track query and wait-event trends, and weekly health reports highlight what changed across your workload.

## Open-source core, managed platform for teams and agents

The Monitoring v4 collector (`pgai-mon`), CLI, MCP server, and Postgres 17-19 skills are **Apache 2.0 open source** at [github.com/postgres-ai/postgresai](https://github.com/postgres-ai/postgresai), with Grafana dashboards included if you self-host.

For day-to-day work, most teams use the **managed PostgresAI service** ([console.postgres.ai](https://console.postgres.ai)). We run the monitoring stack for you and add:

- **Native Console dashboards** built for fast Postgres triage (self-hosted users get Grafana).
- **Cliffs & Walls forecasting, automated health checks, and prioritized Issues** that turn raw metrics into ranked fixes.
- **Smart alerts and weekly health reports** to email or Slack so regressions never hide for weeks.

## Try it today

Get started in minutes:

- **With your AI coding agent:** Run `npx pgai skills` to install our Postgres 17-19 skill pack and connect ClickHouse Managed Postgres from your terminal.
- **In PostgresAI Console:** Start at [console.postgres.ai/addorg](https://console.postgres.ai/addorg).
- **Source code:** Browse the CLI, MCP server, collector, and skills at [github.com/postgres-ai/postgresai](https://github.com/postgres-ai/postgresai).
- New to ClickHouse Managed Postgres? Get started at [clickhouse.com/cloud/postgres](https://clickhouse.com/cloud/postgres).


---

## Get started with ClickHouse Managed Postgres today

Interested in seeing how ClickHouse Managed Postgres works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?intent=pg&loc=blog-cta-3356-get-started-with-clickhouse-managed-postgres-today-sign-up&utm_blogctaid=3356)

---