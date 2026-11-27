---
name: blog
description: Draft, edit and polish blog posts for xavierfuentes.com (Ghost). Use when turning an idea into a draft, rewriting a post, or getting a draft ready to publish.
---

# Blog

Runs in the main conversation with Xavi. Rules: `.claude/global-rules.md`. Real experiences: `.claude/skills/pipeline/context/memory.md`. **How to write as Xavi: the global `voice` skill, section 2 (assemble from his words).** This skill adds only what's specific to this site.

## Find topics

What he talks about most is what he should write about. Count his longer turns (25+ words) in the transcripts by theme with keyword buckets, then read a sample of his opinion turns ("I think", "the problem is", "what I want") to find the arguments he repeats. Rank by how much he's said × fit with the audience. Never pick a topic that rests on someone's performance or personal matters.

## Several posts at once

One `general-purpose` subagent per post, launched together, each given [references/drafting-brief.md](references/drafting-brief.md) with its topic filled in. Then: review each report (whose line is it, anonymisation), one `editorial` agent over all drafts, re-run `check.py`, add approved stories to `memory.md`, GPTZero each one.

## Draft from an idea

1. **Read** the idea in `content/ideas/`, `memory.md`, and the titles in `content/posts/`.
2. **Build the body with the `voice` skill**, section 2. Transcripts: `voice` → `references/sources.md`. Any story used goes into `memory.md` → Real experiences once Xavi approves it.
3. **Write** to `content/drafts/YYYY-MM-slug.md` from `templates/post.md`, with the `[glue]` comment at the end. Set the idea's `status: drafting`. 500–1,200 words; the length is what he said, never padded.
4. **Check:** `python3 ~/.claude/skills/voice/scripts/check.py <draft> --source <every file his words came from>`. No tells, 85% or more his words.
5. **Scan.** Copy the body (no frontmatter, no comments) with `pbcopy` and ask Xavi to run it through GPTZero. It should read human. If it doesn't, cut or shorten glue; don't touch his words.

## Polish for publishing

1. Run `npm run validate` and fix errors.
2. SEO: title under 60 characters, `meta_description` 150–160 characters, keyword in the first 100 words. Run `humanizer` on the excerpt and meta description only.
3. One CTA, pointing to a page or asset that exists.
4. Hand to the `editorial` agent. Only PASS goes to `/promote`.

## Edit an existing post

Same rules. Cut repetition first, then stock phrases, then anything unsourced. If a post was written by Claude, rebuild it from Xavi's words rather than polishing it.
