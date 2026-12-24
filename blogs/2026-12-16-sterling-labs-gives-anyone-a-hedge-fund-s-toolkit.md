---
title: "Sterling Labs gives anyone a hedge fund’s toolkit with ClickHouse Cloud and Managed Postgres"
date: "2026-12-24T02:14:40.843Z"
author: "ClickHouse"
category: "User stories"
excerpt: "Sterling Labs powers always-on AI trading agents with ClickHouse Cloud and Managed Postgres, combining real-time analytics and single-digit-millisecond queries under one vendor."
---

# Sterling Labs gives anyone a hedge fund’s toolkit with ClickHouse Cloud and Managed Postgres

## Summary

- Sterling Labs gives anyone the data, compute and models a hedge fund runs on, and pods: AI agents that trade the strategy a user describes, around the clock, inside the risk limits the user sets.
- Pods react to the market as it moves, so the data under them has to answer in milliseconds. The team replaced MongoDB with ClickHouse Cloud for the columnar performance its time-series workloads demanded.
- They later added ClickHouse Managed Postgres for relational and vector data, gaining NVMe performance and the simplicity of both workloads under one vendor.

For decades, a hedge fund’s edge has come from three things: data, compute, and people who can turn both into a strategy. The largest funds spend hundreds of millions a year on data, including “alternative data” that never appears in an earnings report or press release: flight patterns, foot traffic counts, anonymized credit card panels, satellite images of Walmart parking lots. Then they pay for the quants who build models on top of it, and for the infrastructure that runs those models against the market every second it is open.

Individual investors have never had any of that. The past 20 years democratized the mechanics of investing—commission-free trades, fractional shares, instant buying and selling from your phone—but not the machinery behind a strategy. “Many retail investors are going off finance news or getting tips from social media,” says Hyon Lee, CTO at Sterling Labs.

