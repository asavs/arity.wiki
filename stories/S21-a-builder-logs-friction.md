---
story: S21
title: "A builder logs friction and keeps going"
written_by: codex (default model, default effort)
date: 2026-08-28
status: draft
---

## Scene

INT. BUILDER KERNEL — AFTERNOON

A tool burst is underway.

Six calls fan out: schema inspection, fixture generation, two test shards, documentation lookup, patch validation.

Five return.

The sixth hangs.

`OPENROUTER 429`
`rate limit exceeded`
`retry-after: 38`

The BUILDER reads the failure envelope. Same endpoint. Same machine. No corrupted write. Four independent calls remain usable.

BUILDER  
Rate-limited, not blocked.

It does not retry.

It does not widen credentials.

It does not stop the task.

A single permitted action passes the role gate:

`redphone.post(#friction/private, "FR-2026-08-27-1842 | OpenRouter 429 during 6-call tool burst on gorkbox; retry-after=38s; continuing serial on direct seats.")`

The line appears in `#friction`.

The BUILDER marks the failed shard deferred, collapses the remaining fan-out into a queue, and sends the next lookup through the already-warm GPT-5.6 Terra kernel.

A fixture finishes.

The BUILDER applies the patch.

In `#friction`, a thread opens beneath `FR-2026-08-27-1842`.

RESPONDER BOT  
Match: `FR-2026-08-19-0917` — resolved on this machine. OpenRouter’s burst limiter counted parallel tool-backed requests per upstream route. Last fix: cap this route at 3 in flight; spill excess to direct provider seats; do not immediate-retry a 429. Resolution held for 11 runs. Rule candidate: `router.openrouter.max_inflight.gorkbox = 3`.

The BUILDER reads the reply without yielding the task.

BUILDER  
Prior resolution fits observed shape.

It adjusts the task-local scheduler to three OpenRouter calls maximum. The change is reversible and scoped to the current run.

Tests continue through direct seats.

A delayed documentation lookup is no longer needed; the local schema answered the question.

The final shard passes.

The BUILDER posts one reply in the friction thread:

`FR-2026-08-27-1842 resolved-by=FR-2026-08-19-0917 outcome=continued-no-retry candidate-rule-confirmed`

The thread seals its identifiers into the searchable friction index.

The BUILDER writes its report.

BUILDER  
I hit one OpenRouter 429 during a six-call burst. I logged it once, continued through serial and direct-seat work, reused the prior machine-specific resolution, and finished the patch. No work was lost. The three-in-flight limit reproduced as sufficient.

The RESPONDER BOT adds no celebration, no summary, no interruption.

It marks the match confirmed.

The task ends green.

## The machinery

The 429 is friction, not an escalation. The BUILDER invokes the previously storyless mid-task operation `k.turn(post(friction, ...))`, realized through `redphone.post(channel, msg)`. The destination has `channel.visibility = private`: only authorized staff kernels can read or reply. This deliberately stretches the red-phone seam. Axiom 10 defines the red phone as a public address for outside problems; S21 needs the same posting primitive behind an inside, private door. That mismatch remains visible rather than pretending axiom 10 already specifies it.

Before posting, `roles.enforce(kernel, action)` checks both destination and payload. The builder may post exactly one bounded diagnostic line: friction id, failure shape, machine alias, retry metadata, workaround, and task state. It may not include prompts, source contents, credentials, raw headers, personal memory, or unrelated logs. It may reply within the resulting thread, but it may neither search arbitrary private channels nor turn friction into a rule. Those denials keep the BUILDER a builder and the RESPONDER a responder: staff roles remain organized by aptitude and bounded responsibility (axiom 2).

The responder’s lookup begins from the friction id and normalized shape:

`provider=OpenRouter / status=429 / phase=tool-burst / machine=gorkbox`.

The durable operation available in the inventory is `tiers.retrieve(tier, query) → records`; S21 specializes it as a responder lookup over resolved `(friction, resolution)` pairs. It returns attributed records, not a dump of channel history. The RESPONDER ranks exact-machine matches first, then endpoint, status, concurrency shape, and recency. Its reply points to `FR-2026-08-19-0917`, states the prior resolution, and includes the evidence that it held for eleven runs. It does not silently alter the builder’s scheduler.

`cast(task, role, convo) → kernel` casts the RESPONDER cheaply and quickly. A GPT-5.6 Luna kernel is the default for this short retrieval-and-match prompt; Gemini 3.x Flash is an eligible alternative when its seat is dying sooner. Claude Fable 5, Claude Sonnet 5, Claude Opus 5, GPT-5.6 Sol/Terra, Gemini 3.x Pro, and Grok 4.x remain candidates for work whose scorecard justifies them, but this response does not warrant their cost or latency. That is per-prompt casting on provider, model, and effort evidence (axiom 3), not a permanent model assignment. `cache.cold_cost(kernel)` applies the axiom-7 table: there is no reason to pay an Opus-sized cold start or preserve a large warm prefix for a tiny sporadic lookup. If a compatible Luna responder kernel is already warm inside the same cache identity, `cast` keeps it; otherwise it spawns a small fresh one (axiom 7).

The BUILDER continues independently. It honors `retry-after`, lowers concurrency locally, and spills eligible work to direct provider seats. A friction post is therefore neither `redphone.handoff` nor `redphone.escalate`: ownership stays with the BUILDER. Two bots cooperate without routing a decision through the front voice, while remaining part of the aptitude-organized staff (axioms 1 and 2).

At completion, `kernel.write_report()` records the BUILDER’s first-person intent, the 429, the workaround, the linked prior resolution, the resulting artifacts, and the identity hash. Later, `archivist.write_entry(dead_kernel)` compares that claim with the immutable trace and writes the impartial account beside it. These remain distinct accounts under axiom 9.

This is a confirmed recurrence, so `archivist.promote(friction → rule)` may propose `router.openrouter.max_inflight.gorkbox = 3`. Promotion is not triggered merely by textual similarity: the second run must finish successfully under the prior remedy, and the archivist must verify both traces. Once verified, the rule becomes a versioned machine-scoped default with provenance back to both friction ids. The original threads remain findable; promotion does not erase the incidents that justified it (axiom 9).

## What this story demands that doesn't exist yet

- A named `friction.responder.lookup(shape, machine) → resolutions` method with exact-machine ranking and confidence.
- A durable friction record schema linking incident id, normalized shape, workaround, resolution id, outcome, and promotion state.
- Private-channel authorization and retention semantics for `redphone.post`, including thread-level reply permissions.
- A role-safe one-line payload validator that strips secrets and rejects source or prompt leakage before posting.
- A verified recurrence threshold and rollback path for `archivist.promote(friction → rule)`.

## Open questions

- Is two verified occurrences enough for promotion, or should concurrency rules require a larger successful sample?
- Should the responder suggest a task-local workaround only, or may it reference an already-approved machine default?
- How long should private friction threads retain raw telemetry after their normalized records are archived?
