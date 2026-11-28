---
title: "Before You Plan for 10x, Find Your 1x"
slug: scaling-find-your-baseline
status: draft
visibility: public
content_type: opinion
idea_id: "2026-11-find-your-1x-before-10x"
pillar: technology-strategy
target_audience: cto_startup_scaleup
target_outcome: inbound_leads
meta_title: "Before You Plan for 10x, Find Your Scalability Baseline"
meta_description: "Can your platform go 10x? You can't answer until you know your 1x. Map your average, peak and low load, then find where things break before you plan to scale."
excerpt: "Can the platform go 10x? You can't answer that until you know your 1x."
featured: false
tags:
  - Technology Strategy
---

<!-- Method: Xavi's own words from work meetings between May and September 2026 (anonymised), fillers removed. Claude added only the lines marked [glue] in the comment at the end. -->

The question came to engineering: can we go 10x? We needed a scalability baseline first.

## 10x of what?

Before anybody jumps on my neck, 10x is a very, very vague concept. The question "can we go 10x?" is extremely generic. I think it's by design, to be completely honest. It's the same as how many tokens you're burning per month: that's a measure of how good a company you are nowadays.

So the answer is going to be: oh yeah, we can go 10x. But actually it means that we can go 6x here, but 15x there. So the fine print, I think, is going to be big.

So we need to first of all know where we are right now. And then, can we go 10x tomorrow? And if we go 10x tomorrow, what will break?

## Numbers that don't tell a story

We just need concrete numbers around where we actually break. It might be 2x. It might be that we're about to break. We don't know. We don't have those numbers.

The stress tests that we had before were on staging. It's pretty much nonsense. It's just a bunch of numbers made on one pod. So they don't tell you any story, any real good story.

I think without knowing what a normal day looks like, we don't know if we perform well. We don't have a baseline.

## Where do we collapse?

I think it's more about where things break, not the number we process per minute. If the numbers go up massively, where should we start thinking right now that we should reinforce in the future? How we scale is not about improving that per-minute number. It's more about where we basically collapse.

So that's why we need a baseline, whatever baseline, that we can compare against. Or maybe there is no baseline, and we just say this is where things broke right now, and that's it.

And if we go 10x tomorrow, that is an amazing problem to have, to be honest. Having one day of downtime because we've gone 10x would be great. But it doesn't make sense to go and say, well, we can go 20x. There's no point in investing in that at the moment.

We need to decide not just the shape of the test, but also what's the abort threshold. We need to decide first what we are going to test, what is enough to answer that question roughly, even if it's not super precise. And then put some guardrails or boundaries on the test, to say it doesn't make sense to test this at this moment. We're not ready, but this is the plan. And that is a really valid narrative as well.

## Phase zero: where are we?

So phase zero: we need this scalability baseline and breakpoint map. What is our bell curve, our median, peak, high peak and low peak load, and how often do we reach those peaks? So that we can say: okay, on average we are dealing with this much, with these jobs. Just establish a baseline.

Our load is kind of this daily. These are the peaks, and then we have an average, a max and a min in the last 12 months. And then 10x is 10x those three, basically.

So that if we say, in order to go 10x we actually need three more DevOps teams, then the business might say, "Oh, no, that's a lot of money. Sorry, we don't need to go 10x. We can go 2x." All right, fine.

It might be more than one unit, by the way, more than one thing that overall tells us whether we are 10x or not. I'm not looking for a single number. We just need to know what it means, where we are right now. How do we define what's our current 1x right now?

## Personas for load, not for marketing

I want to differentiate from the classic marketing personas, as in the customer or the user that you're going to sell to. I think we want to get a grasp of use profiles. I'm thinking about average usage, peaks, how often those peaks happen. To be able to say, okay, if the business comes back and says, "We've signed three more of our biggest customers," we're like, "We need CPU. Our infrastructure is going to stop right here." Or we're actually going to need loads of storage because of the amount of logs that they generate. So it's more a usage kind of persona.

We need to avoid having a profile per customer, because we want to generalise. To know in what direction we need to grow, to answer what breaks if we go 10x. Because that is a loaded question: 10x of what, actually?

And it needs to make sense, because it has an impact on the infrastructure and the application, which we might not be aware of. Maybe the front end breaks after x amount of rows in a table, because it's completely unable to display them.

The task is just to draw a baseline that allows us to start working on that plan, and go back and say, "This is what we think."

## Measure the ceiling

We cannot measure what we don't see. Scale, for us, just means that our telemetry should enable us to start measuring the ceiling of our services.

If I could choose just one thing to do this year, it would be the telemetry piece, because it opens up scalability.

And the reason why we want that stress testing is just to know what breaks if we go 10x from where we are now. So that we can put a plan and the infrastructure needed in place, and schedule it every 6 or 12 months, to say what happens if we go 10x from where we are at that point in time.

So before you answer the 10x question, write down your 1x.

---

Working through something like this with your own team? [Book a 30-minute call](https://book.xavierfuentes.com/30min?utm_source=blog&utm_medium=cta&utm_campaign=scaling-find-your-baseline), or email me at [me@xavierfuentes.com](mailto:me@xavierfuentes.com).

<!-- [glue] Claude's lines: the opening two sentences; "The old tests said we performed well. What does well look like?" (paraphrase of a colleague); "So the answer is going to be:" (lead-in); the closing action (last line). The email footer is Claude's. Headings are Claude's. Anonymised substitutions: "leads per minute" became "the number we process per minute"; named customers became "three more of our biggest customers"; the CEO became "the business". -->
