---
idea_id: "2025-01-startup-microservices-premature"
pillar: technology-strategy
status: draft
posted_on: ""
---

<!-- Method: lifted from the published blog post (Xavi's words from two work meetings, anonymised) plus his intro line from chat, 27 November 2026. Delete LinkedIn's link preview card before posting. -->

I'm starting a blog. I've never done content creation before, but I love to give my opinion.

The first one is about microservices.

This came up twice this year, with two different teams, both choosing between a new service and the monolith.

A team brought a proposal for a new feature, and it was a new microservice. I had some fundamental questions. Why a new microservice? Have you defined the service boundary? Because I'm just thinking more infrastructure.

What breaks if we don't separate?

The answer was: nothing.

I'm always wary of those kind of requests that are very vague. It can lead to early over-optimisation, which is overengineering.

Agree the contract first. That's what's expensive to change later, right? The URL scheme, the contract, the auth token flow. Where it runs, we can lift it. We can change that all the time, and it doesn't affect customers.

Then do it the other way around. Start with the monolith, and think about what would trigger the change. A second backend, for example. Those are your triggers.

We're going to start simple, we're going to deliver the value. But these are the triggers that will make us change our minds in the future.

So this week, take the next new service someone proposes and ask what breaks if you don't separate it. If the answer is nothing, that's it. Monolith.

Full post: https://xavierfuentes.com/startup-microservices-vs-monolith/?utm_source=linkedin&utm_medium=social&utm_campaign=startup-microservices-vs-monolith

#SoftwareArchitecture #Startups

<!-- [glue] Claude's lines: "The first one is about microservices."; "The answer was: nothing." (paraphrase of the team's answer, as in the blog post); "Agree the contract first." (from the blog heading); the closing action (Claude's in the blog post too). -->