[Sterling Labs](https://sterlinglabs.co/) is building that machinery for everyone. It gives users institutional market and alternative data, the compute to work with it, and Sterling’s own models, from company KPI forecasts to price targets and research written by AI agents. Its flagship product is pods: AI agents that run whatever strategy a user wants. A user describes the strategy in plain English—a market-neutral book, a bet on AI infrastructure, a portfolio that trades around earnings—and sets the limits on how much risk it can take. The pod then runs it around the clock, reacting to price moves, trading halts and breaking news as they happen. In effect, anyone can build a robot that takes exactly the risk they choose.

Sterling is led by CEO Alek Safarov, who previously founded GH, a long/short equity hedge fund, and CTO Hyon Lee, who co-founded the LTSE, a fully regulated US stock exchange, before spending years inside Citadel. Around them is a team of domain experts and industry veterans from firms like Coatue, Cinctive, Bridgewater, Citadel and GH.

We caught up with Hyon to learn what it takes to run that kind of platform, from replacing MongoDB with [ClickHouse Cloud](https://clickhouse.com/cloud) on AWS to how [ClickHouse Managed Postgres](https://clickhouse.com/cloud/postgres) lets the team run analytical and transactional workloads in one place.

## Why pods raise the bar on data infrastructure {#why_pods_raise_the_bar_on_data_infrastructure}

A research terminal waits for a person to open a page. A pod doesn’t wait for anyone. Each one is always on, and it wakes when something happens that matters to its book: a stock moving more than twice its usual daily range, a trading halt, a big headline. When it wakes, it needs the latest prices, its positions, its exposure against its limits, the news and its own memory of past decisions. Then it has to decide what to do before the moment has passed.

Multiply that by every pod on the platform, each running a different strategy across a different set of names, and the data layer stops being a back-office concern. If a query is slow, the pod is late, and in markets, late is the same as wrong.

Behind every pod sits the same data the terminal shows: hundreds of data streams from dozens of institutional vendors, spanning tick and order book data, SEC filings, earnings transcripts, news, macro releases, and alternative data feeds. Sterling’s research agents turn that into the models pods lean on, such as KPI forecasts and price targets, with every source cited, so a user can see why their pod made the trade it made.

## Turning years of market data into real-time decisions with ClickHouse {#turning_years_of_market_data_into_real-time_decisions_with_clickhouse}

When Hyon joined, all of that data lived in MongoDB, but he knew a general-purpose document store wasn’t going to carry this type of workload. When Alek asked why pages were taking so long to load, about 10-15 seconds, Hyon explained, “Mongo wasn’t designed for this… the tool is the wrong shape.”

Price history is the clearest example. Sterling aggregates one-minute bars dating back to 2018 and computes derived values on top of them (e.g. P&L, Greeks). Users see it as the chart that opens with every company; pods use the same history to judge how far a stock has moved against its normal range and to mark their books. “That’s a lot,” Hyon says, “and the user needs to be able to zoom in and out quickly.” Serving that from a document store like Mongo meant aggregating columnar data it was never designed to hold.

What Sterling needed was a [columnar database](https://clickhouse.com/docs/resources/support-center/knowledge-base/general-faqs/columnar-database) built for real-time analytics. “ClickHouse was already on the table,” Hyon says. In addition to its performance edge, the team was drawn to ClickHouse Cloud’s [compression](https://clickhouse.com/docs/guides/clickhouse/data-modelling/compression/compression-in-clickhouse) and [pricing](https://clickhouse.com/pricing), given how much data they were storing. Now in production, that advantage with historical market data, time-series data, and more has held up for large-scale analytical queries: “I look at the bill and say, ‘Wow, we’re storing so much, but only paying this much… this is very cheap.’”

## Betting on NVMe-backed Postgres fused with ClickHouse {#betting_on_nvme-backed_postgres_fused_with_clickhouse}

About a month after the ClickHouse decision, a second gap opened. Sterling’s platform has companies, and companies have multiple stock symbols. It has users, and now pods, each with its own mandate, risk limits, orders and memory. All of that data has to be joined. “It was very apparent that we needed a relational database as well,” Hyon says.

He had spent a decade in a world where, as he puts it, “relational database equals Postgres.” In past startups he’d always started with the users table, adding specialized databases later. “This was a little different direction than I’m used to going, but we got there eventually,” he says.

First, he had to convince the team. “Everything was already built on Mongo, and restructuring meant introducing new infrastructure and new processes to handle a completely different database,” he says. Since Sterling was already on AWS, Hyon pulled data into Aurora and ran a query joining three tables. What took 10 to 15 seconds in Mongo came back in around 40 milliseconds. “I just had to show it once, and people said, alright, let’s move to this.”

Aurora proved the value of Postgres, but it was never meant to be a permanent solution. Around the same time Sterling was transitioning from Mongo to ClickHouse, [ClickHouse Managed Postgres](https://clickhouse.com/cloud/postgres) was in private preview. “The timing worked out perfectly,” Hyon says.

Its biggest appeal was consolidating OLAP and OLTP workloads under one roof. “I just like to minimize the number of vendors I have to interact with,” Hyon says. He was also “really pleasantly surprised” to learn that the instances run on local NVMe drives rather than storage reached over a network, a difference ClickHouse benchmarks at up to 10x faster on disk-bound workloads. “That makes it so much more performant,” he adds.

More fundamentally, ClickHouse’s managed Postgres service fit a preference for specialized tools Hyon had formed over years of running infrastructure. “I’ve always found that a very specialized database vendor gives me the most control and observability,” he says. That, plus what he calls “very attractive pricing,” settled it. “I was like, okay, let’s give this a go.”

## Cleaning and migrating terabytes of data {#cleaning_and_migrating_terabytes_of_data}

Sterling was heading into a soft launch, and its data “terabytes and terabytes,” as Hyon puts it, was still scattered across S3 and Mongo, with the rest arriving from vendors over REST APIs and FTP. All of it had to be pulled in, cleaned, and consolidated in Postgres.

Hyon remembers one of Sterling’s quants finding prices that appeared to jump 20x in a single day. The reasons were mundane and various: a mishandled stock split, a corporate action missed by a day, a ticker’s history stitched across two different companies (e.g. FB to META). On a research page, a bad price is an embarrassment. For an agent that trades on it, it’s a bad decision. Each one had to be tracked down and corrected before the data could be trusted.

The load path needed work, too. ClickHouse’s [Query Insights](https://heylo.com/invite/KXJMTNIQ) flagged that Sterling was inserting rows one at a time, creating a bottleneck. The ClickHouse team recommended batching 1,000 to 10,000 rows at a time, which made the ingestion pipeline much faster.

When looking at price charts, users can switch between 1-minute, 5-minute, 15-minute, and hourly views. Sterling had been computing those aggregations on the fly. Given how heavily the chart gets hit, the team decided to precompute them in Postgres, where the data already sat. That helped, but the charts still weren’t snappy enough. So they moved the precomputed data to ClickHouse, where it lives today. [ClickPipes](https://clickhouse.com/cloud/clickpipes), ClickHouse Cloud’s native ingestion layer, handled the 10 TB table in about a day.

Hyon is quick to shout out the “amazing support” he received throughout the migration. When heavy transformations spiked memory and compute faster than autoscaling could respond, the ClickHouse team was on a call in the middle of the night. They also helped think through the shape of the data, including what belonged where. “Without that support, we wouldn’t have been able to manage it in time,” he says. “I’ve never met a vendor so engaged and willing to help out any time… that’s been invaluable. You can’t put a price on that.”

## The best of both worlds {#the_best_of_both_worlds}

Today, Sterling runs its analytical and transactional workloads side by side, each on the database built for it.

> “With ClickHouse Managed Postgres, we enjoy the best of both worlds: analytical and transactional workloads under one roof, on high-performance NVMe storage, backed by an incredibly supportive vendor.” — Hyon Lee, CTO at Sterling Labs

The data is split cleanly across the two databases. ClickHouse holds anything that changes over time, such as prices, derived values (e.g. valuation multiples), and company-to-company metrics like market share. It’s the larger of the two by volume. Postgres holds nearly everything else (news embeddings, generated reports, earnings documents, pod mandates, orders and memory, and the company and user records underneath it all), totaling around 8.5 TB of hot data on NVMe.

With ClickHouse Managed Postgres, Sterling’s most-called queries return in single-digit milliseconds. Internally, the quants gain the most. They do the number-crunching behind everything Sterling publishes, and the difference between waiting on a query and not waiting compounds across a day. “I know I’m delivering snappy results to them,” Hyon says.

The console has also changed who can ask questions at all. When the Postgres service first rolled out, Hyon told Alek he’d need to download and install pgAdmin to query the data. Alek pointed out that in ClickHouse he could simply run SQL from the browser. Hyon mentioned it to the ClickHouse team, and within two weeks the Postgres console had its own SQL editor. “That moment told us we definitely chose the right vendor,” he says, adding that he hasn’t opened pgAdmin since, and Sterling’s quants now query from the console, too.

The biggest payoff shows up in the product itself. Sterling uses AI to process incoming data, surface insights and, through pods, act on them. That only works if the number-crunching keeps pace with the market. As Hyon notes, this isn’t the brick-and-mortar advisor you sit down with once a quarter to discuss strategy. When a headline hits, a user’s pod is already reading it, and the analysis behind its next move needs to be ready and waiting.

> “We’re trying to build the most modern system possible for our customers. To deliver that, it’s critical to be able to do the number-crunching as fast as possible. That’s our business, and ClickHouse provides it for us.” — Hyon Lee, CTO at Sterling Labs

## What’s next for Sterling Labs and ClickHouse {#whats_next_for_sterling_labs_and_clickhouse}

As Sterling heads into its hard launch, it is opening pods up to its users: anyone will be able to describe a strategy, set its limits and let a pod run it. Alongside pods sits a portfolio view. Users connect their brokerage accounts, and the platform tracks what they hold and how its value moves with the market. The portfolio spans both databases at once, using the [pg_clickhouse](https://clickhouse.com/blog/introducing-pg_clickhouse) extension to join user records in Postgres against price history in ClickHouse. “This is where the two worlds finally meet and shine together,” Hyon says. It is the same pattern a pod relies on every time it wakes: its own records in Postgres, the market in ClickHouse.

The team has also been playing around with ClickHouse’s AI features. Hyon already queries across both databases from Claude Code using [ClickHouse MCP](https://clickhouse.com/blog/integrating-clickhouse-mcp), and he has his eye on [ClickHouse Agents](https://clickhouse.com/blog/clickhouse-agents-managed-postgres), which is built on open-source AI chat platform [LibreChat](https://clickhouse.com/blog/clickhouse-acquires-librechat) and lets users explore their data and generate charts in plain English. Choosing the right visualization takes real domain judgment, he notes, and it’s the one thing his current setup can’t do.

For a CTO with a small team, a big mission, and a ton of surface area to cover, ClickHouse’s appeal goes beyond performance and affordability. “They really do a good job of allowing me to focus on the right problems,” Hyon says. “Even the things I should be worrying about, they’ve taken off my plate. I don’t know if anyone can beat that.”

---

## Get started with ClickHouse Managed Postgres today

Interested in seeing how ClickHouse Managed Postgres works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?intent=pg&loc=blog-cta-3507-get-started-with-clickhouse-managed-postgres-today-sign-up&utm_blogctaid=3507)

---