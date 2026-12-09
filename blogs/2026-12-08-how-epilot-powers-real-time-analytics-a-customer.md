---
title: "How epilot powers real-time analytics, a customer data lake, and AI agents with the ClickHouse platform"
date: "2026-12-09T17:36:07.157Z"
author: "ClickHouse"
category: "User stories"
excerpt: "epilot uses ClickHouse Cloud to power real-time analytics, a paid customer data lake, and AI agents for more than 200 energy companies."
---

# How epilot powers real-time analytics, a customer data lake, and AI agents with the ClickHouse platform

## Summary

- epilot uses ClickHouse Cloud as the data foundation for its energy platform, powering real-time analytics, customer BI, and AI agents for 200+ tenants.
- They migrated from Redshift and three other data stores to ClickHouse, which ran benchmark queries nearly 8x faster in early testing, at about 20% of the cost.
- Per-tenant row policies enabled a paid Data Lake as a Service offering, a major new revenue stream
- ClickHouse now powers seven workloads, including agent tracing with Langfuse and ClickHouse Managed Postgres.

Imagine a family in Munich orders a heat pump and solar panels. They configure the offer online, sign a contract with their utility, and wait for the grid operator to approve the connection. An installer then fits the system, followed by years of service, billing, and support. 

“For this one order, it takes five different parties working together,” says distinguished engineer Suresh Sivasankaran. “This is where epilot comes in.”

