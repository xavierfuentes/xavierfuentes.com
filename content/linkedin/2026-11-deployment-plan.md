---
idea_id: "2026-11-deployment-plan"
pillar: execution-delivery
status: draft
posted_on: ""
---

<!-- Method: Xavi's own lines, taken from the blog post (itself built from his meeting words). Claude added only the [glue] lines. Delete LinkedIn's link preview card before posting (it costs reach); the bare URL doesn't. -->

You just need to read the bloody deployment plan.

On one release, there was a red section in the deployment plan saying this is going to break authentication. If it happens at 2 in the morning, customers are just going to find a lot of 401s when they come back.

So that's what I said: no, this is too big. If there's a solution, which I think there is, then do it. And if there isn't, then we need to tell customers in advance so they're prepared.

I held off the production release. When it went out later, it still broke authentication for some API customers.

I had said it in a comment on the plan: there's a risk, but it's not a blocker, it's your call. And that was on me. I said the decision is yours, which I really mean, but I didn't ask you to record it.

This is not on anyone. This is on all of us. We're all responsible for quality. Quality is a function, it's not a role.

The idea of the deployment plan is to force the exercise of thinking. It's not to slow you down. It's not to blame. It's to slow down to go faster.

Clearly we're all using AI. It's fine if the deployment plan is AI-generated. But we shouldn't outsource our thinking.

Full post: https://xavierfuentes.com/deployment-plan-forcing-function/

#SoftwareDelivery #EngineeringLeadership

<!-- [glue] Claude's lines: "On one release," (lead-in); "When it went out later, it still broke authentication for some API customers." (from the post's glue); the CTA line; hashtags. -->
