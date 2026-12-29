---
title: "New functions you might have missed in 2026"
date: "2026-12-29T07:38:12.881Z"
author: "Mark Needham"
category: "Engineering"
excerpt: "Explore ClickHouse functions introduced in 2026, with examples for AI, text search, Unicode normalization, inequality, regression, and selecting the top and bottom values in arrays."
---

# New functions you might have missed in 2026

Our monthly ClickHouse release posts cover improvements to JOIN performance, new ways to query data lakes, and additions to the SQL language.

But there are always new functions that we don’t get around to covering. Following [last year’s roundup](https://clickhouse.com/blog/new-functions-2025), this post takes a look at some of the functions introduced in 2026 that haven’t appeared in our monthly release posts.

## How many functions were introduced in 2026? {#how-many-functions-were-introduced-in-2026}

We can use the [`system.functions`](https://clickhouse.com/docs/reference/system-tables/functions) table to find functions with an introduction version from 2026:

<pre><code type='click-ui' language='sql'>
SELECT count() AS functions
FROM system.functions
WHERE introduced_in LIKE '26.%';
</code></pre>

```shell
┌─functions─┐
│       217 │
└───────────┘
```

Here's the breakdown by release:

<pre><code type='click-ui' language='sql'>
SELECT introduced_in, count() AS functions
FROM system.functions
WHERE introduced_in LIKE '26.%'
GROUP BY introduced_in
ORDER BY naturalSortKey(introduced_in);
</code></pre>

> We're using [`naturalSortKey`](https://clickhouse.com/docs/reference/functions/regular-functions/string-functions#naturalSortKey) to sort the releases this time rather than a custom UDF like we did in 2025. The `naturalSortKey` function was introduced in ClickHouse 26.3.

```shell
┌─introduced_in─┬─functions─┐
│ 26.1.0        │        12 │
│ 26.2.0        │         6 │
│ 26.3.0        │         6 │
│ 26.4.0        │        14 │
│ 26.5.0        │         5 │
│ 26.6.0        │         4 │
│ 26.7.0        │        27 │
│ 26.8.0        │        35 │
│ 26.9.0        │        26 │
│ 26.10.0       │        34 │
│ 26.11.0       │        17 │
│ 26.12.0       │        31 │
└───────────────┴───────────┘
```

The function explorer includes the full 2026 catalog, including functions featured in our monthly release posts. Open it to browse documentation and try examples, or use the “Not covered in release posts” filter to find something you might have missed.

<style>
@container (min-width: 700px) {
  .functions-2026-preview { height: 220px; }
}
</style>
<div style="container-type:inline-size">
<iframe
  class="functions-2026-preview"
  src="/uploads/cms_preview_afb142b17c.html"
  title="Open the 2026 function explorer"
  width="100%"
  height="280"
  loading="lazy"
  style="display:block; border:0; color-scheme:dark"
></iframe>
</div>


Let's walk through a few of these functions in more detail.

## AI functions {#ai-functions}

ClickHouse gained a family of AI functions that call an LLM or embedding provider directly from SQL. We haven't covered [`aiClassify`](https://clickhouse.com/docs/reference/functions/regular-functions/ai-functions#aiClassify) or [`aiTranslate`](https://clickhouse.com/docs/reference/functions/regular-functions/ai-functions#aiTranslate) in our monthly release posts, but Andriy Yakovlev and George Larionov wrote a dedicated post, [AI Functions in ClickHouse: Upgrade your SQL to the AI age](https://clickhouse.com/blog/ai-functions-in-clickhouse).

Both functions were introduced in ClickHouse 26.4. For a self-managed ClickHouse instance, we'll first configure a [named collection](https://clickhouse.com/docs/concepts/features/configuration/server-config/named-collections) with the provider endpoint, model, and API key.

<pre><code type='click-ui' language='sql'>
CREATE NAMED COLLECTION ai_text_credentials AS
    provider = 'openai',
    endpoint = 'https://api.openai.com/v1/chat/completions',
    model = 'gpt-5.6-terra',
    api_key = 'sk-...';
</code></pre>

> To follow along, replace `sk-...` with your own API key.

Set it as the default named collection for AI text functions:

<pre><code type='click-ui' language='sql'>
SET ai_function_text_default_credentials = 'ai_text_credentials';
</code></pre>

We'll use the `hackernews` table from the [Hacker News dataset guide](https://clickhouse.com/docs/get-started/sample-datasets/hacker-news#parquet), following its Parquet loading instructions.

`aiClassify` assigns text to one of the supplied categories. Here it classifies three highly scored story titles:

<pre><code type='click-ui' language='sql'>
SELECT
    title,
    aiClassify(
        title,
        ['space', 'security', 'databases', 'startups', 'programming', 'other']
    ) AS topic
FROM hackernews
WHERE type = 'story' AND score < 3000 AND title != ''
ORDER BY score DESC
LIMIT 3;
</code></pre>

The original post reports these results; model responses can vary:

```shell
┌─title────────────────────────────────────────────────┬─topic────┐
│ SpaceX’s Falcon Heavy successfully launches          │ space    │
│ Twitter Will Allow Employees to Work at Home Forever │ other    │
│ No Cookie for You                                    │ security │
└──────────────────────────────────────────────────────┴──────────┘
```

`aiTranslate` translates text into a target language. Here we translate the same titles into Spanish, using the optional `instructions` parameter to keep technical terms and product names in English:

<pre><code type='click-ui' language='sql'>
SELECT
    title,
    aiTranslate(
        title,
        'Spanish',
        map('instructions', 'Use polite form. Keep technical terms and product names in English.')
    ) AS title_es
FROM hackernews
WHERE type = 'story' AND score < 3000 AND title != ''
ORDER BY score DESC
LIMIT 3;
</code></pre>

The original post shows these translations:

```shell
┌─title────────────────────────────────────────────────┬─title_es───────────────────────────────────────────────────────────┐
│ SpaceX’s Falcon Heavy successfully launches          │ El Falcon Heavy de SpaceX se lanza con éxito                       │
│ Twitter Will Allow Employees to Work at Home Forever │ Twitter Permitirá a sus Empleados Trabajar desde Casa para Siempre │
│ No Cookie for You                                    │ Sin Cookie para Ti                                                 │
└──────────────────────────────────────────────────────┴────────────────────────────────────────────────────────────────────┘
```

For more examples, including generation, filtering, embeddings, and settings for limiting API calls and token usage, see [Andriy and George's full post](https://clickhouse.com/blog/ai-functions-in-clickhouse).

## fullMatch {#fullmatch}

Using the same `hackernews` table, we can find stories linking directly to GitHub repositories in the ClickHouse organization, excluding links to issues, source files, and other subpages.

The [`fullMatch`](https://clickhouse.com/docs/reference/functions/regular-functions/string-search-functions#fullMatch) function requires a regular expression to match the entire string. The existing [`match`](https://clickhouse.com/docs/reference/functions/regular-functions/string-search-functions#match) function can find a match anywhere within it, so a pattern matching a repository URL could also match the beginning of an issue URL.

Our pattern allows an HTTP or HTTPS URL, an optional `www.`, and one repository-name path component after `ClickHouse/`. It also allows a trailing slash:

<pre><code type='click-ui' language='sql'>
SELECT title, url, score
FROM hackernews
WHERE type = 'story'
    AND fullMatch(url, 'https?://(www[.])?github[.]com/ClickHouse/[A-Za-z0-9_.-]+/?')
ORDER BY score DESC, id
LIMIT 3
FORMAT Vertical;
</code></pre>

```shell
Row 1:
──────
title: ClickHouse: An open-source column-oriented database management system
url:   https://github.com/ClickHouse/ClickHouse
score: 198

Row 2:
──────
title: Show HN: Building musical synthesizers with SQL queries
url:   https://github.com/ClickHouse/NoiSQL
score: 176

Row 3:
──────
title: ClickHouse releases first major new version of Golang driver
url:   https://github.com/ClickHouse/clickhouse-go
score: 6
```

A URL ending in `/ClickHouse/ClickHouse/issues/123` wouldn't match because the extra path falls outside the pattern. Query strings and fragments are excluded too.

## highlight {#highlight}

To show which search terms appear in a title, we can use [`highlight`](https://clickhouse.com/docs/reference/functions/regular-functions/string-search-functions#highlight), introduced in ClickHouse 26.4. It wraps matching substrings in markers while preserving the original text's capitalization.

Let's find titles containing both “ClickHouse” and “SQL”. The default markers are `<em>` and `</em>`, but we'll use square brackets to make the output easy to read in a SQL terminal:

<pre><code type='click-ui' language='sql'>
SELECT
    title,
    highlight(title, ['clickhouse', 'sql'], '[', ']') AS highlighted_title,
    score
FROM hackernews
WHERE type = 'story'
    AND title ILIKE '%clickhouse%'
    AND title ILIKE '%sql%'
    AND score < 3000
ORDER BY score DESC, id
LIMIT 3
FORMAT Vertical;
</code></pre>

```shell
Row 1:
──────
title:             Comparing ClickHouse to PostgreSQL and TimescaleDB for time-series data
highlighted_title: Comparing [ClickHouse] to Postgre[SQL] and TimescaleDB for time-series data
score:             251

Row 2:
──────
title:             ClickHouse: A Fast DBMS with Full SQL Join Support
highlighted_title: [ClickHouse]: A Fast DBMS with Full [SQL] Join Support
score:             15

Row 3:
──────
title:             ProxySQL integrates ClickHouse with MySQL protocol
highlighted_title: Proxy[SQL] integrates [ClickHouse] with My[SQL] protocol
score:             10
```

Matching is ASCII case-insensitive, so the lowercase search terms still highlight `ClickHouse` and `SQL`. It matches substrings rather than whole words: notice that `sql` is also highlighted inside `PostgreSQL`, `ProxySQL`, and `MySQL`.

## Unicode normalization {#unicode-normalization}

When we want to compare two strings without worrying about capitalization, we usually start by lowercasing both of them. In ClickHouse, we can use [`lowerUTF8`](https://clickhouse.com/docs/reference/functions/regular-functions/string-functions#lowerUTF8), so `ClickHouse` and `CLICKHOUSE` both become `clickhouse`.

But lowercasing isn't always enough. `Straße` and `STRASSE` become `straße` and `strasse`, which still don't match. Full-width letters such as `ＣｌｉｃｋＨｏｕｓｅ` also remain different from their ordinary equivalents.

ClickHouse 26.3 introduced [`normalizeUTF8NFKCCasefold`](https://clickhouse.com/docs/reference/functions/regular-functions/string-functions#normalizeUTF8NFKCCasefold), which combines Unicode compatibility normalization with case folding. This converts full-width letters to their ordinary equivalents and folds `ß` to `ss`, as well as handling capitalization.

It preserves accents. If we also want an accent-insensitive search key, we can apply [`removeDiacriticsUTF8`](https://clickhouse.com/docs/reference/functions/regular-functions/string-functions#removeDiacriticsUTF8), introduced in the same release, as a separate step. Let's compare the intermediate values for some example search terms:

<pre><code type='click-ui' language='sql'>
SELECT
    search_term,
    normalizeUTF8NFKCCasefold(search_term) AS normalized,
    removeDiacriticsUTF8(normalized) AS search_key
FROM values(
    'search_term String',
    ('ClickHouse'),
    ('ＣｌｉｃｋＨｏｕｓｅ'),
    ('Straße'),
    ('STRASSE'),
    ('café'),
    ('cafe')
);
</code></pre>

```shell
┌─search_term──────────┬─normalized─┬─search_key─┐
│ ClickHouse           │ clickhouse │ clickhouse │
│ ＣｌｉｃｋＨｏｕｓｅ │ clickhouse │ clickhouse │
│ Straße               │ strasse    │ strasse    │
│ STRASSE              │ strasse    │ strasse    │
│ café                 │ café       │ cafe       │
│ cafe                 │ cafe       │ cafe       │
└──────────────────────┴────────────┴────────────┘
```

## gini {#gini}

The [`gini`](https://clickhouse.com/docs/reference/functions/aggregate-functions/gini) aggregate function, introduced in ClickHouse 26.8, measures inequality in a set of nonnegative values. A result of zero means that all values are equal and a value of 1 means complete inequality.

Let's use the [San Francisco employee compensation dataset](https://data.sf.gov/City-Management-and-Ethics/Employee-Compensation/88g8-5mnd/about_data) to compare regular pay with pay including overtime. We'll load the complete calendar-year 2025 dataset:

<pre><code type='click-ui' language='sql'>
CREATE TABLE sf_pay_2025
ORDER BY department
AS
SELECT *
FROM url(
    'https://data.sf.gov/resource/88g8-5mnd.json?$select=department,salaries,overtime,total_salary&$where=year%3D%272025%27%20AND%20year_type%3D%27Calendar%27&$limit=50000',
    'JSONEachRow',
    'department String, salaries Decimal64(2), overtime Decimal64(2), total_salary Decimal64(2)'
);
</code></pre>

This query computes the Gini coefficient for three departments, excluding records with negative regular pay or overtime, and records without positive total pay:

<pre><code type='click-ui' language='sql'>
SELECT
    department,
    count() AS pay_records,
    round(gini(salaries), 3) AS regular_pay_gini,
    round(gini(salaries + overtime), 3) AS with_overtime_gini
FROM sf_pay_2025
WHERE salaries >= 0 AND overtime >= 0 AND total_salary > 0
    AND department IN ('Police', 'Fire Department', 'Public Health')
GROUP BY department
ORDER BY with_overtime_gini - regular_pay_gini DESC;
</code></pre>

```shell
┌─department──────┬─pay_records─┬─regular_pay_gini─┬─with_overtime_gini─┐
│ Police          │        3037 │            0.254 │              0.335 │
│ Fire Department │        2054 │            0.211 │              0.255 │
│ Public Health   │       10192 │            0.353 │              0.351 │
└─────────────────┴─────────────┴──────────────────┴────────────────────┘
```

Including overtime increases pay inequality in Police and Fire, while Public Health changes very little.

## Regression functions {#regression-functions}

As the [Principal Partner and Front of Shirt Sponsor of Fulham Football Club](https://clickhouse.com/blog/clickhouse-announced-principal-partner-sponsor-fulham-fc), we are avidly following the English Premier League. One hypothesis often put forward is that clubs with bigger wage bills finish higher in the league.

ClickHouse 26.9's linear regression functions let us test that idea. We'll use [`regr_r2`](https://clickhouse.com/docs/reference/functions/aggregate-functions/regr_r2) to measure how well a straight line fits the relationship, along with [`regr_slope`](https://clickhouse.com/docs/reference/functions/aggregate-functions/regr_slope) and [`regr_intercept`](https://clickhouse.com/docs/reference/functions/aggregate-functions/regr_intercept) to calculate the line itself.

We've downloaded [FBref's estimated annual player wages](https://fbref.com/en/comps/9/2023-2024/wages/2023-2024-Premier-League-Wages) and combined them with each season's final league standings.

The [dataset](https://gist.github.com/mneedham/eda533fe9dc43de22ee7814976d96ef1#file-premier-league-wages-jsonl) contains 260 records: all 20 clubs in each of the 13 seasons from 2013–14 to 2025–26. Each record represents one club in one season. Wages are in £s and positions run from 1 (champions) to 20.

<pre><code type='click-ui' language='sql'>
CREATE TABLE premier_league_wages
ORDER BY season
AS SELECT *
FROM url(
    'https://gist.githubusercontent.com/mneedham/eda533fe9dc43de22ee7814976d96ef1/raw/premier-league-wages.jsonl'
);
</code></pre>

Here are five sample records:

<pre><code type='click-ui' language='sql'>
SELECT *
FROM premier_league_wages
ORDER BY rand()
LIMIT 5;
</code></pre>

```shell
┌─season──┬─club──────────────┬─annual_wages_gbp─┬─league_position─┬─points─┬─points_deducted─┐
│ 2021-22 │ West Ham United   │         74556000 │               7 │     56 │               0 │
│ 2024-25 │ Leicester City    │         65416000 │              18 │     25 │               0 │
│ 2025-26 │ Everton           │         75379200 │              13 │     49 │               0 │
│ 2022-23 │ Nottingham Forest │         53430000 │              16 │     38 │               0 │
│ 2024-25 │ Fulham            │         68406000 │              11 │     54 │               0 │
└─────────┴───────────────────┴──────────────────┴─────────────────┴────────┴─────────────────┘
```

We're using annual wages — the independent variable, `x` — to explain final league position — the dependent variable, `y`. All three functions expect their arguments in the order `(y, x)`, so we pass league position first and wages second. We'll express wages in £millions to make the slope easier to interpret and fit a separate line for each season:

<pre><code type='click-ui' language='sql'>
WITH
    toFloat64(league_position) AS position,
    annual_wages_gbp / 1e6 AS wages_millions
SELECT
    season,
    count() AS clubs,
    round(regr_r2(position, wages_millions), 3) AS r_squared,
    round(regr_slope(position, wages_millions), 4) AS slope,
    round(regr_intercept(position, wages_millions), 3) AS intercept
FROM premier_league_wages
GROUP BY season
ORDER BY season;
</code></pre>

```shell
┌─season──┬─clubs─┬─r_squared─┬───slope─┬─intercept─┐
│ 2013-14 │    20 │     0.538 │  -0.154 │    17.898 │
│ 2014-15 │    20 │     0.588 │ -0.1314 │    17.845 │
│ 2015-16 │    20 │     0.273 │ -0.0988 │    16.366 │
│ 2016-17 │    20 │     0.477 │ -0.1168 │    18.335 │
│ 2017-18 │    20 │       0.5 │ -0.0987 │    17.974 │
│ 2018-19 │    20 │     0.671 │ -0.1149 │    19.716 │
│ 2019-20 │    20 │      0.52 │ -0.1079 │     18.89 │
│ 2020-21 │    20 │     0.617 │ -0.0952 │    18.436 │
│ 2021-22 │    20 │     0.542 │ -0.0773 │    17.085 │
│ 2022-23 │    20 │     0.293 │ -0.0558 │    15.661 │
│ 2023-24 │    20 │     0.695 │ -0.0897 │    18.891 │
│ 2024-25 │    20 │       0.3 │ -0.0644 │     16.62 │
│ 2025-26 │    20 │     0.359 │ -0.0685 │    17.768 │
└─────────┴───────┴───────────┴─────────┴───────────┘
```

In 2023–24, the R² value of `0.695` means that this straight-line fit accounts for about 69.5% of the variation in league position across the 20 clubs. There's a clear relationship, but plenty of room for exceptions: Manchester United had the highest wage bill and finished eighth. The weakest fit is in 2015–16, with R² of `0.273`: Leicester City won the league despite having only the 17th highest estimated wage bill.

The slopes are negative because a smaller position number is better. In 2023–24, the slope is `-0.0897`. Since we divided wages by one million in the query, this means each additional £1 million in annual wages corresponds to a fitted position `0.0897` places higher. We can multiply that by ten to make it easier to picture: an extra £10 million corresponds to `10 × 0.0897 = 0.897` places higher along the fitted line — almost one place.

The intercept of `18.891` is the fitted league position when annual wages are zero. That isn't a realistic wage bill for a Premier League club — you wouldn't have any players willing to play! It sets the height of the line, while the slope tells us how the fitted position changes as wages increase. Together, they give us:

```text
fitted league position = 18.891 - 0.0897 × annual wages in £millions
```

## arrayBottomK and arrayTopK {#arraybottomk-and-arraytopk}

Introduced in ClickHouse 26.6, [`arrayBottomK`](https://clickhouse.com/docs/reference/functions/regular-functions/array-functions#arrayBottomK) returns the smallest K elements of an array. [`arrayTopK`](https://clickhouse.com/docs/reference/functions/regular-functions/array-functions#arrayTopK) does the reverse, returning the largest K elements. For lap times, these give us a runner's fastest and slowest laps.

We've compiled a [running dataset in a GitHub Gist](https://gist.github.com/mneedham/eda533fe9dc43de22ee7814976d96ef1#file-athletics-laps-jsonl), covering the Tokyo 2020 Olympics (held in 2021), Oregon 2022 World Championships, and Budapest 2023 World Championships.

Each row represents one athlete in one race. It contains their name, the competition, race date and distance, and a `lap_seconds` array with the time taken to complete each full 400-metre lap, in race order.

We can load the data directly from the gist using `url()`, which infers the JSONL format and fields:

<pre><code type='click-ui' language='sql'>
CREATE TABLE athletics_laps
ORDER BY athlete
AS SELECT *
FROM url(
    'https://gist.githubusercontent.com/mneedham/eda533fe9dc43de22ee7814976d96ef1/raw/athletics-laps.jsonl'
);
</code></pre>

This query finds Joshua Cheptegei's three fastest and three slowest laps in each of his 10,000m finals:

<pre><code type='click-ui' language='sql'>
SELECT
    competition,
    arrayBottomK(3, lap_seconds) AS fastest_three_laps,
    arrayTopK(3, lap_seconds) AS slowest_three_laps
FROM athletics_laps
WHERE athlete = 'Joshua CHEPTEGEI' AND distance_m = 10000
ORDER BY race_date;
</code></pre>

```shell
┌─competition───────────────────────┬─fastest_three_laps──┬─slowest_three_laps──┐
│ Tokyo 2020 Olympics               │ [53.93,56.6,60.9]   │ [76.5,72.2,71.9]    │
│ Oregon 2022 World Championships   │ [53.39,60.06,63.77] │ [68.78,68.74,68.64] │
│ Budapest 2023 World Championships │ [53.45,59.72,63.93] │ [71.03,70.45,70.44] │
└───────────────────────────────────┴─────────────────────┴─────────────────────┘
```

Smaller times mean faster laps, so `arrayBottomK` returns the three fastest in ascending order, while `arrayTopK` returns the three slowest in descending order. Cheptegei's fastest lap in each race was his final one, at roughly 53–54 seconds.

His three slowest laps in Oregon were all below 69 seconds, while his slowest in Tokyo was 76.5 seconds. This shows how pacing varied between races; tactics, conditions, and competitors also affect the times.

If your values are already stored as separate rows, you can use `ORDER BY lap_seconds ASC LIMIT 3` to find the three fastest laps overall, or `DESC` for the three slowest.

We covered [Top-K dynamic filtering for `GROUP BY` in the 26.10 release post](https://clickhouse.com/blog/clickhouse-release-26-10#top-k-dynamic-filtering-for-group-by), which explains how ClickHouse can speed up qualifying `GROUP BY ... ORDER BY … LIMIT` queries.

<style>
div.w-full + p,
span.relative + p {
  text-align: center;
  font-style: italic;
}
</style>
