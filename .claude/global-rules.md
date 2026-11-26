# Rules

The only rules file. Skills and the editorial agent point here; don't copy these rules elsewhere.

## 1. Truth (blocking: editorial fails a piece that breaks these)

1. **First-person stories only from `.claude/skills/pipeline/context/memory.md` → Real experiences, or from what Xavi says in the current conversation.** No "Early in my career, I…", "I've seen this dozens of times", "the template I send every Friday" unless it's there.
   - Missing story? Ask Xavi. Working without him? Leave `[ANECDOTE: Xavi – theme: X]`.
2. **Every number needs a source.** A link, a named report, or Xavi's own figure from the idea notes. No source → `[NUMBER NEEDED: claim]`, or rewrite the sentence without the number.
3. **Hypotheticals stay vague.** "Imagine a CTO six weeks into the job" is fine. A hypothetical with precise figures ("99.2% accuracy", "£140k") reads as fake data: round it or drop it.
4. **Never turn a hypothetical into first person.** A scenario in the idea stays a scenario in every channel.
5. **Only link pages and assets that exist.** Check `content/posts/`, `content/pages/`, `content/assets/` first.
6. **Words from Xavi's work meetings are anonymised.** No company, colleague, customer or product names, no internal figures. Only Xavi's own lines count as his; a point a colleague made in the meeting is not his.

## 2. Voice

- **Posts are built from Xavi's own words**, not written by Claude in his style. Claude's prose scored 100% AI on GPTZero however it was styled or humanised; Xavi's cleaned speech scored 99% human (tests, 21–26 November 2026). Method: `blog` skill → Draft from Xavi's words.
- **Clean, don't rewrite.** Remove fillers, stutters and false starts; add punctuation; split run-on sentences. Don't reword, smooth or reorder within a sentence.
- **Claude's glue: about 15% of the body at most.** Linking lines, headings, the closing action. List every glue line in an HTML comment at the end of the draft.
- **Humanizer only on Claude's text** (glue, excerpt, meta description, LinkedIn posts). Never on Xavi's words.
- Start from the situation, the way Xavi talks; land the point and the action near the end. Peer-to-peer: a CTO talking to another CTO.
- Say each thing once. If a list appears in one section, don't restate it in another.
- Plain words. Banned: leverage, utilise, synergy, holistic, deep dive, unpack, circle back, learnings, impactful, stakeholder alignment, thought leader, excited to share, humbled, in today's fast-paced.
- Banned stock phrases (they've already been overused here): "The uncomfortable truth", "Here's what actually works", "Most people get this wrong", "The counterintuitive truth", "multiply your estimate by three".
- No template openings. Never start a section with "Consider a scenario where a Series B startup…".

## 3. Shape and length

- **No fixed section order.** Pick the shape the argument needs. Useful parts, use when they earn it: the action, why it works, how to start, what goes wrong.
- **Blog default: 500–1,200 words.** Length comes from how much Xavi said on the topic; never pad with Claude's prose. Set `content_type: opinion` in frontmatter so `/validate` checks the right range (its default is 1,500–1,800).
- **Blog SEO:** title under 60 characters; `meta_description` 150–160 characters; primary keyword in the first 100 words.
- **Internal links:** link 1–3 published posts where they genuinely help.
- **One CTA per piece.** It must point at something that exists.
- **LinkedIn:** one post per file run, 1,200–1,800 characters, hook under 140 characters (no "Excited to share", no "Here are 5 tips", no opening question), short paragraphs, max 3 hashtags at the end, one CTA.
- **Newsletter:** parked until the name is decided and the first issue is written by hand.

## 4. Locale

- UK English: colour, optimise, realise, prioritise.
- Dates in prose: "29 September 2026". Frontmatter: `2026-09-29`. Filenames: `YYYY-MM-slug.md`.
- London time.

## 5. Publishing

- The repo is the source of truth. Ghost is downstream and is overwritten on publish.
- **Never write to Ghost directly** (Admin UI or API). Only `scripts/publish.js` writes.
- Flow: draft in `content/drafts/` → `/validate` → editorial PASS → `/promote [slug]` → push (CI publishes) or `op run --env-file=.env.op -- npm run publish`.

## 6. Protected (read-only for agents)

| Path | Why |
|------|-----|
| `scripts/` | Infrastructure code; Xavi reviews changes |
| `workflows/n8n/*.json` | Managed in the n8n UI |

## 7. Paths

| Path | Holds |
|------|-------|
| `content/ideas/` | Lean idea files: frontmatter, problem, angle, notes. No drafts. |
| `content/drafts/` | Blog drafts |
| `content/posts/` | Published blog posts |
| `content/linkedin/` | LinkedIn posts |
| `content/pages/` | Ghost static pages |
| `content/assets/` | Lead magnets |
| `.claude/skills/pipeline/context/frontmatter.md` | All frontmatter schemas |
| `.claude/skills/pipeline/context/pillars.md` | Pillars and targets |
| `.claude/skills/pipeline/context/memory.md` | Real experiences (voice and profile: global `voice` skill, private) |
| `docs/strategy/` | Content strategy (why) |
| `docs/guides/brand-guide.md` | Visual identity |
| `docs/operations/backlog.md` | Task backlog across sessions |
