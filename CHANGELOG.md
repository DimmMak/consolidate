# CHANGELOG — .consolidate

## v0.1.1 — 2026-04-20 (same-day polish)

**Post-stress-test polish.** Fixes all 10 bugs identified in the same-day forensic stress test.

**Major fixes (4):**
- 🛡️ **NEVER-DROP list expanded** — added 5 new categories: dates, exact numerical values, numbered list ordinals, HTML comments, version markers
- 🛑 **CANNOT_CONSOLIDATE list** — explicit blacklist for mission-critical files (MEMORY.md, SKILL.md files, user_*.md, CHANGELOG.md, schema'd files, .git/) with `--force-critical` override behind user confirmation
- ✅ **PRE-FLIGHT VALIDATION** — 6 checks run before any consolidation (exists, .md ext, non-empty, blacklist, git repo, already-optimal) with specific error messages per failure
- 📜 **AUDIT TRAIL** — every run logs to `data/consolidation-log.jsonl` with schema v0.1 (files, stats per file, dry_run flag, forced_critical flag)

**Moderate fixes (4):**
- 📐 **Batch failure modes defined** — stop-on-validation-fail (aborts batch on check 1-3 failure); skip-and-continue (CANNOT_CONSOLIDATE, already_optimal); write-and-stop (info-loss rejection mid-batch)
- 🔗 **Boundary vs `.mode summarizer` clarified** — summarizer = LOSSY (drops details, picks highlights); consolidate = LOSSLESS (keeps all info, says it shorter)
- ⚪ **"Already compressed" early return** — pre-flight check 6 skips files ≤50 lines AND ≥80% info density with `already_optimal` status
- 🐚 **Shell-glob handling** — expand globs via Python's `glob` module inside the skill (never via shell) per `feedback_bash_allowlist_friendly`

**Minor fixes (2):**
- 📊 **0% reduction output** — new status values: `ok`, `already_optimal`, `review_needed`, `refused`, `rejected`
- 🔒 **Non-git directory handling** — forces `--dry-run` mode automatically with warning

Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>

---

## v0.1.0 — 2026-04-20

**Initial release.** Born from the mode-files-bloat problem: 5 mode files at 140+ lines each after auto-population, with Danny's reaction "damn it's so complicated lol."

- 🎯 **Purpose:** fast semantic consolidation of markdown files
- 📦 **Target:** ~50% line reduction with 100% info retention
- 🔍 **Bloat patterns:** 10 detection rules (redundant prose, explanatory preambles, good/bad example sections, over-nested bullets, etc.)
- 🛡️ **Never-drop list:** links, principle refs, exact rule phrasings, frontmatter, code blocks, one-sentence blocks, version markers
- 📊 **Report format:** before/after line and char counts + preservation audit
- ⚙️ **Default mode:** write-in-place (git-assumed for rollback)
- 🧪 **Dry-run flag:** `--dry-run` shows diff without writing

**Intended first use:** consolidate the 5 mode files in `~/.claude/projects/-Users-danny-Desktop-CLAUDE-CODE/memory/modes/` — each file was generated from a template and has duplicative structure ripe for compression.

**Non-goals for v0.1:**
- Code refactoring (language-specific tools)
- Lossy summarization (that's `.mode summarizer`)
- Multi-file merging
- Auto-application across entire fleet (explicit file targets only)
