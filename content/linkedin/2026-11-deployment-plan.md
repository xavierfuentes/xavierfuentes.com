---
idea_id: "2026-11-deployment-plan"
pillar: execution-delivery
status: draft
posted_on: ""
---

<!-- Method: Xavi's own lines from the meeting transcripts behind the blog post, cleaned less than the blog version (GPTZero read the tidier first version as 79% human). Claude added only the [glue] lines. Delete LinkedIn's link preview card before posting (it costs reach); the bare URL doesn't. -->

You don't even need to be a developer. You just need to read the bloody deployment plan.

I held off a production release because there was a risk of our customers' authentication breaking. A manual login for each one of them, which is okay. But if they have a bunch of APIs connected using tokens and it happens at 2 in the morning, they're just going to find a lot of 401s when they come back. That wouldn't look okay, especially because it could have been prevented.

There was a red section in the deployment plan saying this is going to break authentication.

So that's what I said: no, this is too big. If there's a solution, which I think there is, then do it. And if there isn't, then we need to tell customers in advance so they're prepared.

The data tells me that the big deployments don't go well the first time. Therefore, we just need better process, and that's on me.

This is not on anyone. This is on all of us, and we all have something to learn about this.

It's not to slow you down, and it's not to blame. It's to force a thinking process, basically. It's trying to enforce a cultural change, to slow down to go faster, or more reliable.

I'm talking before coding. It should be an instrument for the team to raise concerns about the architecture, if anything. It should trigger conversations that right now happen either sequentially, which is not efficient, or not at all.

Full post: https://xavierfuentes.com/deployment-plan-forcing-function/?utm_source=linkedin&utm_medium=social&utm_campaign=deployment-plan-forcing-function

#SoftwareDelivery #EngineeringLeadership

<!-- [glue] Claude's lines: "There was a red section in the deployment plan saying this is going to break authentication." (his words, reordered into a sentence); "A manual login for each one of them" (his clause made a fragment); "our customers'" (possessive added). -->
