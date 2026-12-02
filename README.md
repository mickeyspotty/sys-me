# sys-me

An interactive system design and architecture tutor skill for **Codex** and **Antigravity**.

`sys-me` scans your current repository (scaling from single-file scripts to monorepos), grounds every question in traceable code paths, adapts to your experience level (`vibecoder`, `intermediate`, or `professional`), and teaches through a bounded **Quiz → Teach → Verify** loop. Each session ends with a **Mermaid data-flow diagram + plain-text trace** and an **optional downloadable Markdown study guide** containing everything you discussed.

## Features
- **Evidence-backed quizzes**: Every question traces a real call path, config binding, or test—distinguishing code-traced behavior, test assertions, and inferred intent.
- **4 Session Modes**:
  - **Module Deep-Dive** (default) — Focused quiz on one module or high-level overview.
  - **Review Mode** — Spaced repetition (`1 / 3 / 7` day intervals) on past `revisit` or due concepts, re-verified against live code.
  - **Diff / PR Mode** — Before-and-after predictions on your local git diff or a specified branch/PR, tracing into affected callers and tests.
  - **Architecture Drift Check** — Compare a saved `sys-me` guide or doc claim against current code (`confirmed` / `changed` / `unresolved`).
- **Learner Controls**: Reply `hint`, `skip`, `show me`, or `wrap up` at any time.
- **Resilient Persistence (Opt-in)**: Versioned `.sys-me/progress.json` that revalidates saved symbols on resume without wiping progress on every commit, plus unique filenames for same-day Markdown study guides.

## Files
- `SKILL.md` — Core skill instructions (portable across Codex & Antigravity).
- `references/levels.md` — Calibration guide and same-path progression for `vibecoder`, `intermediate`, and `professional`.
- `references/modes.md` — Workflows for Review, Diff/PR, and Architecture Drift modes.
- `references/cheat-sheet-template.md` — Templates for the in-chat cheat sheet and downloadable `.md` study guide.

## Installation

### Project-level (Codex & Antigravity)
Copy this folder into your project's `.agents/skills/sys-me/` directory:
```text
<your-repo>/.agents/skills/sys-me/
├── SKILL.md
└── references/
    ├── levels.md
    ├── modes.md
    └── cheat-sheet-template.md
```

### Global (machine-wide)
- **Antigravity:** `~/.gemini/config/skills/sys-me/`
- **Codex:** `~/.codex/skills/sys-me/`

## Usage
- **Antigravity:** Open a new chat in any project and say *"run sys-me"* or *"use the sys-me skill"*.
- **Codex:** Open a new chat in any project and invoke `$sys-me` (or *"run sys-me"*).

## Smoke-Test Checklist
When testing `sys-me` across hosts, verify:
1. A tiny / single-file repo (doesn't invent fake layers).
2. A monorepo (asks to pick a package/service first).
3. Stale or malformed `.sys-me/progress.json` (continues safely without crashing or overwriting).
4. Early `wrap up` (reports exact attempted count and outcomes).
5. Plain-text client without Mermaid rendering (plain-text flow trace still makes sense).
