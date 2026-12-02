# Cheat Sheet & Downloadable Study Guide Template

Use **Part A** for the in-chat end-of-session recap.
Use **Part B** when the user opts to save the downloadable Markdown file (`.sys-me/guides/<module-slug>-<YYYY-MM-DD>.md`, appending `-2`, `-3`, etc. if a guide for that module/date already exists).

### Diagram Rules
- Draw the **actual path taught in this session**—never paste a generic `UI -> API -> DB` boilerplate.
- Use `flowchart LR` / `flowchart TD` for ownership and branching; use `sequenceDiagram` when ordering or async handoffs matter.
- Label meaningful edges and include a **failure/error branch** if the quiz covered one.
- Always quote node labels containing parentheses, brackets, or special characters (e.g., `handler["POST /items (saveHandler)"]`). Never use HTML tags inside labels.
- Always include a short **Plain-Text Flow Trace** right below the Mermaid block so the recap is readable in clients that display Mermaid as plain text.

---

## Part A: In-Chat End-of-Session Cheat Sheet

````markdown
## Session Cheat Sheet: <Module or Scope Name>

**Mode:** <Module Deep-Dive | Review | Diff/PR (`base..head`) | Architecture Drift>  
**Level:** <Vibecoder | Intermediate | Professional>  
**Result:** <N> concepts attempted — <X> `first try`, <Y> `verified after teaching`, <Z> `revisit`

### Data & Control Flow
```mermaid
flowchart LR
  %% Replace with the actual path traced in this session.
  %% Label meaningful edges and include a failure branch if covered.
```

**Plain-Text Flow Trace:**
1. `<Entry point (path:line)>` -> `<Next step>`
2. `<Validation / branch>` -> on failure: `<Error path>`
3. `<Core action / persistence>` -> `<Response / side effect>`

### Key Files to Remember
- `path/to/file.ts:14` — One-line responsibility.
- `path/to/other.ts:28` — One-line responsibility.

### Key Takeaways
- Bullet 1
- Bullet 2

### Revisit List
- **<Topic>** — Brief reminder of the right mental model.

### Suggested Next Step
- **<Next Module or Mode>** — Why it connects naturally to what you just learned.
````

---

## Part B: Downloadable Markdown Study Guide (`.sys-me/guides/<module-slug>-<YYYY-MM-DD>.md`)

Use **relative file links** (e.g., `[save.ts:14](../../src/routes/save.ts#L14)`) so the exported guide stays portable across machines. Include everything from Part A **plus** a full Q&A recap.

````markdown
# sys-me Study Guide: <Module or Scope Name>

- **Project:** <Project Name>
- **Date:** <YYYY-MM-DD>
- **Mode:** <Module Deep-Dive | Review | Diff/PR (`base..head`) | Architecture Drift>
- **Level:** <Vibecoder | Intermediate | Professional>
- **Result:** <N> concepts attempted — <X> `first try`, <Y> `verified after teaching`, <Z> `revisit`

---

## 1. Overview
2–4 sentences summarizing what this module/scope owns, what it depends on, and what depends on it.

## 2. Data & Control Flow
```mermaid
flowchart LR
  %% Actual path traced in this session.
  %% Quote labels with parentheses/brackets; no HTML tags.
```

### Plain-Text Flow Trace
1. `<Entry point>` -> `<Next step>`
2. `<Branch / check>` -> on failure: `<Failure path>`
3. `<Outcome / side effect>`

## 3. Key Files & Responsibilities
| File | Role |
| :--- | :--- |
| [`src/path/file.ts`](../../src/path/file.ts) | Responsibility |

## 4. Session Q&A Recap
> Everything discussed during this session, distilled for quick review.

### Q1: <Question summary> (`first try` | `verified after teaching` | `revisit`)
- **Your answer:** <Concise summary of what the user said>
- **Key insight:** <Accurate architectural explanation grounded in the repo>
- **Evidence:** [`src/path/file.ts:14`](../../src/path/file.ts#L14) *(traced in code / asserted by test / inferred)*

*(Repeat for each attempted question and transfer follow-up.)*

## 5. Revisit List & Mental Models
- **<Topic>**: <Clear 1–2 sentence mental model to lock it in>

## 6. Suggested Next Steps
- **Next module/mode:** <Name> — <Why it's the best follow-up>
````
