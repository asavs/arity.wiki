---
story: S6
title: "A seat is about to reset"
written_by: codex (default model, default effort)
date: 2026-08-27
status: draft
---

## Scene

At 4:02 p.m., QUOTA notices that the Gemini Advanced seat assigned to the `asas-main` Google project will reset at 5:00. Its best estimate says 40 percent of the current allowance remains. Nothing is wrong. No alarm sounds. An hour of paid-for capability is simply about to disappear unused.

QUOTA examines the staff’s live work.

MARA, the researcher, is comparing three authentication libraries. She has finished collecting sources but has not begun synthesis. Her current Claude Opus 4.1 kernel has a short, disposable prefix and no tool calls in flight. Gemini 3.1 Pro has tested within two points of Opus on MARA’s synthesis rubric. QUOTA asks MARA for her kernel report, gives the report and source bundle to a fresh Gemini kernel, and recasts her. MARA keeps her name, task, and memory; only the model holding the role changes (axioms 2, 3, 9).

PATCH, a builder, has just completed a test run and is about to diagnose six failures. GPT-5.6 Sol is the usual choice, but the next phase is separable from the code-writing phase and Gemini 3.1 Pro has strong evidence on this repository’s debugging tasks. PATCH closes the current kernel cleanly, records the commit and failing tests, and resumes on Gemini at high effort (axioms 3, 7).

LARK, a librarian, is processing a queue of vendor pages. QUOTA recasts only the seven pages that have not yet been opened. Her in-progress page stays with its original kernel until the extraction transaction commits; afterward, the remaining queue moves to Gemini at medium effort.

Then QUOTA considers IVO, the architect. IVO is midway through a design argument on Claude Opus 4.1, with a 96,000-token prefix still warm inside an Anthropic workspace. Recasting would discard the cache, repeat an expensive reading pass, and put a model with weaker measured architectural aptitude into the most consequential part of the task. IVO refuses the offer. QUOTA agrees. “Use quota before reset” is an axis of casting, not permission to make the work worse (axioms 3, 7).

At 4:58, the Gemini kernels finish their current atomic steps. PATCH completes a diagnosis; MARA delivers a cited comparison; LARK clears six pages and leaves the seventh checkpointed. QUOTA does not manufacture filler to consume the last few percent. At 5:00, the seat resets. New work is cast normally again, using aptitude, cache state, effort, and the replenished allowance.

Asa sees none of this. At dinner, he calls THE VOICE and asks, “Did we waste anything today?”

“Almost nothing,” it says. “We used the expiring Gemini capacity on three well-matched jobs. IVO stayed on Claude because moving him would have cost more than it saved. About three percent expired unused; there was no honest work worth forcing through it.”

## The machinery

QUOTA maintains a ledger for every spendable seat: provider, subscription or API billing mode, account, project or workspace, models available, estimated allowance remaining, reset time, confidence, and the evidence behind each estimate. This is local infrastructure under Asa’s control where practical (axiom 5). It exists because provider routing products do not provide this closed loop: as the research attached to axiom 3 notes, nobody verified performs quota-reset-aware seat selection across providers.

The cleanest signal is an official usage endpoint, when one exists and actually reflects the relevant limit. API billing data may disclose token spend while saying nothing useful about a Gemini Advanced, Claude Max, or ChatGPT subscription message cap. QUOTA therefore uses a hierarchy of evidence. First come documented quota and billing APIs. Next come provider account pages, read through a dedicated authenticated browser session with the displayed percentages, warning banners, and reset text parsed into structured observations. Then come response headers, rate-limit errors, CLI status output, and provider messages such as “limit resets at 5:00 p.m.” Finally, where providers expose no stable number, QUOTA estimates a latent allowance from observed prompts, token counts, model choice, throttling events, and previous reset cycles.

Every observation retains its source and timestamp. A scraped “40% remaining” is not silently promoted into fact; it might be recorded as `0.40 ± 0.06`, reset `17:00 ± 5m`, derived from the Gemini account page three minutes ago. Conflicting signals lower confidence and make the router conservative. QUOTA continually calibrates estimates against the moment throttling begins and the moment capacity returns. Subscription quota and API dollars remain distinct currencies, with API prices used only as a reference for comparing opportunity cost (axiom 7).

“Reasonably can” is a constrained decision, not a mandate to maximize Gemini tokens. For every pending work unit, the caster scores three things named in axiom 3: provider opportunity, model aptitude, and effort. Provider opportunity rises as estimated unused quota grows and reset time approaches. Aptitude comes from release evidence and, more importantly, the staff’s A/B/C results on Asa’s own recurring tasks: Gemini 3.1 Pro may be acceptable for source synthesis and repository diagnosis while Claude Opus 4.1 remains preferred for architecture. Effort selects the cheapest reasoning level likely to clear the task’s quality threshold; expiring quota does not justify high effort when medium is sufficient.

Before that score can act, hard constraints apply. The model must support the task’s tools, context length, modality, and required reliability. The expected quality must remain above the role’s threshold. The work must have a safe handoff boundary: an unopened document, a completed test run, a committed patch, or another atomic checkpoint. A kernel is never severed merely because a reset clock is red.

Cache economics are the strongest veto. A kernel’s effective identity includes provider, endpoint, model, workspace or project, session key, and exact prefix. Rotating seats mid-kernel is allowed only within a verified shared cache boundary—an Anthropic workspace or Gemini project—and only when the endpoint actually preserves the prefix cache (axiom 7). Moving IVO from Anthropic to Gemini necessarily starts cold. QUOTA compares the expiring capacity recovered with the latency, token cost, and quality risk of rebuilding that context. It also considers the task’s rhythm: Anthropic’s short sliding window is a poor home for sporadic work, while a paid Gemini explicit cache may fit it better (axiom 7).

At the reset boundary, QUOTA stops treating the old allowance as scarce-to-expire and verifies replenishment rather than assuming it. Kernels already running are not killed. Eligible Gemini kernels may continue if aptitude and cache value still justify them; otherwise they finish an atomic step, write a first-person report, and yield the role to a better kernel. If the observed reset is late, the ledger updates its estimate and routing remains conservative.

The archivist—Claude Opus 5 in the intended casting—then records both work and spend. For each kernel it stores the seat, provider, model, effort, estimated input and output tokens, cache reads and writes, subscription-quota units or API cost, start and end times, reset opportunity consumed, and why the cast changed. It links that impartial account to the kernel’s own report without confusing the two (axiom 9). The daily record can therefore answer Asa’s question plainly: capacity used productively, capacity expired, cache value preserved or discarded, work recast, work declined, and the counterfactual cost of each choice.

## What this story demands that doesn't exist yet

- A cross-provider seat ledger that can reconcile APIs, authenticated usage pages, headers, CLI output, throttling events, and inferred reset cycles with explicit confidence.
- A quota-reset-aware caster combining expiring allowance with role-specific aptitude evidence and effort selection (axiom 3).
- A kernel handoff protocol with atomic checkpoints, first-person reports, and enough state to resume without pretending caches move across providers (axioms 7, 9).
- A verified cache-boundary registry for each provider, endpoint, model, workspace or project, and seat combination.
- An archivist schema that joins subscription quota, API-equivalent cost, cache economics, casting rationale, and completed work into one auditable daily account (axiom 9).

## Open questions

- How should QUOTA value uncertain subscription capacity when providers change caps dynamically or refuse to display a percentage?
- What measured quality loss is acceptable when consuming capacity that would otherwise expire?
- Should a reset ever justify pre-empting low-priority work, or only influence new work and natural checkpoints?
- How much unused quota is healthy evidence of restraint rather than waste?
