# Method

How this wiki turns into a system. Pretend none of the apps exist — no pi, no omp, no Slack,
no Sendblue. Then:

1. **Stories.** Imagine the system in action. (`user-stories.md`, `stories/`)
2. **Under the hood.** For each story, what is the system actually doing while it happens.
   (the `## The machinery` section of each story doc)
3. **Methods.** Break the machinery into named methods. Dedupe across stories — the same
   method shows up in many. (`methods.md`)
4. **Rungs.** Describe each method at increasing resolution, one rung at a time, never
   skipping:

   | Rung | Form | What it must answer |
   |---|---|---|
   | 0 | **Diagram** | who calls it, what it touches, what it returns |
   | 1 | **English** | one paragraph a stranger could act on |
   | 2 | **Pseudocode** | control flow and data shape, no language |
   | 3 | **Python** | runs; tests against the story that demanded it |
   | 4 | **C** | (or Rust) only where the Python is too slow or must live in a hot path — a guardrail check, a cache-identity hash, a keepalive timer |

Rules:

- A method exists only if a story demands it. No method without a story; no story without a
  method.
- A rung is filled only after the one above it. Pseudocode with no English above it is a
  smell.
- The apps come back at the end, as plugs (axiom 12): once a method is at rung 2, ask whether
  pi / omp / Slack already implements it. If yes, it's a plug behind a seam. If no, rung 3.
- The archivist keeps the rungs honest: each method page records which story tested it and
  which rung is current.

Where things stand: rungs 0–1 exist informally for nine components (`components.md`). Rung
2 exists for some. Step 3 — the method inventory — has not been done. That's next.
