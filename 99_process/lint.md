# Process: Lint

**Trigger:** User says "lint" or "clean up" or "прибери в базе".

## Steps

1. Scan all `.md` files for broken `[[wiki-links]]` — links that don't resolve to a file
2. Find orphaned cards in `02_distill/` — not linked from anywhere
3. Find stale project files in `04_projects/` — no updates in 30+ days (check git log)
4. Find `00_inbox/` items older than 7 days — likely forgotten
5. Report findings as a list — do NOT auto-delete anything

## Report Format

```markdown
## Lint Report — YYYY-MM-DD

### Broken Links
- `file.md` line 12: [[missing-page]] — target not found

### Orphaned Cards
- `02_distill/some-idea.md` — not linked from any other file

### Stale Projects
- `04_projects/project.md` — last updated 45 days ago

### Old Inbox Items
- `00_inbox/2026-02-10-dump.md` — 55 days old, unprocessed
```
