---
title: "ClickHouse releases in numbers: 2026"
date: "2026-12-31T04:37:41.789Z"
author: "Mark Needham and Tom Schreiber"
category: "Engineering"
excerpt: "Explore ClickHouse’s 2026 releases in numbers, with interactive charts for new features, functions, bug fixes, performance optimizations, contributors, and release webinars."
---

# ClickHouse releases in numbers: 2026

We're getting towards the end of 2026, so we thought it'd be fun to look back at the year's ClickHouse releases in numbers. We've already covered some of Alexey's favorite features and explored the new functions. This time, we're counting the features, bug fixes, and performance optimizations, and looking at the people and AI agents behind them.

The charts cover all twelve releases of 2026. Each one is interactive, so you can play around with the data, explore individual releases, and compare this year's progress with the whole of 2025.

## New features {#new-features}

It's been a busy year for new features, with 474 new-feature PRs across all twelve releases, compared with 247 in the whole of 2025. That's about 92% more. Alexey wrote about [how we're using coding agents at ClickHouse](https://clickhouse.com/blog/agentic-coding) back in April, and you can see the pace of new features pick up from around that point.

For a closer look at some of this year's highlights, Alexey has picked out [his favorite features of 2026](https://clickhouse.com/blog/alexey-favorite-features-2026).

<iframe src="/uploads/releases_2026_december_features_51bc7d4a67.html" title="ClickHouse 2026 feature PRs by release" width="100%" height="650" loading="lazy" style="border:0;border-radius:12px;"></iframe>

## Bug fixes {#bug-fixes}

We've been busy fixing bugs too, with 5,333 bug-fix PRs across all twelve releases, more than five times the 1,022 in the whole of 2025.

<iframe src="/uploads/releases_2026_december_fixes_5638dbdd3c.html" title="ClickHouse 2026 bug-fix PRs by release" width="100%" height="650" loading="lazy" style="border:0;border-radius:12px;"></iframe>

## Performance optimizations {#performance-optimizations}

December alone brought more performance optimizations than the whole of 2025: 440 compared with 281. The pace really picked up in the second half of the year, with October, November and December accounting for about 61% of the 1,808 optimizations.

<iframe src="/uploads/releases_2026_december_performance_95249dd72a.html" title="ClickHouse 2026 performance PRs by release" width="100%" height="650" loading="lazy" style="border:0;border-radius:12px;"></iframe>

What did that look like for query performance? [VersionsBench](https://benchmark.clickhouse.com/versions/) runs the same 43 analytical queries against 100 million rows of web traffic data on the same hardware for each release. By June, they were about 5% faster on hot runs and 6% faster on cold runs than in 25.12. By December, the same queries were **2.19× faster on hot runs and 1.85× faster on cold runs**.

<iframe src="/uploads/releases_2026_query_speed_fit_50d68e5f5d.html" title="How much faster did analytical queries get in 2026?" width="100%" height="550" loading="lazy" style="border:0;border-radius:12px;"></iframe>

At this rate, we might need a taller y-axis in 2027. Stay tuned.

## Contributors {#contributors}

Across all twelve releases, 531 different accounts contributed. Here's how that breaks down by release. Each bar counts an account once, so someone who contributed to several releases appears in several bars. Click a bar to see who contributed.

<iframe src="/uploads/releases_2026_december_contributor_counts_d7bf361bba.html" title="Distinct ClickHouse contributors per release in 2025 and 2026" width="100%" height="650" loading="lazy" style="border:0;border-radius:12px;"></iframe>

Next, let's have a look at PRs by contributor, which is where things get interesting! Our CTO, Alexey Milovidov, has consistently been one of our leading contributors and jointly topped the list by PR count in 2025, alongside Pavel Kruglov. This year, one of our AI agents, [GroeneAI](https://clickhouse.com/blog/meet-groeneai-our-autonomous-contributor-to-clickhouse), has taken a considerable lead, with 3,044 credited PRs compared to Alexey's 1,788. In the November release alone, it was credited on about four times as many PRs as Alexey.

Clearly, Alexey needs to step his game up!

<iframe src="/uploads/releases_2026_december_contributors_08b87e018c.html" title="ClickHouse 2026 contributors by release" width="100%" height="1100" loading="lazy" style="border:0;border-radius:12px;"></iframe>

GroeneAI is credited on 2,161 of the bug fixes that we counted earlier. Some of those tackle bugs that had been around for years. For example, a `GROUPING SETS` query could omit its grand-total row. That issue was [reported in March 2024](https://github.com/ClickHouse/ClickHouse/issues/61461) and [fixed by GroeneAI in October 2026](https://github.com/ClickHouse/ClickHouse/pull/123539), more than two and a half years later.

It's been great to see plenty of new names getting involved. The twelve releases included 337 verified first-time contributors, about two and a half times the 134 in the whole of 2025. You can click on a release below to see who contributed and explore their first merged PRs.

<iframe src="/uploads/releases_2026_december_newcomers_0ac6a7290b.html" title="Verified first-time ClickHouse contributors in the 2026 releases" width="100%" height="1100" loading="lazy" style="border:0;border-radius:12px;"></iframe>

## Release webinars {#release-webinars}

We've always streamed the release webinars on YouTube, but because of limitations of Zoom, we were only able to configure the YouTube stream as we went live. Since 26.8, we changed our streaming tool and the new one lets us schedule streams in advance, so you can see when the next one is coming. We've also started streaming to LinkedIn and x.com as well, and perhaps we'll add a few more platforms in the future.

The chart below stacks the views from YouTube, LinkedIn and X for each release, including people catching up afterwards. You can click a platform to see it on its own. For YouTube, you can also check the likes and compare with 2025.

<iframe src="/uploads/releases_2026_december_webinars_1bd4e743eb.html" title="ClickHouse 2026 release webinar views and likes" width="100%" height="650" loading="lazy" style="border:0;border-radius:12px;"></iframe>

Over on LinkedIn, the [October stream](https://www.linkedin.com/events/7518649334570332161/) had 957 video views, [November's](https://www.linkedin.com/events/7527021457445380096/) had 1,226, and [December's](https://www.linkedin.com/events/7536455049531764736/) had 480. The broadcasts on X had [792 views in November](https://x.com/i/broadcasts/2jPOYNVMWrKNeZ) and [672 in December](https://x.com/i/broadcasts/2brvnnWeLZobrd).

Together with YouTube, that brings the total to 21,991 platform-reported views, including 1,916 for December. The counters were collected on 18 December and include people catching up afterwards. Each platform counts views differently, and the total can include the same viewer on multiple platforms.
