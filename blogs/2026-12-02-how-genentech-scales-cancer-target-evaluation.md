---
title: "How Genentech scales cancer target evaluation with AI agents and genomic data on ClickHouse Cloud"
date: "2026-12-02T18:44:59.602Z"
author: "ClickHouse"
category: "User stories"
excerpt: "Genentech uses ClickHouse Cloud to power AI agents that query cancer genomics data in seconds, helping scientists discover and evaluate new drug targets."
---

# How Genentech scales cancer target evaluation with AI agents and genomic data on ClickHouse Cloud

## Summary

- Genentech uses ClickHouse Cloud to power gBioPortal, letting AI agents query cancer genomics data in natural language for target discovery and evaluation.
- Fast queries let agents reason interactively over large patient cohorts, pulling ~20,000-gene expression matrices for hundreds to thousands of samples in seconds.
- ClickHouse-backed platforms now serve 1,000+ active users at Genentech, mostly scientists and computational biologists, across a range of research initiatives.

Most new medicines start with a target, usually a gene or protein that plays a role in disease. Making the case for a cancer target means gathering evidence on how often a gene is altered in a given cancer type, which patients carry those alterations, and whether there’s an unmet need a new therapy could address. Much of that evidence lives in genomic and clinical data, spread across large public cohorts and a company’s own research.

