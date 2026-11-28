---
name: linkedin
description: Write and schedule Xavi's LinkedIn posts, one per blog post, built from his own lines. Use when Xavi wants a LinkedIn post, wants one reviewed, or asks when and how often to post.
---

# LinkedIn

Rules: `.claude/global-rules.md`. Voice: the global `voice` skill. Why the rules below: [references/research-2026-11.md](references/research-2026-11.md) (dated; re-check around May 2027).

## Write a post

1. **Source:** one blog post (draft or published). Its body is already Xavi's words, so the LinkedIn post is lifted from it, not rewritten.
2. **Pick one point** and the lines that carry it. The post opens with his own line, under 140 characters, and the first ~210 characters (what shows before "see more") must make someone want the rest. A claim, not a question.
3. **Body:** his lines from the post, in short paragraphs. Glue only to join them; list it in a `<!-- [glue] -->` comment. 1,200–1,800 characters (`wc -m` on the body).
4. **End:** `Full post: https://xavierfuentes.com/<slug>/?utm_source=linkedin&utm_medium=social&utm_campaign=<slug>` as a bare URL (the UTMs let Umami and Ghost member sources credit LinkedIn per post), then 0–2 hashtags. No "link in the first comment": it doesn't help reach and LinkedIn doesn't count those clicks.
5. **Check:** `python3 ~/.claude/skills/voice/scripts/check.py <file> --source <blog draft> <source lines>`, 85% or more his words. Then Xavi runs it through GPTZero.
6. **Save** to `content/linkedin/<same filename as the blog post>.md`:

```yaml
---
idea_id: "YYYY-MM-slug"
pillar: technology-strategy
status: draft        # draft → posted
posted_on: ""        # 2026-12-01 once posted
---
```

First person only for stories in `memory.md` or that the blog post states as Xavi's.

## Publish

- **When:** Tuesday and Thursday, 10:00 UK. Two a week, every week; skip Christmas week.
- **Order:** the blog post goes live first (`/promote`, push), the LinkedIn post the same morning.
- **Posting:** paste the text, then delete LinkedIn's link preview card before posting (the card costs about a third of reach; the bare URL doesn't).
- **After:** Xavi stays around for an hour to reply to every comment, and DMs anyone whose comment shows buying intent. Set `status: posted` and `posted_on`.
- **Format:** text posts for now. A document carousel is the first thing to test once text posts have a baseline.
