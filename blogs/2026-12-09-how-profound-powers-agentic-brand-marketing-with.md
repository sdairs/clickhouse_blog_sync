---
title: "How Profound powers agentic brand marketing with ClickHouse Cloud"
date: "2026-12-09T16:44:49.737Z"
author: "ClickHouse"
category: "User stories"
excerpt: "Profound rebuilt Prompt Volumes on ClickHouse Cloud’s full-text search, returning any keyword in under a second, cutting pre-processing from 24 hours to six, and saving mid-six-figures a year."
---

# How Profound powers agentic brand marketing with ClickHouse Cloud

## Summary

- Profound rebuilt Prompt Volumes, one of its core features, with ClickHouse Cloud's full-text search, replacing a pre-computed pipeline with on-the-fly queries.
- Full-text search reduced P50 latency on on-the-fly queries by up to 99% and removed the old system's three-token keyword limit, returning any keyword in under a second.
- The move cut pre-processing time from 24 hours to six and delivered mid-six-figures in annualized savings.

Shopping behavior has shifted wildly in the last few years. Today, 6 in 10 Americans rely on AI when making purchasing decisions, with [$750 billion expected to flow through AI-powered search by 2028](https://www.mckinsey.com.br/capabilities/growth-marketing-and-sales/our-insights/new-front-door-to-the-internet-winning-in-the-age-of-ai-search). As hundreds of millions of people use Answer Engines to research products and brands, the question of how companies show up has become its own discipline.

[Profound](https://www.tryprofound.com/) is the fastest-growing AI marketing platform used by 20% of the Fortune 500. It is the workbench where marketers research, write, report, and collaborate with their AI Marketer to ensure their brand is chosen by Answer Engines.



[Watch on YouTube](https://youtube.com/watch?v=7mpcHp94J1s)

One of Profound's core data products that feeds their AI Marketer is [Prompt Volumes](https://www.tryprofound.com/features/prompt-volumes), which uncovers the keywords and topics showing up in AI conversations. It sits on a corpus of roughly 1.3 billion real user conversations, giving marketing teams directional insight into the questions their audience is putting to AI, so they can prioritize content where it stands to drive the most visibility.

> "Profound is powering the agentic marketing era. We're your partner for the biggest marketing opportunity in history, and we're powered by ClickHouse." - Dimas Torres Llorca, Member of Technical Staff, Profound

We caught up with Dimas Torres Llorca, Member of Technical Staff, and Siddharth Chandrappa, Data Scientist, to learn how they rebuilt Prompt Volumes using ClickHouse Cloud's [full-text search](https://clickhouse.com/docs/engines/table-engines/mergetree-family/textindexes), replacing an unsustainable, pre-computed pipeline that took 24 hours to refresh with one that calculates results on the fly in under a second at a fraction of the cost.

## Limits with previous cloud data warehouse to pre-compute everything

Founded in 2024 and already serving 20% of the Fortune 500, Profound prides itself on delivering a best in class product experience. The team was dedicated to finding a solution to hold over a billion user conversations inside Prompt Volumes while growing it 50% quarter-on-quarter.

"It's a fundamentally different analytics problem than anything that came before it," Dimas says. "Data is massive, the queries are unpredictable, and the users, which increasingly are AI marketing agents running autonomously, do not wait. Every second of latency and every dollar of pre-processing overhead compounds at scale. The business simply couldn't grow if the infrastructure couldn't keep up."

Part of what makes the data hard is the nature of the conversations themselves. Unlike a traditional search query, where someone types "best running shoes" and gets a filtered result set, people tend to be more specific and personal with LLMs. They might ask, "What are the best running shoes for my honeymoon with my partner when we go to Greece and want to go hiking through the mountains?" The breadth of those conversations, and the breadth of content needed to answer them, is far larger than it was under traditional search. The data itself is also messy, with phrasing, language, and spelling varying widely across prompts.

To serve keyword trends over time and across demographic dimensions, Profound originally pre-computed every possible combination upfront. As Siddharth explains, that meant calculating match metrics for hundreds of millions of keyword permutations, sliced by time and audience, across the full corpus of conversations. For a prompt like "buy car insurance," the system had to determine for each conversation whether the words appeared together as an exact match, appeared but not contiguously as a phrase match, or didn't qualify at all.

The team built a multi-step distributed compute framework to handle the algorithmic and memory load, but it came with major technical challenges. Pre-processing cost with their previous cloud data warehouse was expensive and was still only viable for queries up to three tokens; anything longer (e.g. "best running shoes for X") couldn't be supported as the combinatorial cost was too high. As AI agents began using the platform at scale, query volume grew exponentially, making the batch model structurally unworkable. Anything not pre-computed fell back to an on-the-fly query that scanned every prompt for the candidate keyword, taking up to 2.5 minutes to return.

At its core, the old approach required knowing the questions in advance. But Profound's users don't work that way, and neither do the agents they deploy. "We knew we needed a more efficient way to calculate these metrics on the fly," Siddharth says.

## Rebuilding Prompt Volumes with full-text search

[ClickHouse Cloud](https://clickhouse.com/cloud) already powered much of the Profound platform. "We did a great deal of benchmarking across a lot of different solutions," Dimas says. "ClickHouse was always the most performant when it came to serving fast, reliable, aggregated data for our consumers."

When [ClickHouse released full-text search](https://clickhouse.com/blog/full-text-search-ga-release), it offered a way to solve the Prompt Volumes problem without adding another system. It builds an inverted index that maps each token to the rows containing it, so instead of scanning every value, ClickHouse can jump straight to the matching rows. Tokenization happens when data is inserted, and the same tokenization is applied to the search string at query time.

> "Full-text search in ClickHouse allowed us to go beyond the limitations of our pre-computed pipeline, diving deeper into the conversations users are having and the insights they're garnering with LLMs." - Dimas Torres Llorca, Member of Technical Staff, Profound

Under the old approach, any keyword that hadn't been pre-computed triggered a full scan of every prompt for that candidate, followed by cohorting, projection, and aggregation. With full-text search, what used to take minutes now happens in under a second. Because results no longer depend on what was prepared ahead of time, "any keyword search, even ones that were never run before in the pre-computation process, returns almost instantly," Dimas says.

Dimas and Siddharth shared some benchmarks showing Prompt Volumes before and after full-text search. It cut P50 latency on on-the-fly queries by 89.98% for two-token keywords and 99.01% for keywords of four tokens or more, with the improvement growing as keywords get longer. Pre-processing time itself dropped 70%, from around 24 hours to six, freeing the data science team to iterate faster.

Now with ClickHouse, the three-token ceiling is gone. Customers are free to search up to seven keywords at once, and longer conversations are no longer truncated, so results reflect the full depth of the data. All told, Profound is seeing mid-six-figures in annualized savings, with compounding returns as the system scales. As Dimas puts it simply, "The results speak for themselves."

## Powering the agentic marketing era

For Profound's business, the impact of full-text search shows up in how the team sells the product and is a perfect example of the team's ethos of being best in class. Because Prompt Volumes once could only return pre-computed keywords quickly, prospects would have to sometimes wait minutes for the on-the-fly query. "Now I'm hearing from salespeople that with sub-second results, they can quickly iterate on the tool and highlight the power of Prompt Volumes, without worrying about latency," Dimas says.

That responsiveness feeds back into their AI Marketer. Marketers now have a teammate that understands instantly how they show up in AI responses, finds the gaps, generates content against them, and measures the results. A single agent querying Prompt Volumes might run against thousands of keywords, intents, and audience segments at once. With full-text search, every query and every agent loop runs against the full depth of the data instantly, computed on demand rather than prepared in advance.

Having now established itself as the fastest-growing AI marketing platform, with an analytics wedge into many of the world's largest companies, Dimas says Profound's next step is to double down on the data quality feeding their AI Marketer. "As the scale of queries hitting the Profound platform increases exponentially," he says, "we need something that can support the back end with that growth, and ClickHouse's full-text search lets us do exactly that."

*See why fast-growing, AI-native companies like Profound choose ClickHouse for real-time analytics at massive scale. [Try ClickHouse Cloud free for 30 days](https://clickhouse.com/cloud).*

---

## Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?loc=blog-cta-3330-get-started-today-sign-up&utm_blogctaid=3330)

---