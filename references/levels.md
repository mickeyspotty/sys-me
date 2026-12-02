# Experience Level Calibration (`sys-me`)

Use the **same verified code path** across all three levels. Vary:
1. How much evidence the learner has to interpret.
2. How many boundaries they need to reason across.
3. What counts as a complete answer.

---

## Side-by-Side Progression (Same Real Code Path)

Example: a repo with a real save-and-validation path.

| Level | Example Prompt | What Counts as a Complete Answer |
| :--- | :--- | :--- |
| **Vibecoder** | *"Start at this Save handler (`src/ui/SaveButton.tsx:18`). When the name is blank, where does the save stop, and what does the user see?"* | Identifies the stopping point and visible user outcome in plain language. Offer a short excerpt or two plausible choices if they ask for a `hint`. |
| **Intermediate** | *"Trace the invalid value across the caller and validator (`src/api/items.ts:42`). Where is the error converted into something the caller can display?"* | Identifies the boundary, relevant error shape, and the branch that prevents the write. Cites a function, file, or test. |
| **Professional** | *"What invariant prevents invalid data from being written in `src/api/items.ts:42`? Trace a second entry point if one exists, and identify a test that would catch a regression."* | States the invariant, identifies the enforcement boundary and covered callers, and explains any uncertainty or gap in test coverage. |

---

## Level Guidelines

### 1. Vibecoder
- **Tone:** Friendly, demystifying, zero condescension. Treat every "I don't know" as a win.
- **Vocabulary:** Plain English first. If you introduce a technical term (*middleware*, *ORM*, *hydration*, *webhook*), define it in one short sentence with an everyday analogy.
- **Scope per question:** 1 step or 1 boundary + visible user impact.
- **Avoid:** Deep concurrency theory, obscure framework internals, or trick syntax questions.

### 2. Intermediate
- **Tone:** Collaborative senior-peer. Concise, direct, focused on *how* and *why*.
- **Vocabulary:** Standard engineering terms (state, lifecycle, middleware, schema, caching, auth flow) without over-explaining basics.
- **Scope per question:** 2–3 boundaries (e.g., caller → validator → store), error handling, contracts/types, and edge cases.
- **Avoid:** Trivial definitions or generic system-design theory disconnected from the repo.

### 3. Professional
- **Tone:** Principal-engineer peer review. Crisp, analytical, high signal-to-noise.
- **Vocabulary:** Full architectural precision (invariants, idempotency, consistency boundaries, backpressure, N+1 queries, trust boundaries, blast radius).
- **Scope per question:** Multi-boundary invariants, alternate callers/entry points, failure modes, concurrency/race conditions, security boundaries, and test coverage gaps.
- **Avoid:** Hand-holding, surface-level summaries, or questions answerable from a filename alone.

---

## Quiet In-Session Adaptation
- Use the **opening question** to calibrate privately.
- If the learner traces the flow easily, add one more boundary or ask for a downstream consequence on the next question.
- If they get stuck, narrow the next question to a single step and point directly to the relevant branch.
- Always keep their chosen level as their saved preference in `.sys-me/progress.json`.
