---
title: "Your Startup Probably Doesn't Need Microservices Yet"
slug: startup-microservices-vs-monolith
status: published
visibility: public
content_type: opinion
idea_id: "2025-01-startup-microservices-premature"
pillar: technology-strategy
target_audience: founder_technical
target_outcome: inbound_leads
meta_title: "Startup Microservices vs Monolith: Which Do You Need?"
meta_description: "Before you split out a new service, ask what breaks if you don't. Decide what's expensive to change first, and write down what would change your mind."
excerpt: "Before you split out a new service, ask what breaks if you don't."
featured: false
tags:
  - Technology Strategy
---

<!-- Method: Xavi's own words from two work meetings (11 June and 23 September 2026, anonymised), fillers removed. Claude added only the lines marked [glue] in the comment at the end. -->

This came up twice this year, with two different teams, both choosing between a new service and the monolith. I think it applies to most startups weighing microservices vs a monolith.

## What breaks if we don't separate?

A team brought an architecture proposal for a new AI feature, and it was a new microservice. I had some fundamental questions. Why, for example, a new microservice? And have you defined the service boundary? Because I'm just thinking more infrastructure. What breaks if we don't separate?

The answer was: nothing. It would just add more complexity to the service we already had.

So I said to the person running our infrastructure: I think you should be involved in that decision as well, or at least have an opinion on it, since this is going to have an impact on infra cost, maintenance, and it's going to be a new CI/CD pipeline.

I'm always wary of those kind of requests that are very vague. It can lead to early over-optimisation, which is overengineering.

## Agree the contract first

Another team was deciding whether a new public API needed its own gateway or could live in the monolith. I wasn't going to make that decision, and I don't think I even wanted to help make it. But I think there are other decisions that can be unblocked first, because we can agree the contract first, for example, and then where it runs is reversible-ish, so we don't need to solve it right now.

I think that's what's expensive to change later, right? Like the URL scheme, the contract, the auth token flow. Where it runs, we can lift it. We can change that all the time, and it doesn't affect customers. So we can experiment.

## Do it the other way around

I was looking at the table in their proposal, and it said that the gateway wins on reuse across services, right? So, do we have an idea what kind of second service might need it in the next six months, for example?

Nobody had a candidate yet.

I mean, I can see advantages, right? But then do it the other way around. Maybe think about what would be the trigger: start with the monolith, and what would trigger that change into the gateway? Like a second backend, for example. Or if per-customer limits become something like a commercial requirement. Those are your triggers.

And this is the plan. It's like, we're going to start simple, we're going to deliver the value, and because we cannot think of any service needing a gateway in the next six months, monolith. But these are the triggers that will make us change our minds in the future.

## Before you split anything

Security, visibility, scalability and a stable stack. Those are the three, four things that we need to start from, basically, before we think about how to split up into new services. We need to be clear on those first.

So this week, take the next new service someone proposes and ask what breaks if you don't separate it. If the answer is nothing, that's it. Monolith.

---

Working through something like this with your own team? [Book a 30-minute call](https://book.xavierfuentes.com/30min?utm_source=blog&utm_medium=cta&utm_campaign=startup-microservices-vs-monolith), or email me at [me@xavierfuentes.com](mailto:me@xavierfuentes.com).

<!-- [glue] Claude's lines: the opening sentence; "The answer was: nothing. It would just add more complexity to the service we already had." (paraphrase of the team's answer); "So I said to the person running our infrastructure:"; "Another team was deciding whether a new public API needed its own gateway or could live in the monolith."; "Nobody had a candidate yet." (paraphrase of a colleague); the closing action. The email footer is Claude's. Headings are Claude's. -->
