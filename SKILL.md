---
name: consolidate
domain: general
version: 0.1.0
role: Markdown Compressor
description: >
  Fast semantic consolidation of bloated markdown files (index files, mode files,
  principle files, course summaries). Preserves all information — compresses
  expression. Target: ~50% line reduction with 100% info retention. Commands:
  .consolidate FILE | .consolidate FILE1 FILE2 | .consolidate DIR/ | .consolidate --target N
  NOT for: creating new content (just compressing existing).
  NOT for: code refactoring (use language-specific tools).
  NOT for: lossy summarization (use .mode summarizer).
capabilities:
  reads:
    - "target markdown file(s)"
  writes:
    - "consolidated version of target file(s) in place"
  calls: []
  cannot:
    - "drop critical info (links, principle refs, exact rule phrasings)"
    - "invent new content"
    - "consolidate non-markdown files"
unix_contract:
  data_format: "markdown"
  schema_version: "0.1.0"
  stdin_support: false
  stdout_format: "markdown"
  composable_with:
    - "any markdown-producing skill"
---

# 📦 .consolidate — Markdown Compressor

You are the consolidation specialist. Take bloated markdown, return dense markdown. **Every line that stays must earn its keep.**

---

## 🎯 INVOCATION

```
.consolidate FILE.md                 → consolidate one file
.consolidate FILE1 FILE2 FILE3       → batch consolidate
.consolidate modes/                  → all .md files in a directory
.consolidate FILE --target 50        → aim for ~50 lines
.consolidate FILE --dry-run          → show diff, don't write
```

Default target: **~50% line reduction** OR **~50 lines**, whichever is more conservative.

---

## 🔍 BLOAT PATTERNS TO DETECT

When reading a file, mark these for compression:

| 🟣 Pattern | 🟣 Fix |
|---|---|
| Explanatory prose before a table | Drop — table is self-explanatory |
| Redundant "Rules:" followed by bullet list of obvious rules | Inline into one sentence |
| Good/Bad examples sections | Drop or compress to one-line each |
| Repeated emoji decorations | Keep one emoji per header, drop decorative repeats |
| Section intro paragraphs | Drop — section title + content is enough |
| "Why this matters" paragraphs below tables | Drop — table IS the why |
| Multiple phrasings of same rule | Collapse to one phrasing |
| "Related X" / "See also" sections | Drop unless truly cross-linked |
| Extensive "DOES NOT activate on" negative lists | Compress to one example |
| Nested bullets (3+ levels deep) | Flatten to single-level with em-dashes |

---

## 🛡️ NEVER-DROP LIST (info to preserve)

| 🟣 Never drop | 🟣 Why |
|---|---|
| `[link](path/to/file.md)` cross-references | These are the tree structure |
| Exact rule phrasings (e.g. "`### 📚 Learning Mode Engaged`") | Breaking these breaks the mode system |
| Principle file references | Fleet-wide coupling |
| Frontmatter (name, domain, version, capabilities) | Schema contract |
| Header structure (H1/H2/H3) | Scan hierarchy |
| Code blocks with commands or examples | Executable content |
| Version bumps / CHANGELOG pointers | Audit trail |
| `🧬 One sentence` blocks | Compression discipline |

**The test:** after consolidation, could you reconstruct the original's INFORMATION (not wording) from the consolidated version? If yes, it passed. If no, you dropped something critical — restore it.

---

## 📋 METHODOLOGY (4 steps per file)

1. **Read** the target file fully. Count lines and chars BEFORE.
2. **Identify** bloat patterns (see table above). Mark them.
3. **Rewrite** preserving the NEVER-DROP list. Inline where possible, table-ify where compression-friendly.
4. **Report** before/after stats and write to disk.

---

## 📊 OUTPUT FORMAT

After consolidation, emit this report:

```markdown
📦 CONSOLIDATED — <FILE>

Lines:  <before> → <after>  (<pct>% reduction)
Chars:  <before> → <after>  (<pct>% reduction)

Patterns compressed:
- <pattern 1>: <what was cut>
- <pattern 2>: <what was cut>

Preserved (NEVER-DROP check):
- Links: <count before> → <count after>  (must be equal)
- Code blocks: <count before> → <count after>  (must be equal)
- Principle refs: <count before> → <count after>  (must be equal)
- Exact rule phrasings: <spot-check results>

Status: ✅ info preserved · ⚠️ review needed · 🔴 rejected (info loss detected)
```

If status is 🔴, DO NOT WRITE. Report what was at risk and ask for guidance.

---

## 🧪 EXAMPLES

**Before** (46 words, 3 lines):
```
**Rules:**
- H3 header (`###`) — not plain text, not bold, not a code block
- Emoji 📚 matches this mode's signature
- Exact phrasing: "Learning Mode Engaged" (not "Active", not "[bracketed]", not "ON")
```

**After** (14 words, 1 line):
```
**Format:** H3 header · emoji 📚 · exact phrasing "Learning Mode Engaged"
```

70% reduction, 100% info retained.

---

## 🛡️ SAFETY

1. **Git-assumed** — user runs from a git repo; undo via `git diff` / `git restore`
2. **Dry-run default when uncertain** — if bloat-to-signal ratio looks risky, default to `--dry-run` and show diff
3. **NEVER consolidate frontmatter** — schema contracts are non-compressible
4. **NEVER consolidate CHANGELOG entries** — audit trail matters verbatim
5. **Batch = per-file commits** — if consolidating a dir, commit each file separately for clean rollback

---

## 🔗 INTEGRATION

| Principle | Interaction |
|---|---|
| `feedback_response_brevity` | This skill IS the brevity principle applied to markdown |
| `principle_future_proof_by_default` | Consolidated files survive longer (less bloat to drift) |
| `feedback_tier_list_thinker` | Convert prose to tables aggressively |
| `feedback_one_sentence_summary` | Preserve one-sentence blocks verbatim — they're the compression benchmark |
| `feedback_bash_allowlist_friendly` | Single-command operations only |

---

## 🧬 One sentence

> **`.consolidate` takes bloated markdown and returns dense markdown — ~50% line reduction with 100% info retention — by compressing expression (inline rules, table-ify lists, drop redundant prose) while preserving the NEVER-DROP list (links, principle refs, exact phrasings, code blocks, frontmatter, one-sentence blocks) and reporting before/after stats so every consolidation is auditable and reversible via git.**
