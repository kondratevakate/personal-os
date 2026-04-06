# Process: Capture

**Trigger:** Drop something into `00_inbox/` or paste raw content and say "capture" or "подшей".

## Steps

1. Read the raw input from `00_inbox/`
2. Extract:
   - Source (URL, person, app)
   - Date
   - Key ideas (3-7 bullet points)
   - People or projects mentioned
   - Connection to existing projects in `04_projects/`
3. Write structured note to `01_capture/YYYY-MM-DD-slug.md`
4. If there are atomic reusable ideas → create cards in `02_distill/`
5. If a project is mentioned → update the relevant `04_projects/*.md` file
6. Move or delete the original inbox item

## Output Format (01_capture/)

```markdown
# [Title]

**Source:** [URL or person or context]
**Date:** YYYY-MM-DD
**Tags:** #tag1 #tag2

## Key Ideas

- ...

## Project Connections

- [[project-name]]: how it's related

## Raw Notes

[anything that doesn't fit above]
```
