---
title: "Is the observability UI dead? A conversation with Kelsey Hightower"
date: "2026-12-14T16:54:22.765Z"
author: "Tyler Hannan"
category: "Product"
excerpt: "Kelsey Hightower joins ClickHouse to discuss AI, interactive investigations, context for on-call engineers, and what comes next for observability."
---

# Is the observability UI dead? A conversation with Kelsey Hightower

<style>
div.w-full + p,
span.relative + p {
  text-align: center;
  font-style: italic;
}

/* Preserve native Strapi video covers if image optimization fails. */
video:has(source[src*="kelsey_observability_"]) {
  aspect-ratio: 16 / 9;
  background-position: center;
  background-size: cover;
  background-repeat: no-repeat;
}
video:has(source[src*="kelsey_observability_01_interactive_investigations_a64f60b1e1.mp4"]) {
  background-image: url("/uploads/kelsey_observability_01_poster_1a6a0727fe.jpg");
}
video:has(source[src*="kelsey_observability_02_context_for_humans_and_agents_750a89f595.mp4"]) {
  background-image: url("/uploads/kelsey_observability_02_poster_5901bcecd9.jpg");
}
video:has(source[src*="kelsey_observability_03_recovery_and_lasting_fixes_c63d94e7e3.mp4"]) {
  background-image: url("/uploads/kelsey_observability_03_poster_aa221348d0.jpg");
}
video:has(source[src*="kelsey_observability_04_dashboard_sprawl_b3ee80a48c.mp4"]) {
  background-image: url("/uploads/kelsey_observability_04_poster_e21f3eef23.jpg");
}
video:has(source[src*="kelsey_observability_05_rethinking_alerting_549a3fc2e2.mp4"]) {
  background-image: url("/uploads/kelsey_observability_05_poster_70abd9a13c.jpg");
}
</style>

