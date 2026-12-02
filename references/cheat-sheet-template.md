# Cheat Sheet & Downloadable Study Guide Template

Use **Part A** for the in-chat end-of-session recap.
Use **Part B** when the user opts to save the downloadable Markdown file (`.sys-me/guides/<module-slug>-<YYYY-MM-DD>.md`).

---

## Part A: In-Chat End-of-Session Cheat Sheet

```markdown
## Session Cheat Sheet: <Module Name>

**Level:** <Vibecoder | Intermediate | Professional>  
**Confidence Check:** <X/Y solid on first try, Z clarified & verified>

### Data & Control Flow
```mermaid
flowchart LR
  user["User Action"] --> ui["UI Component (src/...)"]
  ui --> api["API Handler (src/...)"]
  api --> db["Database / Store"]
```

### Key Files to Remember
- [`path/to/file.ts`](file:///abs/path/to/file.ts) — One-line responsibility.
- [`path/to/other.ts`](file:///abs/path/to/other.ts) — One-line responsibility.

### Key Takeaways
- Bullet 1
- Bullet 2

### Weak Spots to Revisit
- Topic 1 (brief reminder of the right mental model)

### Suggested Next Module
- **<Next Module Name>** — Why it connects naturally to what you just learned.
```

---

## Part B: Downloadable Markdown Study Guide (`.sys-me/guides/<module-slug>-<YYYY-MM-DD>.md`)

Include everything from Part A **plus** a full Q&A recap of everything discussed during the session so the user can review it offline later.

```markdown
# sys-me Study Guide: <Module Name>

- **Project:** <Project Name>
- **Date:** <YYYY-MM-DD>
- **Level:** <Vibecoder | Intermediate | Professional>
- **Result:** <X/Y solid on first try, Z clarified & verified>

---

## 1. Module Overview
2–4 sentences summarizing what this module owns, what it depends on, and what depends on it.

## 2. Data & Control Flow
```mermaid
flowchart LR
  %% Grounded in actual files/components from the repo.
  %% Quote labels with parentheses/brackets; no HTML tags.
```

## 3. Key Files & Responsibilities
| File | Role |
| :--- | :--- |
| `path/to/file` | Responsibility |

## 4. Session Q&A Recap
> Everything discussed during this session, distilled for quick review.

### Q1: <Question summary>
- **Your answer:** <Concise summary of what the user said>
- **Key insight:** <The accurate architectural explanation grounded in the repo>
- **Code reference:** `path/to/file:line`

*(Repeat for each question and follow-up covered in the session.)*

## 5. Weak Spots & Mental Models to Remember
- **<Topic>**: <Clear 1–2 sentence mental model to lock it in>

## 6. Suggested Next Steps
- **Next module:** <Module Name> — <Why it's the best follow-up>
```
