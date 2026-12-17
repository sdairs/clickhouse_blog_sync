---
title: "How SpotOn moved restaurant reporting from Postgres to ClickHouse Cloud for sub-second load times"
date: "2026-12-17T01:10:06.913Z"
author: "ClickHouse"
category: "User stories"
excerpt: "SpotOn moved restaurant reporting from a 27 TB Postgres database to ClickHouse Cloud with ClickPipes, bringing report load times to 169 ms at P50 and 739 ms at P95."
---

# How SpotOn moved restaurant reporting from Postgres to ClickHouse Cloud for sub-second load times

## Summary

- SpotOn uses ClickHouse Cloud to power real-time reporting for restaurants, covering everything from payroll and tips to sales performance and P&L analysis.
- After their Postgres database grew to 27 TB and some reports stopped loading altogether, the team moved reporting over using ClickPipes.
- Reports now load in 169 ms at P50 and 739 ms at P95, and SpotOn has since built new capabilities like customer data APIs, data observability, and agentic search.

It's the end of a busy dinner shift, and a server is wiping down their last table. Before they head home, they want to know exactly what they made that night. As Aaron Rank puts it, "I need to know how much credit card tips I get, how much cash tips I get, and I need to know that right now because I want to get out of here."

Aaron is a staff engineer at [SpotOn](https://www.spoton.com/), a restaurant technology and financial services company that helps operators of all sizes, from small mom-and-pop shops to large multi-location groups, run more profitable businesses. Its cloud-based platform covers point of sale (POS), online ordering and reservations, labor management, AI-powered P&L analysis, and more.

Reporting is core to SpotOn's offering, and one of the main reasons restaurants choose it. In addition to tracking tips, teams use it to run payroll and accounting, monitor sales and menu performance, and understand what landed in their bank account and why. All of it runs in real time. "It's not like a PM going, 'Hey, can you make it fast?'" Aaron says. "We actually have users who are like, 'I need to do this so I can get on with my day.'"

We caught up with Aaron and senior engineering manager Kris Schultz to hear how SpotOn moved its reporting off an overloaded Postgres database and onto ClickHouse Cloud, how the move brought report load times under a second, and what the team has built since.

## Postgres at its breaking point to meet SLAs

SpotOn's reporting originally ran on Postgres on Amazon RDS. The database held up well, to a point. Postgres eventually ballooned to 27 TB, though Aaron notes the problems started well before it reached that size. SpotOn's SLA called for 95% of reports to load in under five seconds. Across 150 or so reports, most loaded within that window, but a long tail didn't. "Some reports were very difficult to manage," Aaron says. "We had them, but they would take too long to load"

Merchants noticed and began voicing their concerns to support. "You would hear it from customers and that's something we knew we needed to fix immediately," Aaron says.

There was also a heavy operational burden. "The amount of knowledge we had to have about Postgres to keep it running, the auto vacuuming and all this stuff," Aaron adds. "We needed to solve this and give our customers a better experience."

## Migrating to ClickHouse Cloud

Aaron had a little experience with ClickHouse. After some research, he concluded it could replace their previous solution with something close to a lift and shift. He put together a POC in about a week and presented it to leadership. SpotOn's CTO, Mark Walz, told him, "Okay, let's go."

From the beginning, SpotOn opted for [ClickHouse Cloud](https://clickhouse.com/cloud) over self-hosting. As Kris notes, the reporting team was made up of traditional back-end and full-stack engineers, and there was "no one with data engineering or data operations experience to run a system like that."

"Even managing that RDS instance was too much," Aaron adds. "Now put in ClickHouse, and you've got ZooKeeper at the time and all of these things... absolutely not."

The team knew ClickHouse could do the job, but they still had to find a way to get 27 TB out of Postgres and into it. As Aaron puts it, "That was step one of, can we even do this?"

As luck would have it, [ClickHouse had just acquired PeerDB](https://clickhouse.com/blog/clickhouse-acquires-peerdb-to-boost-real-time-analytics-with-postgres-cdc-integration), which became foundational for [ClickPipes](https://clickhouse.com/docs/integrations/clickpipes/home). They began chatting with Sai Srirampur (former co-founder of PeerDB and who now leads [ClickHouse Managed Postgres](https://clickhouse.com/cloud/postgres)). "He was super helpful from the get-go, and very excited because of the size of the data," Aaron says. To make it work, Sai and the ClickHouse team had to innovate. "It took a couple weeks, but we got there together," he adds.

For Aaron, who had spent his first year at SpotOn fighting Postgres, getting the data across was a big moment. "It was like, there's a light at the end of the tunnel," he says. "ClickPipes and ClickHouse will always have a special place for me, because they really stepped in and helped us when we needed it."

## Unifying the data foundation for 2 POS products

Meanwhile, the team had a second challenge to solve. SpotOn runs two point-of-sale (POS) products. Restaurant POS is the longer-lived product, built to handle "anything from a quick-serve bakery to a very complicated Michelin star restaurant," Aaron says, and it can even be adapted for retail. Express is newer and more streamlined. Having two products meant two database schemas, two sources of data, and one team responsible for reporting on both.

"The idea was to unify these two so we can have one set of reports," he says. "It doesn't matter which POS system you use, you'll get your reports, because the POS systems report from the same ClickHouse platform, regardless of where it comes from."

The team built a new unified schema around a one-big-table approach. "We have an order and just take anything that's aligned with that and put it in a table," Aaron explains, noting that they use ClickHouse [arrays](https://clickhouse.com/docs/sql-reference/data-types/array) and [tuples](https://clickhouse.com/docs/sql-reference/data-types/tuple) to model the data.

For Restaurant POS, the legacy product, point-of-sale data originates in MongoDB, flows through a message bus, and is transformed and written into Postgres. From there, [ClickPipes](https://clickhouse.com/cloud/clickpipes) syncs it into ClickHouse, which handles all the reads. As a result, Postgres shrank from 27 TB to a few terabytes and no longer needs a read replica. "It's a queue now," Aaron says. "Data gets in and then out. It's just really simplified operationally."

## Improved merchant CSAT, sub-second reports, with far more data

Before the move, SpotOn's target was a P95 report load time of under five seconds. With ClickHouse, P95 is 739 milliseconds, and P50 is 169 milliseconds. "I'm a big fan of ClickHouse because of the performance," Aaron says. "I don't like slow things."

He's still pushing for faster. "I'm constantly optimizing," he says. "It's also awesome because the faster you make your queries, the cheaper it gets. You use fewer resources. It's just better."

Express saw a similar boost after moving reporting off Snowflake. There, it was very expensive to run for around 100 customers, with queries taking tens of seconds, if they finished at all. On ClickHouse, report times dropped to a second. "It was one of those things where I was like, I can't believe it was costing this much less and getting these results," Aaron says.

Today, ClickHouse holds far more data than Postgres ever did. Years of data exist in both the old fact and dimension tables replicated from Postgres and the new unified model, and there are around 10 more data sources alongside them. Still, Aaron estimates that the total compressed footprint in ClickHouse is smaller than the 27 TB Postgres held for a single source.

Merchant sentiment has also changed for the better. "We no longer receive any complaints about performance. Customers have called out the improved stability, responsiveness, and the ability to query over wider ranges of data," Kris says. Most CSAT feedback, he notes, is about new reports customers would like to see. "We've certainly seen a shift away from 'reporting is not working' to request-enhancement type of feedback. We get to focus on adding value for the customer."

## Making sure every order adds up

ClickHouse also made it possible to check that the data is accurate, which Aaron calls "really important" since merchants rely on it to pay staff and reconcile deposits.

SpotOn runs continuous data observability queries through Metaplane, checking that the math holds from gross sales through each calculation step down to the payment amount. "We have an order that has items, it has payments, and each of these has an amount on them," Aaron says. "They all need to match."

On Postgres, that check would have meant a giant join across 70 fact and dimension tables. "It would never work," he says. "It wasn't even something we could think about doing."

Against the unified model in ClickHouse, the checks take around seven seconds. They run constantly, including on every release to SpotOn's ETL pipelines. Because both products feed into it, the team gets accuracy measurements for each one separately.

Kris says the checks give the team "much better and clearer direction to where bugs are at," so they get resolved faster. When SpotOn rolled out refund handling for Restaurant POS, the checks surfaced edge-case inconsistencies in a small fraction of orders, which the team fixed by revising the transformer and reprocessing the data.

In another recent case, a POS release stopped populating a field the reporting pipeline depends on. "Our data observability identified, hey, this summation isn't working properly," Kris says. "We looked at it, we see, okay, we're not getting this data anymore." They immediately escalated the issue to the upstream team that owned the field.

> "We're monitoring things and spotting problems as soon as they happen, and that is only because ClickHouse can support that." - Kris Schultz, Sr. Engineering Manager, SpotOn

## Building new AI applications with ClickHouse

With reporting stable, the team has shifted from fighting Postgres to expanding the platform's capabilities. One of the first things they built was a set of APIs that give merchants direct access to their data. "Everybody wants their own data," Aaron says.

Building the APIs, he notes, was never the hard part. The challenge was having a backend that could handle merchants pulling all their order data every day while reports ran against it. "With ClickHouse, that's okay," he says. "With Postgres, we just didn't have the capacity."

The team is also building out ClickHouse for agentic search in the merchant dashboard. Scrapers gather and index help content and generate embeddings, which ClickHouse stores and ranks by similarity. If a merchant asks how to change a menu, for example, the dashboard returns the top articles that explain it. This will replace what Aaron calls "kind of a fuzzy match" across text.

They're also currently building [SpotOn Assistant Manager](https://www.spoton.com/blog/spoton-assistant-manager-ai-agent/), a conversational agent that lets merchants ask questions about their data (e.g. labor, best-selling items) without navigating to the right report and filtering it, using Cube as a semantic layer on top of ClickHouse. "It's definitely an improvement for them to be able to just get the answer and then move on," Kris says.

![spoton-sam-answers.jpeg](https://clickhouse.com/uploads/spoton_sam_answers_bd867df396.jpeg)

Internally, nearly all of SpotOn's engineers and most of its product team connect their AI tools to ClickHouse through the [ClickHouse MCP server](https://github.com/clickhouse/mcp-clickhouse). "That was a very big unlock," Aaron says. "It used to be kind of copy-paste, but now it's, 'Hey, just go check this table.' Our development velocity really, really increased with use of the MCP."

For example, when Kris was triaging orders that came out wrong, he used the accuracy metrics to pull a list of orders with similar problems. Then he asked a coding agent to compare the raw data, the transformation, and the unified model table, and tell him what was wrong and how to fix it.

> "We can use a coding agent plus ClickHouse MCP to investigate the underlying data, help to pinpoint issues, and get them resolved. We're developing so much faster than before." - Kris Schultz, Sr. Engineering Manager, SpotOn

## A database that gets out of the way

Looking ahead, the team is excited about retiring the legacy Postgres setup and its 150 reports, now that they've built equivalents on their ClickHouse platform. "We will very much be happy when we can finally tear that thing down," Aaron says.

For all the performance and scalability ClickHouse has delivered, what Aaron appreciates is how little attention it demands. "I really like ClickHouse," he says, "but for the team, for the most part, it just gets out of the way and lets us build products. Whatever we need to do, it can do it, and we can just get on with our day."


---

## Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-cta-3434-get-started-today-sign-up&utm_blogctaid=3434)

---