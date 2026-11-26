---
description: Move a draft from content/drafts/ to content/posts/ and set status: published.
---

# /promote Command

Move a draft to published status.

## Usage

```
/promote [slug]
```

## What It Does

1. Finds the file in `content/drafts/` matching the slug
2. Validates frontmatter (`npm run validate`)
3. Checks the `editorial` agent returned PASS for this draft; if not, run it first
4. Changes `status: draft` → `status: published`
5. Moves file from `content/drafts/` to `content/posts/` (`git mv`)
6. Sets `status: published` in the idea file named by `idea_id`
7. Publishes: push to main (CI runs `publish.js`), or `op run --env-file=.env.op -- npm run publish`

## Example

```
/promote tech-debt-denial
```

Output:
```
Promoting: tech-debt-denial

✓ Validated frontmatter
✓ Updated status to published
✓ Moved to content/posts/2026-01-tech-debt-denial.md
✓ Idea status set to published
✓ Published to Ghost

Post is now live at: https://xavierfuentes.com/tech-debt-denial/
```

## Pre-requisites

- File must exist in `content/drafts/`
- Slug must match frontmatter slug
- Frontmatter must pass validation

## Options

```
/promote [slug] --dry-run    # Show what would happen
/promote [slug] --no-publish # Move but don't sync to Ghost
```

## Common Issues

### File not found
- Check the slug matches exactly
- Ensure file is in `content/drafts/` not `content/posts/`

### Validation fails
- Run `/validate` to see specific errors
- Fix frontmatter before promoting

### Ghost sync fails
- Check Ghost API credentials
- Verify Ghost is accessible

## Manual Alternative

If the command isn't available, manually:

1. Open the draft file
2. Change `status: draft` to `status: published`
3. Move file: `mv content/drafts/file.md content/posts/`
4. Set `status: published` in the idea file
5. Run `op run --env-file=.env.op -- npm run publish`

## Related Commands

- `/validate` - Check file before promoting
- `/publish` - Sync all content to Ghost
