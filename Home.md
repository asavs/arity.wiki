# gorkbot

The question underneath the question: **do models have real, distinct role-affinities, and if so, what does it take to give one a body?**

Not: which vendor's multi-agent product to adopt. Every option surveyed so far — Grok Bot, Hermes Bot Mode, Buzz, omp's role system — solves a piece of this, but none of them *is* this. They're a parts bin, not a blueprint.

## The shape of it

```mermaid
flowchart TD
    A[Distill a persona] --> B[Give it a body]
    B --> C[Let it run]
    C --> D[Observe]
    D -->|feeds back| A
    C -.-> E[Red phone: persona signals for help]
    B -.-> F[Multiple bodies, coordinating]
```

## Code

- `gorkbot.py` — v0, one module, ~770 lines. Every seam is a class; the harness is a loop
  around `POST /chat/completions`; no fakes. `python gorkbot.py demo` plays S1, S3, S7, S36,
  S39 against whatever seats your env has keys for. Records land in `.gorkbot/store/*.jsonl`.

- `impl/` — the same brief given to five houses (Codex, Antigravity ×2, Claude Code, omp),
  each in its own directory; `impl/SCORECARD.md` has the validity gate, the blind judge, the
  context owner's account, where they disagree, and the cherry-pick list. `glean.py` measures.

## Pages

- [[axioms]] — the high-level statements, in Asa's words, confirmed one at a time. **Start here.**
- [[trial]] — what every A/B/C test is: subjects, parent, judge, archivist; the nine steps; the rules from doing it once
- [[method]] — the ladder: stories → machinery → methods → rungs (diagram, English, pseudocode, Python, C)
- [[core]] — what the core is by its five verbs, which are projects (brokie, cocktail, megaminds), which are plugs, and the thin original part: composer + continuity + many-kernels-per-task
- [[components]] — core vs plugs, nine parts, what's already built
- [[methods]] — the inventory: 44 methods extracted from S01–S13, the five that are the spine, what no story demands
- [[spine]] — the five spine methods at rungs 0–2: diagram, English, pseudocode; where the four seams fall out
- [[tier-two]] — six methods the spine calls, same three rungs: cold_cost, cadence, probe, write_entry, write_report, rank
- [[user-stories]] — 38 Tuesday moments, each tagged with the axioms it exercises; nine pressures flagged
- `stories/` — S01–S13 as design-fiction documents (scene + machinery + gaps + questions), written by the staff
- [[research/2026-08-27-staff-scorecard]] — first role-scoped eval: Codex vs Antigravity on "write a user story," deterministic + blind-judged
- [[staff-conventions]] — how the voice calls Codex / Antigravity / omp non-interactively
- [[research/2026-08-28-orchestrator-field-notes]] — the kernel's own report from the night it was the core: what each verb felt like, ten places a machine should have done it, what surprised it
- [[research/2026-08-28-the-humanity-stack-survey]] — the stack survey across five seams: what humanity built, the female joins, replaceability, language choices, and prompt cache math
- [[the-geometry-of-arity]] — spirals, flowers, phyllotaxis, Vogel's model, the golden ratio, and the arity ladder ($0 \to 1 \to 2 \to 3 \to \text{Fibonacci} \to n$)
- `research/` — raw staff reports, dated, by staffer
- [[what-i-want]] — first-draft map, seven layers; partly superseded by the axioms
- [[first-run]] — the concrete first experiment: pi on a snapshot VM, empty prompt, watch for a day
- [[the-question]] — is role-affinity real, or is it us projecting onto autocomplete?
- [[the-body]] — what a persona needs to actually run: isolation, a minimal toolset, whose machine it's on
- [[parts-bin]] — what's already built (by Asa or others) that's worth borrowing pieces from, and what isn't
- [[open-questions]] — the tensions not yet resolved

This is a working home page — add to it as it gets clearer. Don't treat any page here as settled.
