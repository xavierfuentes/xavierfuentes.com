CONTEXT: XavierFuentes.com – Personal website for fractional CTO services and thought leadership content targeting CTOs, Engineering Managers, Tech Leaders, Product Managers, and Founders.

LOCALE:
- UK English only (colour, optimise, realise, whilst, amongst).
- London timezone (GMT/BST).
- Dates in prose as "29 September 2026"; frontmatter as 2026-09-29.

PRIMARY BUSINESS GOAL:
- Turn XavierFuentes.com + LinkedIn into a lead generation engine for coaching and fractional CTO opportunities whilst building durable thought leadership in technology strategy and entrepreneurship.

CORE METRICS:
- Monthly unique visitors: 10,000 within 12 months.
- Newsletter subscribers: 2,500 by year-end.
- LinkedIn: +50% profile views, steadily growing engagement.
- Leads: 3–5 qualified enquiries per month (consultations/projects).

CONTENT PILLARS:
See `.claude/skills/pipeline/context/pillars.md`.

CHANNELS:
- Personal blog on Ghost (this repo → Ghost Admin API).
- LinkedIn personal profile.
- Newsletter: parked (name undecided, no issues sent yet).

################################################################################
# PROJECT STRUCTURE
################################################################################

Folders, protected paths and channel boundaries: see `.claude/global-rules.md` (imported below).
Content workflow detail: `content/README.md`.

################################################################################
# FRONTMATTER SCHEMAS
################################################################################

See `.claude/skills/pipeline/context/frontmatter.md` for complete schemas.

Quick reference:
- Ideas: `id`, `pillar`, `status`, `primary_channel`, `target_audience`, `target_outcome`
- Posts: `title`, `slug`, `status`, `visibility`, `idea_id`, `pillar`
- LinkedIn: `idea_id`, `pillar`, `status`

################################################################################
# WORKFLOW
################################################################################

Writing happens in the main conversation, with Xavi, so real stories and numbers come from him. One agent reviews.

1. **Idea** → `pipeline` skill → `content/ideas/` (lean: problem, angle, action, notes)
2. **Draft** → `blog` skill → `content/drafts/`
3. **Review** → `editorial` agent → PASS or BLOCK
4. **Publish** → `/promote [slug]` → `content/posts/` → push (CI syncs to Ghost)
5. **LinkedIn** → `linkedin` skill, from a published post → `content/linkedin/`

```mermaid
graph LR
    A[Idea: pipeline skill] --> B[Draft: blog skill]
    B --> C{editorial agent}
    C -->|BLOCK| B
    C -->|PASS| D[/promote]
    D --> E[Ghost via CI]
    D --> F[LinkedIn: linkedin skill]
```

Idea statuses: `idea → drafting → published → archived`.

PERSISTENT BACKLOG:
- `docs/operations/backlog.md` tracks tasks across Claude sessions.
- Read at session start, update when work completes.

################################################################################
# AGENTS, SKILLS, COMMANDS
################################################################################

| Name | Type | Use |
|------|------|-----|
| `pipeline` | skill | Capture an idea; pipeline status (`npm run pipeline`) |
| `blog` | skill | Idea → draft → publish-ready post |
| `linkedin` | skill | LinkedIn post from a blog post; when and how to post |
| `ghost` | skill | How the Ghost sync works |
| `pdf-leadmagnet` | skill | PDF lead magnets (see known issues in the skill) |
| `editorial` | agent | Read-only PASS/BLOCK review before publishing |
| `/validate` | command | Frontmatter check |
| `/promote [slug]` | command | Draft → posts, idea → published |
| `/publish` | command | Sync to Ghost locally |

################################################################################
# RULES
################################################################################

Shared with every agent. Single source: `.claude/global-rules.md`.

@.claude/global-rules.md

GHOST SYNC:
- `scripts/publish.js` syncs `content/drafts/`, `content/posts/`, `content/pages/` to Ghost.
- Ghost Admin edits will be overwritten on next publish.
- To publish: move draft to posts/, set `status: published`, push, or run `op run --env-file=.env.op -- npm run publish` locally (credentials from 1Password).

AUTHOR VOICE:
- Read `.claude/skills/pipeline/context/memory.md` before drafting. Its Real experiences table is the only source of first-person stories.
