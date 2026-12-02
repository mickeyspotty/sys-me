# sys-me

An interactive system design and architecture tutor skill for **Codex** and **Antigravity**.

`sys-me` scans your current repository, lets you pick a specific module (e.g., Interface/UI, API, Auth, Database, Infra), adapts to your experience level (`vibecoder`, `intermediate`, or `professional`), and quizzes you through a **Quiz → Teach → Verify** loop grounded in your actual code. Each session ends with a **Mermaid data-flow cheat sheet** and an **optional downloadable Markdown study guide** containing everything you discussed.

## Files
- `SKILL.md` — Core skill instructions (compatible with Codex & Antigravity).
- `references/levels.md` — Calibration guide for `vibecoder`, `intermediate`, and `professional` modes.
- `references/cheat-sheet-template.md` — Templates for the in-chat cheat sheet and downloadable `.md` study guide.

## Installation

### Project-level (works in both Codex & Antigravity)
Copy this folder into your project's `.agents/skills/sys-me/` directory:
```text
<your-repo>/.agents/skills/sys-me/
├── SKILL.md
└── references/
    ├── levels.md
    └── cheat-sheet-template.md
```

### Global (machine-wide)
- **Antigravity:** Copy this folder to `~/.gemini/config/skills/sys-me/`
- **Codex:** Copy this folder to `~/.codex/skills/sys-me/`

## Usage
Open a new chat in any project and invoke `sys-me` (e.g., *"run sys-me"* or *"/sys-me"*). The agent will map your repo, present its modules, ask for your experience level, and start the session.
