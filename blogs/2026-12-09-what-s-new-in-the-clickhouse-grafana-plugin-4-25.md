---
title: "What’s new in the ClickHouse Grafana plugin 4.25"
date: "2026-12-09T17:35:26.322Z"
author: "Alex Fedotyev"
category: "Engineering"
excerpt: "ClickHouse Grafana plugin v4.25 adds an OpenTelemetry metrics browser, JSON and Map log-field exploration, and smarter SQL completion and formatting."
---

# What’s new in the ClickHouse Grafana plugin 4.25

Welcome to our December update for the ClickHouse plugin for Grafana. We know the plugin is popular with our users, especially those using ClickHouse for observability, and we aim to share an update with each minor release that covers what's shipped, what we're working on next, and how user feedback is shaping the plugin.

## Continuing the work on everyday investigations {#continuing_the_work_on_everyday_investigations}

In [our previous update](https://clickhouse.com/blog/clickhouse-grafana-plugin-4-20), I wrote about making common investigations easier in the ClickHouse Grafana plugin, with SQL available whenever you need it. In this release, we continue that work with improvements to exploring metrics, investigating structured logs, and editing SQL.

For OpenTelemetry metrics, we focused on making it easier to find a metric and turn it into a useful chart. Previously, this required knowing which table stored the metric, understanding its type, and choosing an appropriate calculation, such as a rate for a counter. The new metrics browser in 4.25 helps you discover available metrics and select suitable functions, so you can start charting without first assembling the SQL yourself.

For logs, we focused on making the context inside JSON and Map payloads easier to investigate. Useful details such as a service name or HTTP status code can be difficult to discover when they sit inside a larger payload. You can now expose these as fields in Explore, inspect their values, and use them to filter your results.

When an investigation calls for SQL, we now help you build and refine the query. Completion provides more useful suggestions as you work with JSON paths and multi-stage queries, while improved formatting preserves Grafana macros and ClickHouse syntax.

## Contributors {#contributors}

Thank you to everyone using the plugin, sharing feedback, reporting issues, and contributing code. Your input helps us identify where investigations get awkward and decide what to improve next. We remain grateful for our ongoing collaboration with Grafana Labs.

[aangelisc](https://github.com/aangelisc), [adamyeats](https://github.com/adamyeats), [ajaykr0905](https://github.com/ajaykr0905), [akkikumar72](https://github.com/akkikumar72), [alex-fedotyev](https://github.com/alex-fedotyev), [alyssajoyner](https://github.com/alyssajoyner), [AndreZiviani](https://github.com/AndreZiviani), [beejeebus](https://github.com/beejeebus), [benjamin-awd](https://github.com/benjamin-awd), [bossinc](https://github.com/bossinc), [codyconfer](https://github.com/codyconfer), [dgiagio](https://github.com/dgiagio), [fabrizio-grafana](https://github.com/fabrizio-grafana), [gedaliakliger](https://github.com/gedaliakliger), [helmipradita](https://github.com/helmipradita), [itsmylife](https://github.com/itsmylife), [jcolladokuri](https://github.com/jcolladokuri), [karl-power](https://github.com/karl-power), [katebrenner](https://github.com/katebrenner), [ktw4071](https://github.com/ktw4071), [lchabert](https://github.com/lchabert), [loglapa](https://github.com/loglapa), [lwandz13](https://github.com/lwandz13), [matdevdug](https://github.com/matdevdug), [matthewhudsonedb](https://github.com/matthewhudsonedb), [mattvella07](https://github.com/mattvella07), [navneet83](https://github.com/navneet83), [OneCyrus](https://github.com/OneCyrus), [Raffa182](https://github.com/Raffa182), [ringerc](https://github.com/ringerc), [ryanmorris708](https://github.com/ryanmorris708), [samjewell](https://github.com/samjewell), [sasklacz](https://github.com/sasklacz), [SpencerTorres](https://github.com/SpencerTorres), [Vanshul97](https://github.com/Vanshul97)

## From a metric name to a useful chart {#from_a_metric_name_to_a_useful_chart}

If you're sending OpenTelemetry metrics to ClickHouse, the data is already available for analysis. Turning it into a chart in Grafana, however, has historically required understanding how the exporter stores it. By default, different metric types are stored in separate tables, with any query needing to reflect what the selected metric represented. A latency histogram such as `rpc.server.duration`, for example, also counts the requests it measures. Charting that count as requests per second takes a query like this:

<div style="max-height: 400px; overflow-y: auto;" tabindex="0" aria-label="SQL example: request rate by service">

<pre><code type='click-ui' language='sql'>
WITH
    toIntervalSecond(greatest($__interval_s, 120)) AS bucket_interval,

    bucket_samples AS
    (
        SELECT
            toStartOfInterval(toDateTime(TimeUnix), bucket_interval) AS time,
            ServiceName,
            cityHash64(
                ResourceAttributes, ScopeName, ScopeAttributes, Attributes
            ) AS series_id,
            any(AggregationTemporality = 1) AS is_delta,
            argMin(toFloat64(Count), TimeUnix) AS first_count,
            argMax(toFloat64(Count), TimeUnix) AS last_count,
            min(TimeUnix) AS first_sample_time,
            max(TimeUnix) AS last_sample_time,
            if(
                is_delta,
                sum(toFloat64(Count)),
                if(
                    last_count &gt;= first_count,
                    last_count - first_count,
                    deltaSumTimestamp(
                        toFloat64(Count),
                        toUnixTimestamp64Nano(toDateTime64(TimeUnix, 9))
                    )
                )
            ) AS bucket_count_delta,
            if(
                is_delta,
                sum(
                    if(
                        StartTimeUnix &gt; toDateTime(0)
                            AND StartTimeUnix &lt; TimeUnix,
                        dateDiff('millisecond', StartTimeUnix, TimeUnix),
                        0
                    ) / 1000
                ),
                dateDiff(
                    'millisecond', first_sample_time, last_sample_time
                ) / 1000
            ) AS bucket_seconds
        FROM otel.otel_metrics_histogram
        WHERE MetricName = 'rpc.server.duration'
            AND ServiceName = 'checkout'
            AND TimeUnix &gt;= subtractSeconds(
                $__fromTime, greatest($__interval_s, 600)
            )
            AND TimeUnix &lt;= $__toTime
        GROUP BY
            time,
            ServiceName,
            series_id,
            if(AggregationTemporality = 1, toDateTime(0), StartTimeUnix)
    ),

    samples_with_previous AS
    (
        SELECT
            *,
            lagInFrame(toNullable(last_count))
                OVER series_window AS previous_count,
            lagInFrame(toNullable(last_sample_time))
                OVER series_window AS previous_sample_time
        FROM bucket_samples
        WINDOW series_window AS (
            PARTITION BY series_id
            ORDER BY first_sample_time
            ROWS BETWEEN 1 PRECEDING AND CURRENT ROW
        )
    ),

    series_totals AS
    (
        SELECT
            time,
            ServiceName,
            sum(
                bucket_count_delta + if(
                    NOT is_delta AND previous_count IS NOT NULL,
                    if(
                        first_count &gt;= previous_count,
                        first_count - previous_count,
                        first_count
                    ),
                    0
                )
            ) AS count_delta,
            sum(
                bucket_seconds + if(
                    NOT is_delta AND previous_count IS NOT NULL,
                    dateDiff(
                        'millisecond', previous_sample_time, first_sample_time
                    ) / 1000,
                    0
                )
            ) AS elapsed_seconds
        FROM samples_with_previous
        WHERE time &gt;= toStartOfInterval(
            toDateTime($__fromTime), bucket_interval
        )
        GROUP BY time, ServiceName, series_id
    )

SELECT
    time,
    ServiceName,
    sum(count_delta / nullIf(elapsed_seconds, 0)) AS `rpc.server.duration`
FROM series_totals
GROUP BY time, ServiceName
ORDER BY time;
</code></pre>

</div>

These table layouts are designed for efficient storage and analysis of each metric type. Even after choosing the right table, though, writing the SQL for a chart would be difficult. Calculating a rate may require handling counter resets and processing each series before combining the results. Tools such as ClickStack's metrics explorer and query builder handle these details for you, translating your selections into the appropriate SQL. In Grafana, we wanted to make that same process easier.

Thanks to a community contribution from [Daniel Gut](https://github.com/OneCyrus), this process is now much easier with a new [metrics browser](https://github.com/grafana/clickhouse-datasource/pull/2282) that helps you find a metric and choose how to visualize it. To get started, simply configure a **Single source**, select **Metrics**, and choose the database containing your OpenTelemetry metrics. The plugin then queries the appropriate exporter table for the metric you select, without requiring schema changes to the supported exporter tables.

![](https://clickhouse.com/uploads/01_metrics_source_config_28676e2b26.png)

In Explore, you can then browse the available metrics and see their type, unit, and description. This gives you the context to choose a metric before building a query. Once you've selected one, the editor offers functions appropriate to its type.

![](https://clickhouse.com/uploads/02_metrics_browser_4e2033961f.png)

For example, you can select a request counter, choose a rate calculation, and group the results by `ServiceName` to compare traffic across services. From there, filter to a particular service or instance, using value suggestions to find the labels you need. The plugin generates the SQL for these selections.  

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/03_metrics_rate_by_service_5592156e93.mp4" type="video/mp4" />
</video>



The calculations also account for details that are easy to miss when writing the query yourself, and typically involve complex SQL to get it right. Rates handle counter resets and cumulative or delta data, with processing applied to each series before results are aggregated across series.

You can use these metrics in dashboards too. Label-values variables let you make a panel reusable across services or instances. For conventional histograms, selecting the Heatmap function in a dashboard **Heatmap** panel lets you inspect how a distribution changes over time, such as whether request durations become more spread out during a busy period.

![](https://clickhouse.com/uploads/04b_heatmap_panel_editor_fe723add7a.png)

Note: The Heatmap function is only offered in dashboards. Explore has no heatmap view, so a heatmap query opened there shows quantiles instead.

We think this is a huge step forward for exploring OpenTelemetry metrics in Grafana with ClickHouse. We're sure many of you will join us in saying a big thank you to Daniel for making it possible.

## Exploring the fields inside your logs {#exploring_the_fields_inside_your_logs}

Application logs often contain useful details such as an HTTP status code, a request path, or a customer ID inside a JSON or Map column. These can help you narrow down an investigation, but finding them in Explore has been awkward. 

The plugin already exposed OpenTelemetry attributes as individual fields, while other JSON and Map columns appeared as a single value. You could query their contents in ClickHouse, but the individual fields weren't available to browse in the same way.

![](https://clickhouse.com/uploads/11b_otel_attributes_with_fields_list_7fe4bcd54e.png)

In 4.25, we [extend that support to your own JSON and Map columns](https://github.com/grafana/clickhouse-datasource/pull/2312). To get started, simply add the columns under **Attribute columns** in your data source's logs configuration. The plugin then exposes their keys and nested paths as individual fields in Explore.

![](https://clickhouse.com/uploads/05_attribute_columns_config_1764f93f0a.png)

For example, suppose your logs include a JSON column called `attributes` that stores HTTP details. After adding that column, paths such as `attributes.http.status_code` appear in the **Fields** list and when you expand a log row. You can inspect the values alongside the log message and use them to filter your results.

![](https://clickhouse.com/uploads/06_log_fields_before_after_4d698593b9.png)

If you find a request with a status code of `500`, you can select **Filter for value** to see other logs with that status. From there, you might narrow the results to a particular request path. You can follow the details you find in the logs without first writing a query for each field.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/07_log_filter_for_value_ced9fd63a4.mp4" type="video/mp4" />
</video>



For larger payloads, you can also use [**Excluded paths**](https://grafana.com/docs/plugins/grafana-clickhouse-datasource/latest/configure/#logs-configuration) to keep fields you don't need out of the list. Excluding a parent path also excludes the fields beneath it. These paths remain available to query in ClickHouse; the setting only controls which fields appear in Explore.

Shout-out to [Navneet Kumar](https://github.com/navneet83) for the original contribution that made this possible!

## A little more help when writing SQL {#a_little_more_help_when_writing_sql}

While we continue to invest in making the Grafana experience for ClickHouse simpler and easier, sometimes an investigation calls for more involved SQL. You might want to calculate an error rate, combine data from several tables, or build on a query you already use. In 4.25, we focused on making this easier, with better suggestions as you type and more reliable formatting in the SQL editor.

When working with JSON, knowing the column name is only the start. You also need to know which paths it contains and their types. Previously, typing `attributes` could leave you with suggestions for functions and macros, but nothing from the JSON itself. The editor now [suggests paths inside JSON columns](https://github.com/grafana/clickhouse-datasource/pull/2206), along with their types, so you can find fields such as `attributes.http.status_code` as you write the query. This works for any JSON column in the table you query, with no extra setup. It uses the **Suggest Map keys and JSON paths** setting, which is on by default.

![](https://clickhouse.com/uploads/08_json_path_suggestions_64db5cdf8d.png)

For longer queries, it's also often useful to break the work into named steps using common table expressions, or CTEs. You might filter your logs in one step, calculate counts by service in another, and use those results in the final query. Previously, column suggestions could disappear when working inside a CTE or querying its results.

The editor now [follows those steps and suggests the columns they expose](https://github.com/grafana/clickhouse-datasource/pull/2320), including the aliases each CTE defines. Suggestions also work while you're still writing a CTE, before you've added the final `SELECT`.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/09_cte_column_suggestions_15be068699.mp4" type="video/mp4" />
</video>



We've also [improved SQL formatting](https://github.com/grafana/clickhouse-datasource/pull/2317). Previously, formatting could insert a space into a Grafana macro and leave a working query unable to run. Queries containing backtick-quoted column names or variables such as `${service:singlequote}` could also remain unformatted.

Finally, the formatter now understands ClickHouse syntax and preserves Grafana macros and variables. You can use **Format query** to tidy up a longer query while keeping expressions such as `$__timeFilter(Timestamp)` intact.

## A few smaller improvements {#a_few_smaller_improvements}

We've also made a few smaller changes that are worth calling out, mostly focused on removing friction and making the experience just that bit smoother.

Changing a filter previously meant removing it and adding it again. In the compact query builder, you can now [click an existing filter to edit it](https://github.com/grafana/clickhouse-datasource/pull/2118), change its value or operator, and select **Update**. This makes it easier to try a different service or status code as you investigate.


<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/10_edit_filter_d09e883d11.mp4" type="video/mp4" />
</video>



In the classic query builder, entering a service or operation name meant knowing the exact value to type. The builder now [suggests values for string filters](https://github.com/grafana/clickhouse-datasource/pull/2202), taking your other filters into account. For example, after selecting a service in a trace query, the suggestions for `SpanName` show operations from that service.

For dashboards that switch between environments, following a trace ID could previously take you to the data source's default database, even if you were looking at a different one. You can now [use dashboard variables to choose the tables opened by **View trace** and **View logs**](https://github.com/grafana/clickhouse-datasource/pull/2197). The bundled OpenTelemetry dashboards use these variables to keep the links aligned with the selected database.

We've also [fixed an issue with scrolling through busy logs](https://github.com/grafana/clickhouse-datasource/pull/2297). When many entries arrived within the same second, scrolling could stop even though more logs were available. The generated log queries now use more precise time boundaries to keep loading older entries.

Finally, a successful connection test could previously hide a mistake in your logs or traces table name. For **single-source** logs and traces configurations, [**Save & test** now reports a missing database or table](https://github.com/grafana/clickhouse-datasource/pull/2356), helping you catch those mistakes during setup.

---

## Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-cta-3336-get-started-today-sign-up&utm_blogctaid=3336)

---