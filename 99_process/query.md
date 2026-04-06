# Process: Query

**Trigger:** User asks a question about their knowledge base.

## Steps

1. Search `02_distill/`, `04_projects/`, `01_capture/` for relevant content (use ripgrep)
2. Synthesize an answer from found material
3. Cite which files you're drawing from
4. If the answer is genuinely useful → offer to save it as a distilled card
5. Do not hallucinate — if you don't find it, say so and suggest where to look

## Search Commands

```bash
# Full text search
rg "keyword" 02_distill/ 04_projects/ 01_capture/

# Find by project name
rg "hellomri" --type md

# Find by date range
ls -lt 01_capture/ | head -20
```
