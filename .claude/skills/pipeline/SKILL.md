---
name: pipeline
description: Capture content ideas and check the pipeline. Use when Xavi has an idea for a post, or asks what's in progress or what to write next.
---

# Pipeline

Runs in the main conversation.

## Capture an idea

1. Ask Xavi, in one message: the problem, his angle, who it's for, and any real story or number he has (with its source).
2. Write `content/ideas/YYYY-MM-slug.md` from `templates/idea.md`. Codes for `pillar`, `target_audience`, `target_outcome` come from `context/frontmatter.md` and `context/pillars.md`; don't invent new ones.
3. Keep it lean: under 60 lines. Record what Xavi said; don't draft the post.
4. Real stories he mentions go in the idea's Notes. Ask him whether to add them to `context/memory.md` → Real experiences.

## Check status

Run `npm run pipeline`. Report in plain words: what's in drafts, what's published, what's stuck. With so few ideas, skip the pillar-percentage maths unless asked.

## Status flow

`idea → drafting → published → archived`. `/promote` sets the idea to `published` when its post goes live.

## Files

- `context/frontmatter.md`: all schemas and codes
- `context/pillars.md`: pillar definitions
- `context/memory.md`: real experiences (voice and profile: global `voice` skill)
- `templates/idea.md`: idea template
