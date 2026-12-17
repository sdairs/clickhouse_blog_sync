---
title: "Announcing Observability Apps in beta: build around the way your team works"
date: "2026-12-16T17:37:29.369Z"
author: "Alex Fedotyev"
category: "Product"
excerpt: "Observability Apps is now in beta, letting teams build custom investigations over live telemetry and business data, then inspect, refine, share, and manage those applications as code."
---

# Announcing Observability Apps in beta: build around the way your team works

Following [last month's beta launch of ClickHouse Observability](https://clickhouse.com/blog/announcing-clickhouse-observability), our fully managed observability offering, we're bringing **Observability Apps out of private preview and into beta**.

Apps lets you build rich, interactive observability experiences around the way your team works. Describe the workflow you need, and Apps creates an application over live data, with custom visualizations, controls, and connected views. Powered by SQL, these applications can combine telemetry with business context to help you investigate failures and understand their impact.

> Try it yourself: sign up for [ClickHouse Observability](https://clickhouse.com/observability), send some data, and start building the observability experience you’ve always wanted. Our [documentation](https://clickhouse.com/docs/clickstack/observability/features/apps/overview) walks you through getting started.

<iframe width="768" height="432" src="https://www.youtube.com/embed/t9su9WEJn-0?si=Ecm2D5BQsJrpFa9H" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Don't be limited by a vendor's roadmap {#dont_be_limited_by_a_vendors_roadmap}

We don't think a vendor can anticipate every observability workflow. Conversely, most users can't be expected to build an entire product themselves, nor should they want to. We think established core workflows, shaped by careful product design and experience with the most common tasks, [still have considerable value](https://clickhouse.com/blog/vibe-coding-whats-the-point-of-software).

In an agentic world, we believe our role is to [provide well-designed core workflows](https://clickhouse.com/blog/is-it-over-for-generic-observability-uis), investigation APIs, and reusable components, while making it easy for users to extend and customize the experience.

Apps aim to do this: teams can build on these foundations, benefiting from our investment in reliable common operations while creating workflows around their own systems and questions.

Consider a feature flag rollout. An engineer needs to understand what changed, which services show a regression, and which errors explain it. Assembling dashboards for rollout activity, service health, and errors is possible, but keeping the flag, comparison groups, and time window aligned across those views takes work. A vendor-built workflow may never quite match how your team evaluates a rollout.

With Apps, the flag becomes the starting point:

> "Show our feature flags and when they changed. Compare request rates, errors, and latency between enabled and disabled traffic, then let me explore the services and traces behind any regression."

Selecting a flag reveals its history and performance comparisons. Selecting a service filters the charts and error details together, preserving context as the engineer drills into logs and traces.

[Interactive demo](https://capture.navattic.com/cmxj2w608001v09k20brqgg5a)

Your team controls how the investigation fits together and can adapt it as questions change, without waiting for a roadmap decision.

## Bring business context into the investigation for true understanding {#bring_business_context_into_the_investigation_for_true_understanding}

ClickHouse is a full analytical database, so the same database holding telemetry can also hold customer profiles, transactions, and other business data. ClickHouse SQL lets Apps join these datasets directly, connecting technical failures to business impact without requiring the agent to try and stitch together results from separate stores each with their own query languages and scaling requirements.

Our checkout health application shows what this enables:

> "Build a checkout health application for support and technical support. Show where customers encounter failures, join their profiles to understand their history and tier, and help the team decide who to contact and why. Let users investigate recurring problems down to the underlying traces and logs."

The app opens with checkout success rates and a funnel showing drop-offs and failures. Selecting a stage reveals affected customers, including repeated failures alongside membership tier and purchasing history. Support can distinguish unsuccessful checkouts from undelivered confirmations and review suggested discounts and outreach messages.

Technical support can follow those problems into a breakdown by pod, version, or dependency, then inspect the underlying traces and logs.

[Interactive demo](https://capture.navattic.com/cmxhrsdqy006g08jp1t50bffn)

Both teams work from the same evidence, with the business context to decide who needs attention and the technical detail to investigate why.

> “When we started using ClickStack, before that we were just building dashboards. It was difficult to find the data we wanted to show, and creating dashboards made it very hard to build the drill-down we needed. If you’re searching for a problem, you can show a graph just fine, but digging into what the problem actually is has always been the challenge. That’s where I see apps being really powerful. You can create a nice-looking dashboard, but you can also build the drill-down and analytics part. One of our colleagues tried building this in our previous tool with several dashboards and never got it to work. When he tried it as an app, it just worked in several minutes, with full drill-down. He got more insight than he’d ever had before, because it worked out of the box, and that was really powerful for us.”
>
> — Terje Torkelsen

## Turn investigations into applications {#turn_investigations_into_applications}

An application can also be the output of an investigation. Once an agent has explored a problem, it has context about the relevant data, comparisons, and queries. Through MCP, you can ask it to use that context to build an App your colleagues can explore.

For example, after investigating a checkout regression:

> "Turn this investigation into an app. Show the affected services, compare their behavior before and after the rollout, and let my team explore the requests supporting your findings."

Colleagues can change the time range, examine another service, or follow the evidence into individual traces. That gives them a way to test the findings and pursue questions the original investigation didn't cover.

This reflects our agentic, MCP-first approach: capabilities available in the UI are always exposed through MCP, giving agents access to the same functionality through a consistent API.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/Observability_Apps_from_investigation_to_app_hd_6acb60e146.mp4" type="video/mp4" />
</video>

An app might serve a single incident or become a tool the team returns to whenever it evaluates a rollout.

## Inspect, iterate, and version your applications {#inspect_iterate_and_version_your_applications}

We like to think of generated applications as a starting point from which you can iterate. You can inspect the code and SQL, check the results against your own data, and, perhaps more importantly, ask the agent to refine the analysis or interactions.

Apps can use the same APIs that power MCP and other parts of the ClickStack UI, reusing established query logic for common investigation tasks. That gives you a familiar foundation while retaining the flexibility to build custom visualizations and interactions.

[Interactive demo](https://capture.navattic.com/cmxj33zco000408jp6x1dah7v)

Version history also lets you revisit and restore earlier versions when a change doesn't work as intended, then iterate again from that point. This means you can evolve an application as an investigation develops, or provide templates that colleagues can fork and customize, while keeping a familiar version to return to.

## Manage Apps as code {#manage_apps_as_code}

As an application becomes something your team relies on, you may want to manage it through the same processes as your other code. Since releasing as private preview, we’ve added the ability for users to export an App's code, make changes outside the UI, and re-import it. You can also manage Apps through Terraform.

For example, you could build and refine the checkout health app in development, keep its source in Git, and review changes through pull requests. Terraform then lets you promote the application through staging and into production, following the same workflow as your other infrastructure and code.

![](https://clickhouse.com/uploads/observability_apps_dec2026_image3_0c829004cf.png)

This also gives teams a way to build and distribute a library of application templates. A business could provide starting points for common investigations, with queries and business definitions already reviewed, which users can then fork and adapt to their own needs. Each team can customize the experience while starting from work the organization has already invested in.

## Handling access and execution {#handling_access_and_execution}

Giving teams the freedom to generate applications also means setting clear boundaries around what those applications can do. Each App runs in a sandboxed browser iframe. Actions such as querying data or opening a trace go through ClickStack, which validates the request before carrying it out.

Queries are read-only and run with the viewing user's database permissions. Sharing an App doesn't grant someone its creator's access: colleagues can query only the data their own permissions allow. We describe these execution boundaries in more detail in our [original Apps announcement](https://clickhouse.com/blog/observability-ui-is-dead-whats-next#giving-generated-apps-freedom-within-boundaries).

Access to Apps currently distinguishes between viewing and creating or editing applications. More granular controls over who can access individual Apps are planned for general availability.

## What's next {#whats_next}

As we work toward general availability, we're focusing on more granular access controls for individual Apps and tighter integration with the rest of ClickStack. That includes paths from alerts into applications, alongside more opportunities to reuse our panels and visualization components.

We're also exploring how Apps and dashboards should work together: when each is the right starting point, whether Apps should appear within dashboards, and which dashboard components would be useful inside Apps. These are open design questions, and we'd like beta users to help shape the answers through the workflows they build and the gaps they encounter.

## Tips for building your first App {#tips_for_building_your_first_app}

Getting used to Apps can take a little while, especially when you're used to working within a fixed set of screens. If you're unsure where to start, there are a few suggested prompts beneath the main prompt bar. Select **Apps guide & ideas,** and it will build a personalized guide application based on your available data, with suggestions for Apps your team could use in the form of reusable prompts.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/observability_apps_dec2026_image4_5d51672ff1.mp4" type="video/mp4" />
</video>

We've found that a little more detail in your prompt goes a long way. Describe who will use the application, the questions they need to answer, and what they should be able to explore. Useful comparisons, filters, and what happens when someone selects a service or error are all worth including.

You don't have to work all of that out upfront. We've also added a lightweight plan mode: start with a shorter prompt, and it will help expand your idea into something you can review and edit before building.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/Lightweight_plan_mode_hd_6c4397098f.mp4" type="video/mp4" />
</video>

As ever, treat the first App as a starting point. Try it on your data, inspect the queries and results, and request changes as you discover what works. You can keep refining it through conversation and return to an earlier version whenever you need to.

## Have some fun with it {#have_some_fun_with_it}

There's also room to have a little fun while building the observability experience you've always wanted. We've included a few experiments below, from a Mario-inspired App to a snowy scene and a Spotify Wrapped-style view of our data. They show some of the flexibility of Apps and might give you a few ideas of your own.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/observability_apps_dec2026_image5_199279a1eb.mp4" type="video/mp4" />
</video>

Try [ClickHouse Observability](https://clickhouse.com/observability), send some data, and see what you can build. Our [documentation](https://clickhouse.com/docs/clickstack/observability/features/apps/overview) will help you get started.

---

## Get started today

Interested in seeing how ClickHouse works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?intent=o11y&loc=blog-cta-3426-get-started-today-sign-up&utm_blogctaid=3426)

---