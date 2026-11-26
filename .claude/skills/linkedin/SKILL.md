---
name: linkedin
description: Write a LinkedIn post from a published blog post. Use when Xavi wants a LinkedIn post, or wants one reviewed.
---

# LinkedIn

Runs in the main conversation. Rules: `.claude/global-rules.md` (truth, voice, LinkedIn length and hook).

## Write a post

1. Source: one post in `content/posts/`. Not ideas, not drafts.
2. Ask Xavi which single point from the post to use, if he hasn't said.
3. Write **one** post. No weekday labels, no series.
4. First person only for experiences in `memory.md` or that the post itself states as Xavi's. A hypothetical in the post stays a hypothetical.
5. One CTA: a link to the post (in the first comment) or a question. Not both.
6. Save to `content/linkedin/YYYY-MM-slug.md` (same slug as the post). If the file exists, add the new post under a `---` separator.

## Frontmatter

```yaml
---
idea_id: "YYYY-MM-idea-slug"
pillar: technology-strategy
status: draft        # draft → posted
posted_on: ""        # 2026-11-20 once posted
---
```

## Shape

```
Hook, under 140 characters. A claim, not a question.

2–4 short paragraphs. One idea.

The takeaway in one line.

One CTA.

#Max #Three #Hashtags
```

Count characters before saving (`wc -m`): 1,200–1,800.
