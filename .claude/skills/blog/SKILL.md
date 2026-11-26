---
name: blog
description: Draft, edit and polish blog posts for xavierfuentes.com (Ghost). Use when turning an idea into a draft, rewriting a post, or getting a draft ready to publish.
---

# Blog

Runs in the main conversation with Xavi. Rules: `.claude/global-rules.md`. Real experiences: `.claude/skills/pipeline/context/memory.md`. Voice: global `voice` skill (`~/.claude/skills/voice/references/spoken.md`).

Posts are built from Xavi's own words. Claude writes only the glue. Why: Claude's prose scored 100% AI on GPTZero however it was styled; Xavi's cleaned speech scored 99% human.

## Draft from Xavi's words

1. **Read** the idea in `content/ideas/`, `memory.md`, and the titles in `content/posts/`.
2. **Find his words on the topic.**
   - Meeting transcripts: path in `CLAUDE.local.md` (git-ignored). Grep for topic keywords, keep only Xavi's lines, then read each hit with the lines around it so you know what he was answering.
   - What Xavi says in this conversation counts too.
   - Points a colleague made are not his. Leave them out.
3. **Not enough material?** Ask Xavi to talk it through: a voice memo (transcribe with the `transcribe` skill) or a few answers in chat. Don't fill the gap with Claude's prose.
4. **Anonymise** work-meeting material (rules §1.6). Any story used goes into `memory.md` → Real experiences once Xavi approves it.
5. **Clean** each passage: remove fillers, stutters and false starts; add punctuation; split run-ons. Don't reword or smooth. "I think" and "right?" stay.
6. **Assemble.** Order the passages so the post starts from the situation and lands the point near the end. Add the glue: short linking lines, headings, 1–3 internal links, the closing action. Keep glue under about 15% of the body, and list every glue line in the `[glue]` comment at the end.
7. **Write** to `content/drafts/YYYY-MM-slug.md` from `templates/post.md`. Set the idea's `status: drafting`. 500–1,200 words; the length is what he said, never padded.
8. **Scan.** Copy the body (no frontmatter, no comments) with `pbcopy` and ask Xavi to run it through GPTZero. It should read human. If it doesn't, cut or shorten glue; don't touch his words.

## Polish for publishing

1. Run `npm run validate` and fix errors.
2. SEO: title under 60 characters, `meta_description` 150–160 characters, keyword in the first 100 words. Run `humanizer` on the excerpt and meta description only.
3. One CTA, pointing to a page or asset that exists.
4. Hand to the `editorial` agent. Only PASS goes to `/promote`.

## Edit an existing post

Same rules. Cut repetition first, then stock phrases, then anything unsourced. If a post was written by Claude, rebuild it from Xavi's words rather than polishing it.
