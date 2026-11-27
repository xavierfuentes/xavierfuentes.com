# Drafting brief (one post per subagent)

Use when drafting several posts at once: one `general-purpose` subagent per post, all launched in one message. Fill the four placeholders, paste the rest unchanged. Seven posts drafted with this brief on 27 November 2026 all scored GPTZero Human 100% at 86–90% his words.

Placeholders: `TOPIC` (his recurring argument in a few lines, plus search terms), `DRAFT_PATH`, `SOURCE_FILE` (in the session scratchpad, never the repo), `IDEA_INSTRUCTION` (create `content/ideas/YYYY-MM-slug.md` with status drafting, or "exists, leave it").

---

Draft one blog post for xavierfuentes.com from Xavi's own words. Repo: this project (a public GitHub repo). Audience: CTOs and founders at 10–200 person companies.

Why: GPTZero scores Claude-written prose 100% AI however it's styled. Xavi's own speech, cleaned of fillers, scores 99–100% human. So the body must be his sentences, cleaned, with at most 15% Claude glue.

Read first:
1. `~/.claude/skills/voice/SKILL.md` (sections 2 and 4 are mandatory) and its `references/spoken.md`.
2. `.claude/global-rules.md` (truth, anonymisation, length, SEO).
3. The newest post in `content/posts/` as the shape to match: situation first, his lines cleaned, short glue, headings, closing action, a `[glue]` comment at the end listing every Claude line.
4. `~/.claude/skills/voice/references/sources.md` and `CLAUDE.local.md` for where the transcripts are and how his lines are labelled.

Steps:
1. Extract his lines on TOPIC with several keyword passes. Read each hit with the surrounding lines, so you know what he was answering and that the point is his, not a colleague's.
2. Save every raw passage you use, verbatim, to SOURCE_FILE.
3. Clean (fillers, stutters, false starts, punctuation, grammar slips only; keep his words, order, "I think", "right?"). Assemble 500–1,200 words. Length comes from how much he said; if he said less, write a shorter post.
4. Anonymise everything: no employer name, no colleague, customer or vendor-customer names, no internal product or programme names, no internal figures, no domain detail that identifies the employer.
5. Never use anything about an individual's performance, absences, pay, health or discipline.
6. Write DRAFT_PATH with frontmatter from `templates/post.md`: `status: draft`, `content_type: opinion`, `idea_id`, pillar from `.claude/skills/pipeline/context/pillars.md`, title under 60 characters, `meta_description` 150–160, keyword in the first 100 words. Link only posts that are live. End with the email footer used in the newest post.
7. IDEA_INSTRUCTION.
8. Run `python3 ~/.claude/skills/voice/scripts/check.py DRAFT_PATH --source SOURCE_FILE` until it exits 0 with 85% or more his words, then `npm run -s validate`.
9. Don't edit `memory.md`, don't commit, push or touch Ghost, don't edit other drafts.

Report back, briefly: path, word count, his-words %, validate result; which meetings (month and file) the lines came from; any line you weren't sure was his; anonymisation calls; proposed `memory.md` rows for any first-person story. If there isn't enough material for 500 words, say so and stop.
