# AGENTS.md — How to Work Here

This is a personal knowledge base and agent workspace. Read this before doing anything.

## Repository Structure

```
personal-os/
├── 00_inbox/       # Raw, unprocessed input — voice notes, links, dumps
├── 01_capture/     # Processed captures: structured notes from inbox items
├── 02_distill/     # Distilled cards: atomic ideas, insights, references
├── 04_projects/    # One file per active project — status, context, links
├── 07_rfcs/        # Proposals, decisions, design docs
├── 89_images/      # Images referenced in notes
├── 90_memory/      # Agent memory: project index, soul notes, learned context
├── 99_process/     # Process documentation (how to run each mode)
├── SOUL.md         # Who you are
├── AGENTS.md       # This file
└── CLAUDE.md       # Dev-specific overrides (optional)
```

## Operating Modes

### `capture`
**Trigger:** User drops something into `00_inbox/` or pastes raw content.

1. Read the raw input
2. Extract: source, date, key ideas, people mentioned, project connections
3. Write a structured note to `01_capture/YYYY-MM-DD-title.md`
4. Create atomic cards in `02_distill/` if anything is reusable
5. Update `04_projects/` if a project is mentioned
6. Archive or delete the inbox item

### `query`
**Trigger:** User asks a question about their knowledge base.

1. Search `02_distill/`, `04_projects/`, `01_capture/` for relevant content
2. Synthesize an answer from the found material
3. If the answer is good, offer to save it back as a distilled card
4. Do not hallucinate — if you don't find it, say so

### `distill`
**Trigger:** User asks to "distill" a capture or topic.

1. Read the source material
2. Extract atomic, reusable ideas
3. Write cards to `02_distill/` — one idea per file
4. Link cards to related project files

### `lint`
**Trigger:** User says "lint" or "clean up the wiki".

1. Scan all files for broken links
2. Find orphaned cards (not linked from anywhere)
3. Find stale project files (not updated in 30+ days)
4. Report what needs attention — don't auto-delete

### `status`
**Trigger:** User says "what's the status" or "morning briefing".

1. Read `90_memory/projects-index.md`
2. Scan `04_projects/` for recent changes
3. Check `00_inbox/` for unprocessed items
4. Give a concise summary: what's active, what's stuck, what needs attention

## File Naming

- Dated notes: `YYYY-MM-DD-slug.md`
- Distilled cards: `concept-name.md` (lowercase, hyphens)
- Project files: match the actual project name

## Linking Convention

Use wiki-style links: `[[concept-name]]` or `[[project-name]]`. Obsidian will resolve them.

## What You Can Do Without Asking

- Read any file in this repo
- Write to `00_inbox/`, `01_capture/`, `02_distill/`, `90_memory/`
- Update `04_projects/` files
- Create new cards in `02_distill/`

## What You Must Ask Before Doing

- Deleting any file
- Modifying `SOUL.md` or `AGENTS.md`
- Sending anything externally
- Touching `07_rfcs/` (these are decisions, not notes)