[Genentech](https://www.gene.com/), a member of the Roche Group, develops medicines in oncology and other therapeutic areas. Senior scientific software engineer Dylan Domenico and his colleagues in Genentech’s Computational Sciences department have been using [ClickHouse Cloud](https://clickhouse.com/cloud) to develop and scale up the company’s internal target discovery workflows and the AI agents that power them.

At [Open House 2026 in New York](https://clickhouse.com/openhouse/nyc-2026), Dylan shared how Genentech built on the open-source cBioPortal platform and ClickHouse to let scientists explore cancer genomics data with agents, and how that work now feeds into the company’s target evaluation efforts.

## Building on cBioPortal at Genentech

The [cBioPortal for Cancer Genomics](https://www.cbioportal.org/) is an open-source platform that serves multiomics cancer data through visualizations and data aggregations. Originally developed at [Memorial Sloan Kettering Cancer Center](https://www.mskcc.org/), it’s used by universities and companies around the world to host data for cancer research.

![](https://clickhouse.com/uploads/genentech_dec2026_image2_55d5dcf3fe.png)

*An example of cBioPortal’s summary view, from the public instance at cbioportal.org.*

In recent years, the cBioPortal team [moved their analytical workloads from MySQL to ClickHouse](https://clickhouse.com/blog/how-memorial-sloan-kettering-cancer-center-is-using-clickhouse-to-accelerate-cancer-research), resulting in significantly faster response times and better support for large cohort analyses. They later [added conversational AI](https://www.youtube.com/watch?v=-KdOD-YihOQ) with [ClickHouse MCP](https://github.com/ClickHouse/mcp-clickhouse) and [LibreChat](https://www.librechat.ai/).

Genentech runs one of the many cBioPortal deployments worldwide. Internally, it’s called gBioPortal, and it hosts two kinds of data. Public reference cohorts like The Cancer Genome Atlas (TCGA) and MSK-IMPACT provide baseline populations and disease models. Genentech’s own clinical and research data, preclinical screening, and functional studies are harmonized and hosted within the company’s internal infrastructure.

Because so many scientists use their own cBioPortal instances or the public one, the platform is already familiar to many people inside Genentech. “This actually creates a pretty low barrier of entry for scientists internally to be able to interact with a lot of our data and get familiar with some of those cohorts,” Dylan says.

He also highlights cBioPortal’s flexibility, especially now that it runs on ClickHouse. Genentech scientists can bring their own clinical metadata, analytical frameworks, and derived signatures to overlay on the omics data. “And for engineers,” he adds, “the extensibility of the platform really allows us to build tailored solutions both within and on top of it.”

## Bridging genomics with agentic analytics

ClickHouse and cBioPortal have each released Model Context Protocol (MCP) servers ([mcp-clickhouse](https://github.com/clickhouse/mcp-clickhouse) and [cbioportal-mcp](https://github.com/cBioPortal/cbioportal-mcp)), and Genentech has been building its own MCP servers across many internal platforms to connect them directly to agents.

For gBioPortal, MCP does three jobs. It gives models a standard interface for browsing and fetching genomic data and structured clinical metadata. It lets them translate natural-language hypotheses into optimized SQL that runs directly in ClickHouse. And it acts as a security guardrail layer, allowing conversational outputs with internal access control.

Scientists need to test multiple hypotheses across different combinations of data subtypes and iterate quickly as new questions emerge. That requires agents to query and reason over large datasets in real time.

“The speed at which the ClickHouse platform allows agents to analyze data is important. To answer a scientist’s natural-language question, agents need to go back and forth and reason on datasets full of hundreds to thousands of patients,” Dylan says. “To empower scientists to quickly iterate on their hypotheses, agents are building multiple SQL queries in real time and executing them on the fly.” ClickHouse’s performance makes that rapid exploration possible.

He notes that the system relies on ClickHouse’s [columnar indexing](https://clickhouse.com/docs/faq/general/columnar-database), query efficiency, and [parallelization](https://clickhouse.com/docs/concepts/core-concepts/query-parallelism) to handle "the interactive feedback loop that’s needed for these agents to reason and go through the data in a quick way," avoiding the latency they previously experienced when processing datasets with custom-built workflows. That indexing speeds up cohort analytical scans, turning heavy, multi-minute processing into millisecond responses.

## How Genentech scientists work with AI agents

Genentech scientists use AI agents in several ways. The first is complex research Q&A through the conversational agent. Scientists ask questions or test hypotheses (e.g. “What is the prevalence for EGFR mutations in non-smokers across X cohorts?”) to establish a baseline and get to know the data they’re working with.

Agents can also write and execute code and notebooks that process data through standard bioinformatics packages and workflows scientists are familiar with. And they can generate custom statistical figures, intermediate tables, and plots on the fly, “without really a need for a rigid visualization interface to have something pre-built to show,” Dylan says.

To make sure agents reason over the data the way scientists intended, the team uses [Langfuse](https://langfuse.com/), the LLM observability platform [acquired by ClickHouse in 2026](https://clickhouse.com/blog/clickhouse-acquires-langfuse-open-source-llm-observability), to inspect traces. They then translate those traces back to scientists, who can check that the agent’s approach matches their own plan.

At Open House, Dylan demoed one of the computational biology agents many Genentech scientists use today. Running against gBioPortal, the agent was asked which cancer genes (as catalogued in COSMIC and OncoKB) are most frequently mutated in TCGA’s lung adenocarcinoma (LUAD) cohort and what types of mutations they carry. It produced a stacked bar plot of the top 10 genes in less than a minute.

<video autoplay="0" muted="1" loop="0" controls="1">
  <source src="https://clickhouse.com/uploads/genentech_gbioportal_demo_6a835a8b0a.mp4" type="video/mp4" />
</video>

*Genentech’s computational biology agent answering a natural-language query against gBioPortal, ranking the top 10 most frequently mutated cancer genes in TCGA’s lung adenocarcinoma cohort.*

“This is a relatively simple query,” Dylan says, “but it’s a workflow that scientists would run when they’re first trying to interrogate data, and shows how it can very quickly be done by just asking an agent. This also serves as a building block for some of those target discovery workflows that can become more complex as time goes on.”

## ClickHouse-backed agents for target evaluation

Those building blocks feed into a larger target discovery ecosystem that synthesizes evidence to discover relationships, mutations, and clinical outcomes. As Dylan explains, the team’s aim is to take the workflows scientists build on the fly, whether through the conversational agent or by deploying their own skills, and integrate them into that ecosystem.

Genentech maintains an internal agent repository of specialized sub-agents that query datasets across several platforms. Two of them, a clinical agent and a target biology agent, are backed by the gBioPortal MCP, which runs on ClickHouse.

![](https://clickhouse.com/uploads/genentech_gbioportal_agents_clickhouse_1_3651a335d9.png)

*How Genentech’s target evaluation agents connect to gBioPortal, backed by ClickHouse.*

The clinical agent uses gBioPortal’s clinical metadata, reference frequencies, and expression data to stratify cohorts and look for populations of unmet need where there could potentially be a medicine to develop. The target biology agent looks at somatic mutation frequencies and copy number alteration (CNA) rates across cohorts to establish a target’s alteration landscape. “This is really to link a new target to a specific disease,” he says.

The advantage over traditional pipelines is flexibility. “This is very customizable, as opposed to rigid workflows where we have to predefine a very specific number of inputs,” Dylan says. The same agentic workflow can run in parallel across disease types, therapeutic areas, and targets, drilling as deep as the available data allows. The result, he adds, is that “scientists can spend less time developing these individual workflows” and more time “essentially doing post-processing on top of this.”

## Expansion of use cases and real world impact

After seeing what ClickHouse could do for agents, Dylan’s team started integrating it into other internal platforms. One is a clinical cohort building platform that combines pre-computed and on-the-fly calculations to produce analyses that would normally take a scientist some time to develop in a notebook.

In one example, an agent backed by ClickHouse uses a natural-language query to split a breast cancer cohort into two subtypes in real time, ER+/HR+ and triple-negative breast cancer (TNBC). “The ClickHouse platform pulls full expression matrices, with scores for roughly 20,000 coding genes per sample, for hundreds to thousands of samples in seconds,” says Dylan. It then runs differential expression analysis to find which targets are up- or down-regulated between the two subtypes.

Over the past year, Genentech’s platforms that are partially or fully backed by ClickHouse have grown to more than 1,000 active users. “These are mainly scientists and computational biologists who have commented on how it’s improved their daily work, such as streamlining insight-generation processes,” Dylan says.

As Dylan notes, the team can also encapsulate its workflows into routine coded skills, which can then be applied to larger agentic workflows that run across multiple spaces and targets.

---

## Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-cta-3240-get-started-today-sign-up&utm_blogctaid=3240)

---