[epilot](https://www.epilot.cloud/en) is an all-in-one cloud platform for the energy transition. Energy suppliers, grid operators, and solution providers use it to manage customers, contracts, products, meters, and grid assets. Today, more than 200 enterprises rely on the platform, including some of Germany’s largest municipal utilities. 

As Suresh explains, every step of every order creates data, and “with every piece of data, people expect answers.” epilot’s customers want to know things like how many installs are waiting on grid approval. Internally, customer success, sales, and product teams want to know how customers are performing and which features they’re adopting.

Before ClickHouse, neither group could get answers easily. “The data was spread across different sources, and we had no easy way to bring it all together,” Suresh says.

At [ClickHouse Open House Munich](https://clickhouse.com/openhouse/munich-2026) in October 2026, Suresh shared how epilot solved the problem by betting on the ClickHouse platform, and how that bet has since grown into the foundation for real-time analytics, a new revenue stream, and an AI layer.

## Migrating to ClickHouse Cloud delivered 87% faster queries and cut costs by 80%

When epilot began looking for a new data foundation, they had three primary needs. The first was real-time analytics for customers. “They don’t want to wait hours to find out the status of some order for their end customers,” Suresh says.

The second was faster time to scale, with as little operational overhead as possible. As Suresh notes, epilot is fully serverless on AWS, with no infrastructure or platform team; one of the team’s engineering principles is “rent over build.” The third was giving internal teams the answers they needed to be more data-driven.

In epilot’s previous setup, analytical data was spread across Redshift Serverless, InfluxDB for time-series data, Aurora Postgres, and Athena on S3. Shipping a new metric meant stitching together data from multiple sources, none of them built for live, self-service queries.

epilot built a first prototype on ClickHouse Cloud. On a minimal configuration, a benchmark query that took 36 seconds in Redshift Serverless finished in 4.7 seconds, and the team estimated warehouse costs at about a fifth of Redshift’s. 

> “ClickHouse Cloud was both faster and cheaper while meeting our governance and security standards. That’s a rare combination, and it made our decision easy.” — Suresh Sivasankaran, Distinguished Engineer, epilot

But speed and cost were only part of the evaluation. ClickHouse also had to offer a developer experience that let product teams and engineers keep building on the platform. And it had to meet strict governance needs. As Suresh says, “We operate in really critical infrastructure in the energy system, and our customers really care about governance and security.”

## Building real-time pipelines and establishing security and governance on the ClickHouse platform

Getting data into ClickHouse follows the same serverless pattern as the rest of epilot’s architecture. Every microservice stores its data in DynamoDB, and every change streams into EventBridge. From there, SQS queues buffer the events, Lambda functions transform them, and the results land in ClickHouse Cloud over HTTP. As Suresh puts it, “This is a simple pipeline that’s very easy for us to get started with and adapt.”

![](https://clickhouse.com/uploads/epilot_dynamodb_ingestion_pipeline_clickhouse_preview_0c13f384b3.png)

*epilot’s ingestion pipeline, from DynamoDB change streams to ClickHouse Cloud.*

Each domain (e.g. entities, workflows, journeys, portals, telemetry) has its own pipeline. Today, epilot has 30 or 40 of them running into ClickHouse Cloud. A single pipeline peaks at around 25,000 events per minute; inserts stay steady without batch windows or nightly loads. A dead-letter queue catches any failed batches and replays them, so no events are lost.

The other half of the data foundation is governance. “Our customers really need to know that nobody else sees their data,” Suresh says. To guarantee that, epilot uses ClickHouse’s [row policies, roles, and grants](https://clickhouse.com/docs/concepts/features/security/access-rights). Every tenant gets their own user, a row policy that filters every query to that tenant’s `org_id`, and a set of simplified views with plain column names. Internal workloads run on [separate compute](https://clickhouse.com/docs/cloud/reference/warehouses), so they don’t compete with customer queries.

All of this shows up as in-product dashboards that render live data as customers click around. [Columnar storage](https://clickhouse.com/resources/engineering/what-is-columnar-database) and [materialized views](https://clickhouse.com/docs/concepts/features/materialized-views) that track each entity’s latest state keep queries under 100 milliseconds at P95, with the same latency across all 200-plus tenants. “Running live queries is almost instant,” Suresh says. “Customers are really happy about it.”

## A new revenue stream: Data Lake as a Service

With the foundation set, epilot’s larger customers came back with a new request. “They were very open, telling us, ‘We don’t want to use epilot dashboards, because our data analysts don’t live here,’” Suresh says. “They live in Power BI and Qlik.”

These customers wanted to analyze epilot data alongside ERP data from systems like SAP, in their own warehouses and reporting tools. Previously, that meant exporting CSVs and building their own pipelines to keep the data fresh. But with the new per-tenant setup on ClickHouse, epilot could give them a governed, direct connection to their own data.

Customers now connect Power BI through ClickHouse’s [native integration](https://clickhouse.com/docs/integrations/powerbi) and Qlik through its ODBC driver, and the credentials slot into their existing IT access controls. Today, data loads that used to take more than 30 minutes take under three minutes.

epilot packaged this as Data Lake as a Service, a paid add-on for enterprise customers. 

> “This was one of the key things for us to expand as a business. And this product, built on the ClickHouse platform, started generating revenue for us.” — Suresh Sivasankaran, Distinguished Engineer, epilot

## An AI layer for internal teams and customers

Internally, product managers wanted to see how new features were being adopted and to benchmark customer satisfaction. Sales wanted visibility into the pipeline, lost deals, and upsell opportunities. Customer success needed early warning on churn. “Let’s say there are 200 users in a tenant and only 30% are active,” Suresh says. “That’s a red signal for us, and we need to know before the customer gets to the point of escalation.”

To make those teams self-sufficient (and stop routing every question through engineers), epilot built Vigilos, an internal data agent that lets employees ask questions the way they’d ask a colleague. It runs in Slack and on the web, sits on a custom semantic layer built with business context about epilot, and draws on product telemetry plus Zendesk, HubSpot, and Jira data that Airbyte syncs into a separate ClickHouse database. “That made it much easier to get meaningful insights about how different teams are performing,” Suresh says. “Now we don’t have a data team or data analysts setting up central reports. It’s all powered by Vigilos.”

Once Vigilos proved itself internally, epilot brought conversational BI to customers through an agentic intelligence layer called Luna. Customers ask business questions in plain language, and Luna writes and runs the query on ClickHouse, returning a chart along with the reasoning behind it. Because Luna queries the same governed tenant data, with the same row policies, every answer draws only on that customer’s own data.

> “Both agents are exposed to ClickHouse, the same setup that powers epilot’s dashboards and Data Lake. The foundation we built in the first phase gave us an open platform to build AI agents on our own terms, with full ownership of our agents and data and no proprietary lock-in.” — Suresh Sivasankaran, Distinguished Engineer, epilot

## Improving agents with Langfuse

Once the agents were in production, a new need emerged. “In my experience, building agents is the easy part,” Suresh says. “Making them better is the hardest part. You can’t just guess, and you can’t really do anything without seeing what the agents are doing.”

epilot started with LangSmith for agent tracing. But as Suresh says, “the per-user pricing and the experience, given the way we build agents, didn’t really work for us.”

In early 2026, the team switched to [Langfuse](https://langfuse.com/). Around the same time, [ClickHouse announced its acquisition of Langfuse](https://clickhouse.com/blog/clickhouse-acquires-langfuse-open-source-llm-observability). “That was a bonus for us,” he says. “We’d already bet on ClickHouse and it had worked out, and now Langfuse is also part of ClickHouse.”

Every Luna answer is now a [trace](https://langfuse.com/academy/tracing) the team can replay, from prompt to generated SQL to ClickHouse query and chart, with timings at each step. When a customer reports a strange answer or a hallucination, that feedback is attached to the trace as a [score](https://langfuse.com/docs/evaluation/scores/overview), so the team can see where things went wrong. 

> “We aren’t  blind about what’s happening or assume everything’s going fine. Instead we get realistic feedback directly with Langfuse.” — Suresh Sivasankaran, Distinguished Engineer, epilot

That visibility is helping the team fix bugs in production. For example, after a semantic layer update, Luna started hitting errors across multiple tool calls. It recovered, but the experience wasn’t good for users. Filtering traces by error showed that the agent was hallucinating a column name, signaling that the problem was in the semantic model. Each wrong column or missing concept now becomes a semantic layer fix.

Langfuse has also changed how epilot ships updates. The team manages close to 20 agent skills in Langfuse. Whenever a prompt changes or a new model comes out, they run every prompt version against the same [datasets](https://langfuse.com/docs/evaluation/experiments/datasets). “The ones performing best go to production, and the rest stay in staging for further iteration,” Suresh explains.

He stresses that product managers need to work alongside engineers in Langfuse to review traces and improve prompts. “It's really key for all the stakeholders to collaborate and contribute,” he says. “Langfuse was really helpful for getting started with that.”

## Seven workloads and counting

Today, ClickHouse runs seven workloads across epilot, including customer-facing analytics, Data Lake as a Service, conversational BI, agent tracing, product telemetry, internal operations, and, most recently, [ClickHouse Managed Postgres](https://clickhouse.com/cloud/postgres).

On the operational side of its platform, the last of those filled a real need for epilot, they can now move transactional workflow data into Managed Postgres, where teams can filter and search it, with native CDC replicating it to ClickHouse for analytics. The team shipped their first feature built on it a month before Open House Munich, and so far, Suresh says, “It’s working well for us and we’re now adopting it more for other product use cases and internal tools.”

The common thread is one platform, one pipeline pattern, and separate compute for each workload. As Suresh says, “We started with a small idea: how do we make the dashboards load faster? The foundation helped us expand more and more into the ClickHouse ecosystem, and now we’re here with our AI foundation and conversational BI. It’s been going well, and we’re looking forward to seeing all the cool new updates and how we can adopt them.”

---

## Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-cta-3337-get-started-today-sign-up&utm_blogctaid=3337)

---