In November, we introduced ClickHouse Observability Apps and shared [a few thoughts on where observability UIs might be heading](https://clickhouse.com/blog/observability-ui-is-dead-whats-next).

Mike Shi, head of observability at ClickHouse, and I borrowed a little of Kelsey Hightower's retirement to talk it through in our November 16 webinar. Kelsey introduces himself as "retired but not tired," and brought energy to a subject that's clearly still close to his heart.

Given his role in helping so many people understand and adopt Kubernetes, I was particularly keen to hear what he made of AI's impact on another area he knows well: understanding what's happening in production. It was a fun conversation, with demos, some excellent audience questions, and plenty of reminders that we've been trying to make life easier for the person on call for a very long time.

I’ve pulled out five moments that stuck with me, with clips if you'd like to hear Kelsey's take in his own words.

<div class="toc-ignore rounded-lg bg-white/10 p-4" data-galaxy-component="blogCta"><h3 class="mb-2.5">Join us Wednesday, December 16th at 10am PT / 1pm ET for a live demo of ClickHouse Observability Apps.</h3><p>Send us your observability wish list, and we’ll turn a selection of your ideas into working apps, with custom charts, filters, and drill-downs, built live from a prompt.</p><a class="btn-primary mt-6 w-full" href="https://clickhouse.com/company/events/202612-AMER-Observability-Apps">Register and send us your holiday wish →</a></div>

## Giving an investigation a story {#giving-an-investigation-a-story}

Watching Mike demonstrate an app built around a checkout service, using [ClickHouse Observability Apps](https://clickhouse.com/observability), Kelsey was reminded of what notebooks brought to the data community. The data already has a story to tell, with events happening at particular times and affecting real people, but a single graph can leave you with quite a lot of that story to work out yourself.

In the demo, the app connected service health with business impact and the traces behind individual requests.

> **"These apps give people the canvas in which to storyboard and tell stories."**
> 
> [Kelsey Hightower, 45:23](https://www.youtube.com/watch?v=fJIthryzRu4&t=2723s)

"These stories are interactive," he said. Someone joining an incident could pick up the investigation, follow the evidence, and contribute their own findings. This is a useful way to think about what we're trying to build with Apps, with collaboration between agents and humans; one of the problems our users continue to raise.

<video autoplay="0" muted="0" loop="0" controls="1">
  <source src="https://clickhouse.com/uploads/kelsey_observability_01_interactive_investigations_a64f60b1e1.mp4" type="video/mp4" />
</video>

*Watch Kelsey on interactive investigations.*

## Your colleagues would appreciate that context too {#your-colleagues-would-appreciate-that-context-too}

Earlier, Mike had shown an agent investigating payment errors and proposing a fix in the codebase.

That led to a discussion about the context engineers still need to provide for effective investigations, from service names and repository links to the code changes associated with a log or trace. Kelsey's advice to anyone thinking they could leave this work until they adopted agents was to replace "agent" with "human" and consider their colleague's next on-call shift.

> **"I still think all of this is worth doing for the natural intelligence that works with you every day."**
> 
> [Kelsey Hightower, 37:29](https://www.youtube.com/watch?v=fJIthryzRu4&t=2249s)

I liked this point because it gives teams something useful to work on now, with benefits they can see before an agent ever gets involved.

<video autoplay="0" muted="0" loop="0" controls="1">
  <source src="https://clickhouse.com/uploads/kelsey_observability_02_context_for_humans_and_agents_750a89f595.mp4" type="video/mp4" />
</video>

*Watch Kelsey on context for humans and agents.*

## Fixing the thing that keeps breaking {#fixing-the-thing-that-keeps-breaking}

Kelsey also brought a little historical perspective to the conversation about self-healing systems. A database replica catching up after falling behind is already doing a form of recovery, and we've been building this kind of behavior into software for years.

He remembered the days of accumulating shell scripts that worked around problems without improving the software underneath. It's an easy habit to carry into a world of agents, where we can get increasingly good at handling the same failure over and over.

> **"Just make sure the same problem doesn't occur twice in the same way."**
> 
> [Kelsey Hightower, 40:03](https://www.youtube.com/watch?v=fJIthryzRu4&t=2403s)

For anyone staring at a long list of possible improvements, the problem that woke you up last night is probably a reasonable place to start.

<video autoplay="0" muted="0" loop="0" controls="1">
  <source src="https://clickhouse.com/uploads/kelsey_observability_03_recovery_and_lasting_fixes_c63d94e7e3.mp4" type="video/mp4" />
</video>

*Watch Kelsey on recovery and lasting fixes.*

## Please don't give us another pile of dashboards {#please-dont-give-us-another-pile-of-dashboards}

One audience question got straight to a concern we share: if creating an interface becomes easy, are we heading for hundreds of generated dashboards that nobody looks at?

> **"If no one's looking for existing information or stories or dashboards, then those things just become noise."**
> 
> [Kelsey Hightower, 53:06](https://www.youtube.com/watch?v=fJIthryzRu4&t=3186s)

Most teams already have useful incident knowledge scattered across notes, tickets, and documents that nobody can find when they need them, so we have some experience of how this goes.

He was happy with a temporary view that helps you solve a problem and then gets archived. What he wanted to preserve was the useful context, so that when something similar happens, the next person can find the previous investigation and understand what was different. That leaves us with some work to do around finding and reusing these investigations as well as creating them.

<video autoplay="0" muted="0" loop="0" controls="1">
  <source src="https://clickhouse.com/uploads/kelsey_observability_04_dashboard_sprawl_b3ee80a48c.mp4" type="video/mp4" />
</video>

*Watch Kelsey on dashboard sprawl.*

## An alert that tells you what it already tried {#an-alert-that-tells-you-what-it-already-tried}

One of my favorite moments came near the end, when Kelsey reconsidered his answer about alerting after hearing Mike's response. "I was constrained in my thinking," he said, before imagining a different kind of alert, one where the system says:

> **"Look, I'm trying to resolve a problem, and here's everything I've tried, and I can't do it, and it's critical that it get done."**
> 
> [Kelsey Hightower, 57:56](https://www.youtube.com/watch?v=fJIthryzRu4&t=3476s)

You'd arrive with a head start on the investigation and a clearer reason for being there.

Kelsey was exploring where this could go, and it felt like a good place to leave the discussion.

<video autoplay="0" muted="0" loop="0" controls="1">
  <source src="https://clickhouse.com/uploads/kelsey_observability_05_rethinking_alerting_549a3fc2e2.mp4" type="video/mp4" />
</video>

*Watch Kelsey rethink alerting.*

Thanks to Kelsey for spending the time with us, and to everyone who brought questions. You can [watch the full conversation here](https://www.youtube.com/watch?v=fJIthryzRu4), including Mike's demos and the questions that sent us down a few interesting paths along the way.

We'd started by asking whether the UI was dead and ended up talking about what we'd want to know when the next alert wakes us up.

:::global-blog-cta:::