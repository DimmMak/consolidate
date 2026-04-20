# 📦 .consolidate

Fast semantic consolidation of bloated markdown. ~50% line reduction with 100% info retention.

## Invoke

```
.consolidate FILE.md
.consolidate FILE1 FILE2
.consolidate DIR/
.consolidate FILE --dry-run
```

## What it does

Takes bloated markdown (redundant prose, over-nested bullets, unnecessary example sections) and returns dense markdown that preserves:

- All cross-reference links
- All principle references
- All exact rule phrasings
- All code blocks
- All frontmatter
- All `🧬 One sentence` compression blocks

## What it doesn't do

- Create new content (just compress existing)
- Refactor code (use language tools)
- Lossy summarization (use `.mode summarizer`)

See `SKILL.md` for the full methodology.
