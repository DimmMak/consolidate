---
name: consolidate
domain: general
version: 0.1.1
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
.consolidate FILE1 FILE2 FILE3       → batch consolidate (stop-on-validation-fail)
.consolidate modes/                  → all .md files in a directory (recurse 1 level)
.consolidate FILE --target 50        → aim for ~50 lines
.consolidate FILE --dry-run          → show diff, don't write
.consolidate FILE --force-critical   → override CANNOT_CONSOLIDATE (requires confirm)
```

**Default target:** ~50% line reduction OR ~50 lines, whichever is more conservative.

**Shell-glob handling:** expand globs via Python's `glob` module inside the skill, NEVER pass through shell. This avoids allowlist friction per `feedback_bash_allowlist_friendly`.

**Batch failure mode:**
- Pre-flight check failure on ANY file → abort entire batch (stop-on-fail)
- Per-file validation failure (CANNOT_CONSOLIDATE, already_optimal) → skip that file, continue batch
- Rejection (info loss) on ANY file → write completed files, skip remaining, emit summary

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
| **Dates in any format** (`2026-04-20`, `Q1 2026`, `v2026-04-20`) | Audit trail — never round or drop |
| **Exact numerical values** (prices, percentages, counts) | Never round `34.61` to `~35`; specifics matter |
| **Numbered list ordinals** (`1.`, `2.`, `3.`) | Order is semantic — sequence is info |
| **HTML comments** (`<!-- -->`) | Often load-bearing metadata (changelog pointers, version flags) |
| **Version markers** (`v0.1.0`, `v2026-04-20`) | Audit trail — never drop or aggregate |

**The test:** after consolidation, could you reconstruct the original's INFORMATION (not wording) from the consolidated version? If yes, it passed. If no, you dropped something critical — restore it.

---

## 🛑 CANNOT_CONSOLIDATE LIST (refuse with explicit message)

Some files are structurally too load-bearing to compress safely. Skill REFUSES these with:

```
🛑 <file> is in the CANNOT_CONSOLIDATE list. Manual editing only.
Reason: <category-specific reason>
```

**Blacklist:**

| 🟣 Pattern | 🟣 Reason |
|---|---|
| `MEMORY.md` | Root index — compressing this breaks all skill behavior |
| `*/SKILL.md` (any skill's SKILL.md) | Skill contract — frontmatter and behavior rules are non-compressible |
| `user_*.md` files | Danny's identity context — every sentence is earned |
| `CHANGELOG.md` files | Audit trail — must remain verbatim |
| Files with `schema_version` in frontmatter | Data contracts |
| Files inside `.git/` | Version control internals |

**Override only on explicit `--force-critical` flag**, which requires user confirmation in the response.

---

## ✅ PRE-FLIGHT VALIDATION (must pass before any consolidation)

Before touching a file, run these checks in order. First failure aborts with specific message:

```
1. File exists?            → else: ⚠️ File not found: <path>
2. File is .md / .markdown? → else: ⚠️ Non-markdown file, skip
3. File is non-empty?       → else: ⚠️ Empty file, nothing to consolidate
4. File in CANNOT_CONSOLIDATE list?  → else continue; if yes: 🛑 refuse
5. File in a git repo?      → else: ⚠️ Non-git directory, forcing --dry-run mode
6. File already ≤50 lines AND ≥80% info density?  → ✅ already optimal, skip write
```

Batch mode: validate ALL files upfront; if any fail checks 1-3, abort entire batch (stop-on-fail). Checks 4-6 are per-file (skip just that file, continue batch).

---

## 📋 METHODOLOGY (4 steps per file)

1. **Read** the target file fully. Run pre-flight checks. Count lines and chars BEFORE.
2. **Identify** bloat patterns (see table above). Mark them. If nothing found → ✅ already optimal, skip.
3. **Rewrite** preserving the NEVER-DROP list. Inline where possible, table-ify where compression-friendly.
4. **Report** before/after stats, log to audit trail, and write to disk.

---

## 📜 AUDIT TRAIL (log every run)

Every consolidation run appends one line to `data/consolidation-log.jsonl`:

```json
{
  "schema_version": "0.1",
  "run_at": "2026-04-20T22:30:00Z",
  "files": ["path/to/file1.md", "path/to/file2.md"],
  "stats": [
    {"file": "file1.md", "lines_before": 146, "lines_after": 48, "reduction_pct": 67.1, "status": "ok"},
    {"file": "file2.md", "lines_before": 40, "lines_after": 40, "reduction_pct": 0.0, "status": "already_optimal"}
  ],
  "dry_run": false,
  "forced_critical": false
}
```

This enables:
- Reproducibility — "which files have I already consolidated?"
- Pattern detection — files consistently needing re-consolidation = bloat rot
- Rollback auditing — paired with git, every change is traceable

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

**Status values:**
- ✅ `ok` — info preserved, compression achieved
- ✅ `already_optimal` — file too dense to compress further, no write
- ⚠️ `review_needed` — reduction >70% suggests possible over-compression, flag for human review
- 🛑 `refused` — file in CANNOT_CONSOLIDATE list
- 🔴 `rejected` — info loss detected, DO NOT WRITE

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
| `.mode summarizer` | **Boundary:** summarizer is LOSSY compression for human reading (drops details, picks highlights). `.consolidate` is LOSSLESS expression-compression (keeps all info, just says it shorter). Use summarizer for "tell me the gist"; use consolidate for "make this file denser." |

---

## 🧬 One sentence

> **`.consolidate` takes bloated markdown and returns dense markdown — ~50% line reduction with 100% info retention — by compressing expression (inline rules, table-ify lists, drop redundant prose) while preserving the NEVER-DROP list (links, principle refs, exact phrasings, code blocks, frontmatter, one-sentence blocks) and reporting before/after stats so every consolidation is auditable and reversible via git.**
