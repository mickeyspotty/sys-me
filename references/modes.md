# Session Modes (`sys-me`)

All modes reuse the same evidence-backed quiz loop (`Quiz -> Teach -> Verify`), learner controls (`hint`, `skip`, `show me`, `wrap up`), and end-of-session cheat sheet.

---

## 1. Review Mode (Spaced Repetition)

**When to use:** The user invokes Review Mode, or `.sys-me/progress.json` has concepts marked `revisit` or with `nextReviewDate <= today`.

### Workflow
1. Read `.sys-me/progress.json` and select due or `revisit` concepts (default: 3–5 concepts).
2. **Re-verify live evidence first**: Before quizzing a concept, check its saved `evidence` paths/symbols in the current repo.
   - If the file or symbol moved/changed, update the evidence from the live code and note that the code evolved since the last session.
   - Do **not** wipe progress just because new commits exist; only revalidate affected concepts.
3. **Vary the scenario**: Ask a fresh retrieval or transfer question on the same concept rather than repeating the exact old prompt word-for-word.
4. **Update spaced-repetition schedule** (if the user opts to save progress):
   - `revisit` → `nextReviewDate`: **+1 day**
   - `verified after teaching` → `nextReviewDate`: **+3 days**
   - `first try` → `nextReviewDate`: **+7 days** (or double the previous interval if already recalled on `first try`)

---

## 2. Diff / PR-Scoped Mode

**When to use:** The user wants to make sure they truly understand a local working-tree diff, a commit range (`base..head`), or a PR.

### Workflow
1. Determine the **comparison basis**:
   - Default to uncommitted local changes (`git diff` + untracked files), or use the user-specified `base..head` / branch / PR.
   - If there are no local changes, ask the user for a branch, commit range, or PR to compare.
2. **Trace beyond the diff**:
   - Read the changed hunks, then follow at least one affected caller, downstream consumer, test, or config boundary **outside** the diff.
3. **Quiz with before-and-after predictions**:
   - *"Before this change, calling `X` did A. After this diff, what happens when `Y` is passed?"*
   - *"Which caller or test outside the diff is affected if `Z` throws?"*
4. **Include the comparison basis** (e.g., `main..HEAD` or `working tree vs HEAD`) at the top of the end-of-session cheat sheet and exported Markdown guide.

---

## 3. Architecture Drift Check

**When to use:** The user wants to verify whether a previously saved `.sys-me/guides/*.md` diagram or a project architecture doc (`README.md`, `ARCHITECTURE.md`, etc.) still matches the live codebase.

### Workflow
1. Pick **one module** or one saved guide/doc section so it is practical to trace the full code path.
2. Extract 3–6 concrete claims or diagram edges (e.g., *"Requests pass through `rateLimit` before `authMiddleware`"*, *"Worker writes results to `jobs` table"*).
3. Trace each claim in the live codebase and classify it as:
   - **`confirmed`** — Matches current code (cite `path:line`).
   - **`changed`** — Code now behaves differently (cite `path:line` and explain what drifted).
   - **`unresolved`** — Depends on runtime config, external service, or dynamic wiring not verifiable statically.
4. Quiz the user on the **changed** or **high-risk** edges first, then present a drift summary table and an updated Mermaid diagram in the cheat sheet.
