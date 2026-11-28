---
title: "A Deployment Plan Is There to Make You Think"
slug: deployment-plan-forcing-function
status: draft
visibility: public
content_type: opinion
idea_id: "2026-11-deployment-plan"
pillar: execution-delivery
target_audience: cto_startup_scaleup
target_outcome: inbound_leads
meta_title: "Deployment Plan: Why It Exists and What It Should Force"
meta_description: "A deployment plan is there to make the team stop and think before a risky release. Ours flagged broken API authentication in red, and it broke anyway."
excerpt: "A deployment plan is there to make the team stop and think before a risky release, and someone still has to read it."
featured: false
tags:
  - Execution & Delivery
---

<!-- Method: Xavi's own words from work meetings (July to September 2026, anonymised), fillers removed. Claude added only the lines marked [glue] in the comment at the end. -->

It's going to sound stupid that I say it in 2026, but bear with me. I've created something called the deployment plan, which didn't exist in the company, and it's something the engineering leads have taken on as owners.

## Force the exercise of thinking

We have not just the template but also the archive of deployment plans that have been created so far. The idea is to force the exercise of thinking. In one postmortem, a colleague said that maybe seeing the risk and identifying it would have forced the deployment to be split into smaller deployments, less risky.

If for whatever reason you don't feel confident, because it's too big, too many files to review or whatever it is, then that should be part of it. There's no rush for deploying stuff. It's just that exercise of thinking: are we confident this is not going to cause data loss, for example? And I don't want anybody to feel blamed. This is an exercise to manage the future, not the past.

It's not to slow you down. It's a matter of accountability. It's not to blame, it's to force a thinking process. It's trying to enforce a cultural change: to slow down to go faster, or more reliable. It's just a checkbox on the release, but you have to consciously check or uncheck it and add a link or a reason. And it's an experiment. If in about four weeks we don't have more reliable deployments, then clearly it hasn't worked and the deployment plan was a bad idea.

Not knowing whether this is a risky deployment is a reason for it to be risky. If you don't know the exact impact, just go through the deployment plan.

## What it should make you see

It's forcing the person that is creating this deployment plan to think: this doesn't look good when I put it on paper. Or I haven't involved QA as much as I should have. Or I haven't involved DevOps as much as I should have, and they might have concerns on memory consumption, for example, because I'm changing the schema, because I'm adding indexes in a database, whatever it is. So I think the goal with these deployment plans is to create an instrument that can be reviewed by other leads or other teams, to say, "Hmm, I'm not sure it's a good idea."

As soon as we have a discovery finished, we should have a deployment plan, which means: how am I going to take this to production? I'm talking before coding. DevOps should be able to look at those deployment plans and think, "Oh, actually, you're going to put a lot of stress on CPU in this cluster." I'm making this up. It should trigger conversations that right now happen either sequentially, which is not efficient, or not at all.

If you say, "Here's the deployment plan, I'm going live tomorrow," that's just not okay. Suddenly everybody else needs to run for you. So you're increasing the risk.

## The plan said it would break authentication

On one release, as soon as that was in production and they turned it on, all the sessions would be gone. That's a big impact on API integrations. If it happens at 2 in the morning, they're just going to find a lot of 401s when they come back. That wouldn't look okay, especially because it could have been prevented.

So that's what I said: no, this is too big. If there's a solution, which I think there is, then do it. And if there isn't, then we need to tell customers in advance so they're prepared.

There was a red section in the deployment plan saying this is going to break authentication. So you don't even need to be a developer. You just need to read the bloody deployment plan. This is what a deployment plan is for: causing this argument.

## That was on me

I held off the production release because there was the risk of our customers' authentication breaking. When it went out later, it still broke authentication for some API customers.

I had said it in a comment on the plan: there's a risk for some of our API customers. But it's not a blocker, it's your call. And that was on me. I should have said, "This is a risk that you haven't identified. This is not going live." I know there are some steps I could have taken, and that's why in the postmortem I take responsibility. I should have maybe stopped it.

My first thought that morning was: I called this out, almost exactly. But then I thought, I made a mistake there. I said the decision is yours, which I really mean, but I didn't ask you to record it. So now it's just not fair of me to say nobody made this decision or someone ignored it.

The data tells me that the big deployments don't go well the first time. Therefore we just need better process, and that's on me. This is not on anyone. This is on all of us, and we all have something to learn about this. We're all responsible for quality. Quality is a function, it's not a role. We should feel more comfortable to shout and say this needs to get delayed because this is going to cause issues, and that shouldn't come just from QA. It should come from all of us.

## Don't outsource the thinking

Anything that gets raised, do it on the deployment plan page rather than Slack or somewhere else. At least it requires five minutes just to think about it, or it gets recorded as a decision. Even if it's just a checkbox exercise, I think it's going to help us stop and think, which is the purpose of the deployment plan: is it okay to go ahead with these changes?

Clearly we're all using AI. The template, the deployment plan itself, it's fine if it's AI-generated. But we shouldn't outsource our thinking. I think we need to stop more and read and understand what we're generating there.

A deployment is always like a hot potato. We cannot go live and say, "Oh, we didn't test enough." No, we're all guilty. So we need to identify where the weak spots are. Ultimately, in a crisis, the ball keeps being passed, and the last person in the chain is like, "I was not aware of most of this. So why didn't you ask?" We've all been in this situation. The deployment plan is the place to avoid that.

## Before your next big release

The rule of thumb that I would use is not that you have to do it. If you chat with your team and say, "Do you think we need it?" and someone says, "I don't know," I would say give it a go, because it might raise stuff that you were not considering. And because it's collaborative, someone might read your thinking.

So before your next big release, write down how it reaches production and ask who has read it.

---

Working through something like this with your own team? [Book a 30-minute call](https://book.xavierfuentes.com/30min?utm_source=blog&utm_medium=cta&utm_campaign=deployment-plan-forcing-function), or email me at [me@xavierfuentes.com](mailto:me@xavierfuentes.com).

<!-- [glue] Claude's lines: "In one postmortem, a colleague said that" (the smaller-deployments point was raised by a colleague; Xavi agreed with it); "It's just a checkbox on the release" ("on the release" added); "On one release,"; "I held off the production release because there was the risk of our customers' authentication breaking. When it went out later, it still broke authentication for some API customers."; "I had said it in a comment on the plan:"; "My first thought that morning was"; "that shouldn't come just from QA" (was a named colleague); "I was not aware of most of this" (was "90% of this"); the closing action. The email footer is Claude's. Headings are Claude's. -->
