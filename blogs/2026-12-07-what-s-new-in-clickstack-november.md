---
title: "What’s new in ClickStack - November"
date: "2026-12-08T16:31:07.091Z"
author: "The ClickStack Team"
category: "Product"
excerpt: "November’s ClickStack updates bring RED metrics to trace search, generally available ad hoc filters, reusable dashboards, expanded MCP tools, and faster alerting."
---

# What’s new in ClickStack - November

Welcome to the November edition of What's New in ClickStack. We've shipped five minor releases, covering v2.43 through v2.47, with much of the work focused on trace search and dashboards.

Trace searches now show RED metrics by default, with throughput, errors, and duration above the results and a duration heatmap a click away. Search filters load faster on large tables, and Event Patterns lets you include or exclude a pattern across the full time range. Session replay and the trace waterfall now support OpenTelemetry browser SDKs, while the service map can be split by additional dimensions such as pod name.

Ad hoc dashboard filters are now generally available and enabled for every deployment. Data source and connection variables let you reuse a dashboard across sources, filter values can come from a SQL query, and dashboard links preserve your filters and time range as you move between views.

The MCP server gained a one-command install for AI agents, parallel SQL queries, and experimental PromQL tools. Alerting now supports one-minute tile alerts and silencing through the API. We've also included the usual round-up of smaller improvements, with an easter egg at the end.

