---
title: "ClickHouse announcements at AWS re:Invent 2026"
date: "2026-12-01T02:55:49.787Z"
author: "Alex Francoeur and Aditya Chidurala"
category: "Product"
excerpt: "At AWS re:Invent 2026, ClickHouse announces GA support for Amazon S3 Tables in ClickHouse Cloud, native Langfuse tracing for Strands Box, and private previews of Schema Advisor, cross-region replication, and outbound AWS PrivateLink connections."
---

# ClickHouse announcements at AWS re:Invent 2026

AWS re:Invent is here, and this year ClickHouse is showing up with more to talk about than ever. Last week we [expanded our Strategic Collaboration Agreement with AWS](https://clickhouse.com/blog/clickhouse-expands-aws-strategic-collaboration-scale-unified-enterprise-ai-data-stack): a five-year, $1.5 billion-plus agreement to help enterprises build, observe and secure AI applications on Amazon Web Services (AWS), with deeper integrations across Amazon Bedrock, AgentCore and Amazon Quick. This week, we're backing that agreement up with a number of announcements.

Here's everything we're announcing during the week of re:Invent, from co-innovation with AWS to the open data lake to the ecosystem around it. If you're in Las Vegas, come find us at Booth #706.

## Co-innovation with AWS


### ClickHouse joins the AWS Semantic Layer Partner Cohort

AWS has selected ClickHouse as a launch partners in its Semantic Layer Partner Cohort, a program built around a common reason agents stall before production: nothing tells them what the business means by its terms, which sources to trust, or which rules apply. ClickHouse joins as an ISV partner, bringing real-time analytics with a semantic layer that agents can query in seconds.


### Langfuse integrates natively with AWS Strands Box

Langfuse already traces agents built with[ Strands Agents](https://langfuse.com/integrations/frameworks/strands-agents) and agents running on[ Amazon Bedrock AgentCore](https://langfuse.com/integrations/frameworks/amazon-agentcore). Now Strands Box ships with a native Langfuse telemetry target too. Add a few lines to `box.toml` and Box forwards your agent's OpenTelemetry traces to Langfuse, on your machine or on Amazon Bedrock AgentCore Runtime. The Langfuse credentials stay with Box, outside the agent process, so the agent never holds them. Every model call, tool call, and token count shows up in Langfuse, ready for evaluation and monitoring. If you're at re:Invent, two sessions go deeper: the [AIM278-S](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM278-S%20) breakout on open source agent observability with AgentCore and Langfuse, and the AWS-run [OPN304-R](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=OPN304-R) hands-on workshop on Strands, OpenTelemetry and Langfuse.

Get started with the [Strands Box integration docs](https://langfuse.com/integrations/frameworks/strands-box).

![RIV blog 02-langfuse-strands-box.png](https://clickhouse.com/uploads/RIV_blog_02_langfuse_strands_box_37642326e7.png)

### Data for Good Work: a ClickHouse, AWS and Langfuse hackathon

We're launching Data for Good Work, a five-week online hackathon running from Jan 4 to Feb 5, 2027. The challenge is to build something that solves a real problem for people outside the tech industry: health, education, climate, food, public services, and more. Every project uses ClickHouse for real-time data, AWS to run it, and Langfuse to trace and evaluate its AI, with any LLM. Approved builders get AWS credits. The best project in each region (NAMER, LATAM, EMEA and APAC) wins a trip to its nearest AWS Summit to demo at the ClickHouse booth, and there are cash prizes and bonus prizes for Postgres, LibreChat and ClickStack too. Applications open Dec 1, so if you're at re:Invent, come find us.

Apply on the[ Data for Good Work event page.](https://cerebralvalley.ai/e/goodwork-hackathon)


## ClickHouse on the open data lake


### Amazon S3 Tables support: generally available

Support for Amazon S3 Tables is now generally available in ClickHouse Cloud, and AWS Glue Data Catalog support is available in open source ClickHouse. Through the DataLakeCatalog engine, ClickHouse can query Apache Iceberg tables registered in Glue and read from and write to Amazon S3 Tables using standard ClickHouse SQL.

Teams can keep Glue as their central catalog and S3 as the source of truth, while using ClickHouse to prepare curated datasets for dashboards, downstream services, and AI applications. Because those datasets remain in Apache Iceberg, other compatible tools can continue to work with them. 

We published a joint blog with AWS on [bringing high-performance analytics to your lakehouse with ClickHouse and Amazon S3 Tables](https://aws.amazon.com/blogs/storage/bring-high-performance-analytics-to-your-lakehouse-with-clickhouse-and-amazon-s3-tables/). To get started, see the [DataLakeCatalog engine docs](https://clickhouse.com/docs/engines/database-engines/datalakecatalog) and the [Glue catalog guide](https://clickhouse.com/docs/use-cases/data-lake/glue-catalog).

![RIV blog 03-amazon-s3-tables-aws-glue.png](https://clickhouse.com/uploads/RIV_blog_03_amazon_s3_tables_aws_glue_17673490f0.png)

*ClickHouse reads and writes Iceberg data through S3 Tables and queries Glue-cataloged data in S3.*


### ClickPipes Iceberg CDC

Reading the lake in place is half the story. Many of our customers keep all of their data in the data lake and accelerate some of it for real-time and agentic needs. Soon we'll open early access to continuous change data capture from Iceberg tables cataloged in AWS Glue and Amazon S3 Tables. The same ClickPipes experience you know and love, with no pipelines to build or babysit. As Iceberg tables change, ClickHouse stays current automatically.

![RIV blog 04-clickpipes-iceberg-cdc.png](https://clickhouse.com/uploads/RIV_blog_04_clickpipes_iceberg_cdc_aa74e81d27.png)

## Built on AWS


### Schema Advisor: private preview

Getting your schema right is one of the highest-leverage things you can do in ClickHouse, and one of the scariest to get wrong. Schema Advisor, now in private preview in ClickHouse Cloud, takes you from a recommendation to an impact analysis that replays your real queries in a sandbox, to a zero-downtime deployment into production. Under the hood, every model call goes through managed inference built on Amazon Bedrock, which gives us a choice of leading foundation models in one managed service and keeps everything within AWS's enterprise security controls.

To learn more, check out our [blog post](https://clickhouse.com/blog/how-we-built-an-ai-agent-you-can-trust-with-your-production-tables) and [documentation](https://clickhouse.com/docs/products/cloud/features/ai-ml/schema-advisor).

[See how to request access to the Schema Advisor private preview in the ClickHouse Cloud console.](https://clickhouse.com/docs/products/cloud/features/self-service-previews) 

![RIV blog 05-schema-advisor.png](https://clickhouse.com/uploads/RIV_blog_05_schema_advisor_96f8d9e29d.png)

### Cross-region replication on AWS: private preview

Cross-region replication is now in private preview, replicating ClickHouse Cloud data across AWS regions in real time for tighter recovery point and recovery time objectives. It answers the business continuity and disaster recovery ask we hear most from enterprise teams, without customers building their own complex replication pipelines. 

Join the private preview [waitlist](https://clickhouse.com/cloud/cross-region-waitlist) 


### Secure outbound connections for AWS: private preview

ClickHouse Cloud services can now connect privately to resources in your AWS VPC over AWS PrivateLink, without traffic going over the public internet. Combined with existing inbound PrivateLink support, both directions of traffic between ClickHouse Cloud and your VPC can stay private. Available in private preview through support.

## Growing the ecosystem

### ClickHouse comes to dbt Platform: public beta

First-party ClickHouse support in dbt Platform, dbt Labs' managed platform, is now in public beta. It's built on the new v2 adapter and the [ClickHouse ADBC driver](https://clickhouse.com/blog/introducing-the-clickhouse-adbc-driver), so teams build and run dbt transformations against ClickHouse Cloud without managing the adapter themselves. The largest transformation community in data gets a supported, first-party path to ClickHouse.

Get started with the [dbt integration docs](https://clickhouse.com/docs/integrations/connectors/data-ingestion/etl-tools/dbt/dbt-core-v2-fusion-and-platform).

![RIV blog 06-dbt-platform.png](https://clickhouse.com/uploads/RIV_blog_06_dbt_platform_5c7cccc23a.png)

## The platform behind it all

These announcements build on the platform expansion we [launched on November 9](https://clickhouse.com/blog/announcing-clickhouse-platform-largest-expansion), all of it running on AWS and ready for demos at our booth.



* **[ClickHouse Observability](https://clickhouse.com/blog/announcing-clickhouse-observability)**, now in beta: agent-native observability built on ClickStack. Send OpenTelemetry data to a managed endpoint and ClickHouse handles the rest, with an MCP server built for agents.
* **[Managed Postgres](https://clickhouse.com/blog/managed-postgres-ga-xata-acquisition)**, generally available on AWS: NVMe-backed Postgres natively connected to ClickHouse, with instant branching on the way through the Xata acquisition.
* **[ClickHouse Security](https://clickhouse.com/blog/introducing-clickhouse-security-agentic-siem)**, in preview: the agentic SIEM built on RunReveal, running on your own ClickHouse Cloud service.
* **AI engineering with Langfuse**: the [AI Gateway](https://clickhouse.com/blog/langfuse-ai-gateway), in beta, is one open-source entry point for your AI model traffic, with every call logged as a full trace and [Amazon Bedrock](https://langfuse.com/docs/gateway/get-started/admin-setup#add-provider-connections) support. And new [Langfuse Topics](https://langfuse.com/blog/introducing-topics), in beta, automatically clusters agent traces into named topics by built-in facets to surface how your agents are used and recurring issues in production AI applications.

Together with this week's announcements, the story is one platform: the data, the agents' context, the traces, and the open data lake underneath, built with AWS.

Customers are already expanding how they use ClickHouse Cloud on AWS. “At Sony LIV, faster visibility translates directly into a better viewer experience and improved platform reliability. ClickHouse has become a foundational layer in our real-time analytics and observability modernization journey,” said Vaibhav Gupta, VP of Platform Engineering at Sony LIV. “With ClickHouse’s expanded collaboration with AWS, we are looking forward to further innovation leveraging AWS services and integrated support for our next generation of large-scale OTT streaming operations.”

## See us at re:Invent

If you're in Las Vegas this week, come say hi at Booth #706. We're running demos across real-time analytics, transactional apps, data warehousing, observability, security, and AI engineering all week, and the team behind every one of these announcements will be there.

A few sessions worth your time:



* [AIM278-S](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=AIM278-S%20): Tuesday, Dec 1, 3:00 to 4:00 PM, MGM Grand. Open source agent observability and evals with AgentCore and Langfuse. 
* [OPN304-R](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog?search=OPN304-R): Observability for AI agents: Strands, OpenTelemetry, and Langfuse. AWS-run hands-on workshop.

Outside the sessions, join Morning Traces, a relaxed 5km Langfuse community run on Thursday, Dec 3, at 7:30 AM from the Campanile Tower fountain at The Venetian ([register on Luma](https://luma.com/fjoz7ymk)). The full Langfuse schedule is at[ langfuse.com/reinvent](https://langfuse.com/reinvent).

Not at re:Invent? Everything above is live or opening for sign-up this week. [Get started with ClickHouse Cloud](https://clickhouse.com/cloud) and try it with $300 in free credits.

Building agents on AWS? Start improving them with Langfuse for free and get the Langfuse guides at[ langfuse.com/reinvent](https://langfuse.com/reinvent).