If a month is too long to wait, our weekly [Demo Day videos](https://clickhouse.com/docs/clickstack/demo-days) are a good way to keep up with the latest. The dev team shows what they're working on, so you can see what's taking shape before it reaches this newsletter. We also share the videos in the `#o11y-clickstack` channel on [Slack](https://clickhouse.com/slack), where you can also go with your questions, and we’d be happy to help.

## New contributors {#new_contributors}

A big thank you to this month's contributors and everyone who shared feedback, reported a bug, or suggested an improvement. You've helped shape much of what we've covered in this edition.

[Flipmonster](https://github.com/Flipmonster), [andrewdunndev](https://github.com/andrewdunndev), [alexey-milovidov](https://github.com/alexey-milovidov), [hercynium](https://github.com/hercynium), [jiangyuer018](https://github.com/jiangyuer018), [bcanvural](https://github.com/bcanvural), [bferreirq](https://github.com/bferreirq), [javierortiz-ch](https://github.com/javierortiz-ch), [igor-kupczynski](https://github.com/igor-kupczynski), [ntmspavan](https://github.com/ntmspavan), [willie-engelbrecht](https://github.com/willie-engelbrecht), [ralaruri](https://github.com/ralaruri), [DrMagPie](https://github.com/DrMagPie), [k4its1t](https://github.com/k4its1t), [braghettos](https://github.com/braghettos).

You don't need to write code to contribute. Documentation fixes, feature requests, and ideas are all welcome in [the repository](https://github.com/hyperdxio/hyperdx/tree/v2). Even a small correction can make ClickStack easier to use for the next person.

## ClickHouse Observability, a new look, and a new home {#clickhouse_observability_a_new_look_and_a_new_home}

In November, we [announced ClickHouse Observability](https://clickhouse.com/blog/announcing-clickhouse-observability), bringing a new name and two ways to run observability on ClickHouse Cloud.

The self-managed mode is the offering previously called Managed ClickStack. You retain control over your schemas, compute resources, sizing, and tuning, while ClickHouse Cloud operates the underlying infrastructure.

The new fully managed mode, now in public beta, takes care of ingestion, schemas, infrastructure, compute sizing, and scaling. Send your OpenTelemetry data to a managed OTLP endpoint and start investigating in the ClickStack UI. We handle the database and ingestion behind it.

We remain committed to ClickStack as an open-source project, with it providing the foundation for both modes. We're continuing to invest heavily in the project, supporting teams running it themselves as well as those using ClickHouse Observability.

Alongside the announcement, we've renamed the HyperDX UI to the ClickStack UI. If you're running the open-source app, you'll see ClickStack branding throughout, with the hexagon and bolt mark in the sidebar, browser tab, and favicon. We've removed the older palette and font picker, while light, dark, and system color modes remain available in your preferences.

The project has a new home too. The repository is now at [ClickHouse/ClickStack](https://github.com/ClickHouse/ClickStack), with links to the old location redirecting there. We also publish the app image as `clickhouse/clickstack` alongside `hyperdx/hyperdx`, so you can pull it under either name.

**All of the new features below are available in Open Source.**

## RED metrics on trace search {#red_metrics_on_trace_search}

Until now, the [search page](https://clickhouse.com/docs/clickstack/features/search) showed an event-count histogram above the results for both logs and traces. That's useful for understanding volume, but when investigating traces, you usually want to know how many requests are failing and how long they take.

Trace searches now show RED metrics (rate, errors, and duration) by default. Three charts sit side by side above the results. **Throughput** shows span counts by status, **Errors** shows the error rate, and **Duration** plots the average, P95, and P99 span durations.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/red_metrics_trace_search_341bad4dfa.mp4" type="video/mp4" />
</video>

All three charts follow your search filters and time range. Filter to a service or endpoint, and the charts update to show RED metrics for those spans. Hover over any chart and a cursor marks the same moment on the other two, making it easier to see whether a latency spike coincides with more traffic or errors.

You can also narrow the search directly from the charts. Drag across a spike to zoom to that time window. Click a status series in **Throughput** to filter the results to it, or switch **Errors** from **Rate** to **Vol** to break errors down by status and filter the same way.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/red_metrics_zoom_and_filter_3548f2c276.mp4" type="video/mp4" />
</video>

For a closer look at the duration distribution, use the **RED** / **Heatmap** switch to replace the three charts with a [heatmap](https://clickhouse.com/blog/whats-new-in-clickstack-october-2026#flexible_heatmaps_with_promql_support) of span duration over time. It uses the same heatmap tile available on dashboards, with a logarithmic scale that keeps both fast and slow requests visible. A separate band of slow requests, or a change after a deploy, can be easier to spot here than on a percentile line. From there, the [**Event Deltas**](https://clickhouse.com/docs/clickstack/features/event-deltas) tab can help you understand what sets those spans apart.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/trace_search_duration_heatmap_alt_24h_c9e55d39b3.mp4" type="video/mp4" />
</video>

Your choice of view is saved in the URL, so anyone opening a shared link sees the same view. 

RED metrics are available for any trace source with a duration column, with the default grouping using `StatusCode`. If you [group the histogram by another field](https://clickhouse.com/blog/whats-new-in-clickstack-october-2026#search_page_improvements) such as `ServiceName`, the grouped histogram is returned.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/grouping_other_field_4d09184203.mp4" type="video/mp4" />
</video>

Log sources continue to use the event-count histogram.

## Ad hoc dashboard filters are generally available {#ad_hoc_dashboard_filters_are_generally_available}

When we introduced [ad hoc dashboard filters](https://clickhouse.com/blog/whats-new-in-clickstack-october-2026#ad_hoc_dashboard_filters) in October, they were experimental and required a feature flag. They let you choose a key, an operator, and a value as you investigate, without defining each field in advance. Ad hoc filters are now generally available and enabled for every deployment. The [documentation](https://clickhouse.com/docs/clickstack/features/dashboards/overview#adhoc-filters) covers how to configure and use them.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/adhoc_filters_generally_available_c2f7c48f34.mp4" type="video/mp4" />
</video>

We've also improved how suggestions work. For log, trace, and session sources, you can now add a **Keys and values filter**: an optional SQL or Lucene condition that limits the rows used to suggest keys and values. Set it to `ServiceName = 'checkout'`, for example, and the filter only suggests keys and values found for that service.

The condition can reference other dashboard [variables](https://clickhouse.com/docs/clickstack/features/dashboards/overview#dashboard-variables), so suggestions follow your current selections. With `ServiceName IN ($service)`, choosing a service in one dropdown narrows the suggestions in the ad hoc filter. If the variable belongs to a [required filter](https://clickhouse.com/blog/whats-new-in-clickstack-october-2026#singleselect_and_required_dashboard_filters) with no value selected, the ad hoc filter waits and shows which filter needs a selection.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/adhoc_filter_scoped_suggestions_ac5ee488dd.mp4" type="video/mp4" />
</video>

You can now also match multiple values for the same key using IN. Adding checkout and then payment produces a single `IN ('checkout', 'payment')` condition, showing results for either service. Previously, two separate = conditions would require each result to match both values. Filters with more than three conditions now collapse the remaining conditions behind a +N more toggle.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/adhoc_filter_in_operator_a38e2e3283.mp4" type="video/mp4" />
</video>

Ad hoc filters are also supported in dashboards managed through the [external API](https://clickhouse.com/docs/clickstack/api-reference) and [MCP server](https://clickhouse.com/docs/clickstack/mcp). The `/api/v2/dashboards` endpoint accepts and returns them, and the MCP dashboard tools can create, read, and update them. An assistant can now build a dashboard with its ad hoc filters already configured.

If you used ad hoc filters while they were experimental, check your dashboards before upgrading. An ad hoc filter now always applies to every tile that uses its sources, and it can no longer be referenced as $name in a tile query. You can also remove `NEXT_PUBLIC_ENABLE_ADHOC_FILTERS` from your configuration, as it no longer has any effect.

## SQL query dashboard filters {#sql_query_dashboard_filters}

Until now, dashboard filters could use a fixed list of values or the distinct values of an expression on a source. That covers most cases, but sometimes you need a join, a lookup table, or a specific sort order. The new **SQL query values** filter type lets you populate a dropdown from a ClickHouse SQL query.

To add one, select a **Connection** and write the **SQL query**. The dropdown uses the first column of the results and preserves the order returned by the query. The editor suggests table and column names as you type, and **Preview values** shows the results for the dashboard's current time range.

![](https://clickhouse.com/uploads/sql_query_values_filter_editor_e31adacf1f.png)

Queries support [time macros](https://clickhouse.com/docs/clickstack/features/dashboards/sql-visualizations#time-filter-macros) and [dashboard variables](https://clickhouse.com/docs/clickstack/features/dashboards/overview#dashboard-variables), so the available values can follow your time range and other filter selections. For example, this query lists services that logged events during the selected time range, limited to the environments chosen in an `environment` filter:

<pre><code type='click-ui' language='sql'>
SELECT DISTINCT ServiceName
FROM otel_logs
WHERE $__timeFilter(TimestampTime)
  AND $__filter(ResourceAttributes['deployment.environment'], $environment)
ORDER BY ServiceName;
</code></pre>

Selecting a **Source** also lets you use `$__sourceTable` instead of a table name and `$__filters` to apply the dashboard's current filters for that source, thus updating the values offered to the user, just as you would in a [raw SQL tile](https://clickhouse.com/docs/clickstack/features/dashboards/sql-visualizations#dashboard-filter-macro). The **Connection** and **Source** fields support the variables described above, so the filter can follow the same source and connection selections as the rest of the dashboard.

A SQL query values filter always defines a variable. It doesn't filter tiles automatically: reference it as $name in a tile query, or use the `$__filter` macro, to apply the selection where you need it. SQL query value filters are also supported through the external API and MCP server.

We've renamed the existing **Queried values** type to **SQL expression values** to distinguish the two. The documentation's new [Filter types](https://clickhouse.com/docs/clickstack/features/dashboards/overview#filter-types) table explains where each type gets its values and whether it filters tiles, defines a variable, or supports both.

## Data source and connection variables for dashboards {#data_source_and_connection_variables_for_dashboards}

Until now, each dashboard tile queried a fixed source. Teams running the same services across several environments or ClickHouse clusters needed a separate copy of the dashboard for each one. Two new variable types, **Data source** and **Connection**, let you reuse one dashboard across them.

Add either type under **Edit filters and variables**. A connection variable lets viewers choose one of the team's ClickHouse connections, while a data source variable lets them choose a source. For data source variables, you can restrict the available **Source kinds**, for example to logs only. You can also limit sources to a **Connection**, including a connection variable, so the source list follows the selected connection.

![](https://clickhouse.com/uploads/data_source_variable_editor_a2159666a6.png)

Tiles and filters can then use these variables in place of fixed sources or connections. Pickers that [support variables](https://clickhouse.com/docs/clickstack/features/dashboards/overview#source-connection-variables) list them under a **Variables** group. For example, a chart builder tile can use `$logSource` as its source, while a raw SQL tile can use `$connection` as its connection. A service filter that reads values from $logSource will list the services found in the selected source.

Changing a selection in the filter bar updates every tile and filter that references the variable. Both types are single-select and required. Dependent tiles and filters wait until you've selected a value before running their queries.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/dashboard_source_and_connection_switch_80362a1aad.mp4" type="video/mp4" />
</video>

Selections are saved in the dashboard URL. A [dashboard link](https://clickhouse.com/docs/clickstack/url-parameters#dashboard-filter-values) can reference a source or connection by name as well as by ID, keeping shared links useful across environments where sources have the same names but different IDs. Both variable types are also supported through the external API and MCP server.

## Dashboard links that preserve filters and time range {#dashboard_links_that_preserve_filters_and_time_range}

Moving from an overview dashboard to a detail view often meant selecting the same filters again. [Row-click actions](https://clickhouse.com/docs/clickstack/features/dashboards/row-click-drilldowns) could pass values from a table row, but they didn't carry the dashboard's current filter selections with them.

Row-click actions that open a dashboard now have an **Include this dashboard's current filters** option. Enable it to pass your current selections alongside the values from the clicked row. If both supply a value for the same filter, the clicked row's value is used.

You can also identify a destination filter by its variable name instead of its expression. This lets row-click actions set filters that have no expression, such as a static list of values.

![](https://clickhouse.com/uploads/row_click_include_current_filters_da421a3e9a.png)

Links in Markdown tiles can also pass the same context using two new variables. `$__url_time_range` expands to the current time range as `from=…&to=…`, while `$__all_variables` expands to the current filter selections. For example, this link opens another dashboard with the same time range and filters:

<pre><code type='click-ui' language='markdown'>
[Service detail](/dashboards/&lt;dashboard-id&gt;?$__url_time_range&amp;$__all_variables)
</code></pre>

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/dashboard_link_preserves_filters_alt_row_click_f4a2e61f99.mp4" type="video/mp4" />
</video>

Row-click templates expose these values as `{{__url_time_range}}` and `{{__all_variables}}`, so links to external tools can carry this context too. The start and end timestamps and time zone are also available separately as `__from`, `__to`, and `__timezone`. A formatDate helper converts timestamps to ISO 8601, seconds, or milliseconds.

For links built from individual variables, Markdown tiles now support `${name:url}` to URL-encode a [variable's](https://clickhouse.com/docs/clickstack/features/dashboards/overview#variables-in-markdown-tiles) value. These options are also supported through the external API and MCP server.

## Include or exclude a pattern in Event Patterns {#include_or_exclude_a_pattern_in_event_patterns}

[Event Patterns](https://clickhouse.com/docs/clickstack/features/event-patterns) groups similar logs or traces into patterns, so you can review groups of recurring events instead of individual records. Previously, you could open a pattern's sample events but couldn't use it to filter your search. Following user feedback, we've added actions to include or exclude a pattern.

Hover over a pattern row to see both actions. **Exclude this pattern** reruns Event Patterns without the selected pattern, helping you remove noise from the list. **Filter for this pattern** opens the results table with only matching events.

[Watch on YouTube](https://youtube.com/watch?v=iAkz3igxYgY)

Pattern filters appear as **Pattern** pills alongside your other filters and are preserved in shared URLs and saved searches. You can exclude multiple patterns, but include only one at a time. Choosing **Filter for this pattern** on another row replaces the previous selection.

## Faster search filters on large tables {#faster_search_filters_on_large_tables}

On large tables, the search filter panel could take a long time to load and still leave some keys without values. In one reported case, a table with 537 million log rows took about 30 seconds to return values for just 22 of 100 keys. The panel now loads faster and returns values for all 100.

The panel uses [text indexes](https://clickhouse.com/docs/engines/table-engines/mergetree-family/textindexes) to find keys and values. These lookups now read 20 data parts by default, rather than every part in the time range. If an expected value is missing, **Load more** on that key reads every part.

Two new settings on log and trace sources let you adjust this behavior. **Map key index parts** controls how many parts are read, while **Map key index part size** determines which parts to use: median-sized, smallest, or largest. Increase the number of parts if keys or values are missing, or reduce it if filters load slowly.

![](https://clickhouse.com/uploads/map_key_index_source_settings_a6395fe360.png)

We've also updated the text indexes on the default tables. The collector now configures a larger dictionary block size, reducing the work needed for each lookup and allowing keys to be queried separately. A key with a different value on every row, such as a request ID, no longer holds up the others. Values are also listed by frequency, with the most common first, instead of alphabetically.

The larger block size applies on ClickHouse 26.6 and later, including existing installations. New parts use it, and existing parts keep their current layout until they merge. If you manage these tables yourself, set `HYPERDX_OTEL_EXPORTER_SET_TEXT_INDEX_BLOCK_SIZE=false` to turn the change off.

**Exact** mode, which lists only values that match your current search, is faster too. Teams can now use **Default filter values** to choose whether filters open in **All** or **Exact** mode. **Filter Keys Fetch Limit** also accepts up to 10,000 keys per column.

We plan to follow up with a more detailed blog post on this specific improvement, so stay tuned!

## Split the service map by additional dimensions {#split_the_service_map_by_additional_dimensions}

By default, the [service map](https://clickhouse.com/docs/clickstack/service-maps) shows one node per service, with requests, errors, and latency aggregated across its pods, nodes, and versions. That can make a single slow or failing pod difficult to spot.

The new **Group by** input lets you split services by up to three additional expressions, typically resource attributes such as pod, node, or version. Add `ResourceAttributes['k8s.pod.name']`, for example, to give each pod its own node, with the pod name beneath the service name. You can then compare pods and identify which ones are contributing errors or higher latency.

![](https://clickhouse.com/uploads/service_map_group_by_pod_5ae84cf582.png)

The request and error links on each node open trace search filtered to that service and its grouping values. Your grouping is saved in the URL, so you can share the same view with a colleague.

## MCP server improvements {#mcp_server_improvements}

We've made the [MCP server](https://clickhouse.com/docs/clickstack/mcp) easier to set up and expanded its SQL, PromQL, and dashboard tools.

### Connect an agent with one command

Connecting an agent previously meant pasting your key into a copied command or an agent chat. The new `npx @hyperdx/cli mcp install` command prompts for a personal access key or organization API key without displaying it, validates the key, and adds the ClickStack MCP server to your chosen agents. It supports Claude Code, Codex, Cursor, and VS Code.

**Team Settings** now shows the install command first. The per-agent snippets remain available if you prefer to configure an agent manually.

Use `--name` to give the server a custom name when working with several ClickStack instances. If your key belongs to more than one team, the installer asks which teams to configure a server for.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/mcp_install_command_alt_full_run_a2768b3461.mp4" type="video/mp4" />
</video>

### Parallel SQL queries and table descriptions

`clickstack_sql` now accepts a `queries` array, allowing agents to run up to ten independent queries in one call. Each query returns its own status, so a failure in one doesn't affect the others.

The new `clickstack_describe_table` tool lists tables in a database and describes individual tables, including those that aren't registered as ClickStack sources. An assistant can use it to explore data you haven't configured in ClickStack yet.

`clickstack_table` also accepts optional `limit` and `having` arguments to filter grouped results and limit the number of rows returned.

### PromQL tools for agents

Agents can now query PromQL sources with `clickstack_promql` and discover their label and metric names through `clickstack_describe_source`.

`clickstack_query_tile` and `clickstack_query_tiles` also support PromQL tiles. The dashboard tools can read and write these tiles and label filters, so agents can build and query PromQL dashboards.

[PromQL support](https://clickhouse.com/blog/whats-new-in-clickstack-october-2026#promql_for_every_chart_type) remains experimental. These tools are available only while it is enabled.

While we see SQL as a natural starting point for agents querying data, given its widespread use, representation in model training, and how well models handle it, PromQL offers its own strengths as an open language designed for Prometheus metrics. Exposing it through MCP lets agents work with those metrics using the queries and dashboards teams already maintain, broadening how they investigate metrics alongside the logs and traces they query with SQL.

### Pre-filled dashboard filters

The dashboard tools can now set saved filter values, letting an assistant create a dashboard that opens with the intended selections already applied. They also support the ad hoc filters, SQL query values filters, and data source and connection variables described earlier in this post.

## Alerting improvements {#alerting_improvements}

We've added one-minute checks for dashboard tile [alerts](https://clickhouse.com/docs/clickstack/features/alerts), expanded the API controls, and reduced the amount of history each alert check reads.

### One-minute alerts on dashboard tiles

Alerts on [dashboard tiles](https://clickhouse.com/docs/clickstack/features/alerts#dashboard-alerts) can now run every minute, down from the previous minimum of five minutes. This matches the shortest interval available for search alerts.

![](https://clickhouse.com/uploads/tile_alert_one_minute_interval_b376e022e9.png)

### Silence and filter alerts through the API

You can now silence an alert for a planned maintenance window from a script. Send a `POST` to `/api/v2/alerts/{id}/silenced` with a `mutedUntil` timestamp to silence it until that time. A `DELETE` to the same path removes the silence.

The endpoint for listing alerts also accepts `tag`, `search`, `source`, and `state` filters, so scripts can fetch just the alerts they need.

### Lighter alert checks

Each alert check now reads less alert history. This should reduce the work per check, particularly on deployments with many alerts or a long history.

## Little but useful things {#little_but_useful_things}

We've also made a few smaller improvements, from saving temporary dashboards to keeping pinned filters collapsed.

### Time zone in the time picker

In the [last edition](https://clickhouse.com/blog/whats-new-in-clickstack-october-2026#little_but_useful_things), we added a time zone picker to **User Preferences**. You can now choose a time zone directly from the time picker on search and dashboard pages, overriding your preference for that view. The selection is saved in the URL, so anyone opening a shared link sees the same time zone.

![](https://clickhouse.com/uploads/time_picker_time_zone_302fe4c0fa.png)

### Save a temporary dashboard

ClickStack lets you create either a saved dashboard or a temporary one. Previously, if you decided to keep a temporary dashboard, you had to rebuild it as a saved dashboard. The banner now includes a **Save dashboard** button that saves it with all its tiles.

![](https://clickhouse.com/uploads/save_temporary_dashboard_4f7fe3f8ab.png)

### Settings from the `Cmd+K` menu

Press `Cmd+K`, or `Ctrl+K` on Windows and Linux, and search for a setting to jump straight to it. The menu now includes team settings sections such as sources, connections, API keys, and webhooks, opening the relevant tab and section. You can also open your preferences or switch between light, dark, and system color modes.

### Team-owned API keys

Personal access keys stop working when their owner leaves the team, breaking any automation that depends on them. You can now create organization API keys under **Team Settings** > **API & Agents**. These belong to the team, each with a description and expiry, and work wherever personal keys do, including the external API and MCP server.

This is currently supported in OSS only.

### One name when alerting on a search

Creating an alert from the search page previously required two names: one for the saved search and another for the alert. You now enter one name, and the alert inherits the saved search's name and tags.

### More room for the trace waterfall

The trace waterfall now starts higher in the side panel. We've removed the repeated span and service names above it and moved the zoom hint into a corner of the timeline.

### Collapsed pinned filters stay collapsed

Collapse a pinned filter in the search sidebar, and it stays collapsed the next time you open that source.

### Row key expression on sources

Log and trace sources now have an optional **Row key expression** setting. Use it to specify which columns the side panel uses to look up a row. Leave it empty to continue using the keys detected from the table.

### A PromQL backend setting

ClickHouse-backed PromQL sources now have a **PromQL backend** setting. ClickHouse can evaluate PromQL in two ways: through its [Prometheus HTTP API](https://clickhouse.com/docs/interfaces/prometheus), or in SQL through the [`prometheusQuery`](https://clickhouse.com/docs/sql-reference/table-functions/prometheusQuery) table functions. Previously, ClickStack checked which one the server supported before every query.

The default, **Auto**, still checks the server and uses the HTTP API when it's available, but now keeps the answer for a few minutes. Choose **Prometheus HTTP API** or **Table functions** to skip the check and always use that backend. The HTTP API requires ClickHouse 26.6 or later with the `prometheus_api_v1` handler configured, and a source set to it returns a clear error if the server doesn't provide it.

On ClickHouse 26.9 and later, label autocomplete also uses the Prometheus HTTP API. [PromQL support](https://clickhouse.com/blog/whats-new-in-clickstack-october-2026#promql_for_every_chart_type) remains experimental.

### A preset ingestion API key

Recreating a team changes its generated ingestion API key, which previously meant reconfiguring external collectors. Set `ENABLE_INGESTION_API_KEY=true` on the API to also accept a fixed key configured in `INGESTION_API_KEY`.

### Better compression for new tables

Tables created by the collector now use `ZSTD(3)` instead of `ZSTD(1)`. This improves compression at a small CPU cost during inserts, with no change to read performance. Existing tables keep their current codecs.

### Helm charts on Artifact Hub

The `clickstack` and `clickstack-operators` Helm charts are now listed on [Artifact Hub](https://artifacthub.io/packages/search?org=clickhouse) under a verified `clickhouse` organization, with every release scanned for vulnerabilities. They're also published to GHCR as OCI artifacts, so you can run `helm install my-clickstack oci://ghcr.io/clickhouse/charts/clickstack` without first adding a Helm repository.

![](https://clickhouse.com/uploads/crt_mode_alt_preferences_b7c9788b62.png)

## A little easter egg {#a_little_easter_egg}

If you've made it this far, you've earned some scanlines. A few of us on the team ([Jordan](https://github.com/jordan-simonovski) and [Mike](https://github.com/MikeShi42)) have a soft spot for CRT monitors, so we couldn't resist bringing a little of that glow to ClickStack.

Open **User preferences** and enter the Konami code, `Up, Up, Down, Down, Left, Right, Left, Right, B, A`, to reveal the **CRT mode** switch. Turn it on and enjoy scanlines, curved corners, and glowing text while you investigate. Everything works as usual, and you can switch it off whenever you've had your fill of nostalgia.

![](https://clickhouse.com/uploads/crt_mode_2ebea8483d.png)

![](https://clickhouse.com/uploads/image13_fcbf0d690b.png)

We reckon investigations feel 5% faster this way. No benchmarks, just a strong belief in scanlines.

## Conclusion {#conclusion}

That's it for November. Give the new features a try and let us know how you get on.

Your feedback helps us decide what to build next. Tell us what's working, what isn't, and what you'd like to see in the `#o11y-clickstack` channel on [Slack](https://clickhouse.com/slack) or on [GitHub](https://github.com/ClickHouse/ClickStack). See you next month.

---

## Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-cta-3307-get-started-today-sign-up&utm_blogctaid=3307)

---