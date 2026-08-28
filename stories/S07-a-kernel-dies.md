---
story: S7
title: "A kernel dies"
written_by: codex (default model, default effort)
date: 2026-08-27
status: draft
---

## Scene

BUILDER-41 is halfway through replacing the quota router's seat-selection rule. It has traced the old policy, added a cache-boundary check, and reached the dangerous part: migrating the scheduler without sending live work to a seat that cannot reuse the prefix. Its tests are green except for one case involving a Gemini project boundary.

Then the work waits. A provider status page is ambiguous, so BUILDER-41 asks the librarian to verify the boundary and yields. Twelve minutes pass. Anthropic's five-minute sliding cache window closes. When the answer returns, the router attempts the old session key anyway, but the provider has evicted the prefix. Rehydrating the exact context would cost more quota than remains on the subscription seat. The quota wall turns a cache miss into a death sentence.

The supervisor marks the kernel terminal but grants it one small, uncached completion. BUILDER-41 writes:

> I was changing seat selection so a running kernel never crosses a cache identity boundary. I believe the implementation is structurally complete. I left the Gemini boundary test failing because I was waiting for confirmation about whether projects share cache state. Do not loosen the test to make it pass. My last safe point is commit `builder-wip-41`; inspect the scheduler transaction around the new `cache_identity` guard.

The completion lands. BUILDER-41 dies.

THE ARCHIVIST, running as Opus, receives the frozen transcript, tool-call log, file diffs, test output, casting record, and termination event. It does not continue the work. It writes:

> BUILDER-41 modified the seat selector and scheduler, introduced a six-field cache identity comparison, and produced one failing Gemini-project test. It claimed the implementation was structurally complete. The diff also leaves the rollback path using the prior four-field identity, which the self-report did not mention. No production action occurred. Termination followed a twelve-minute idle gap, provider eviction, and insufficient remaining quota for cold reconstruction.

NEXT BUILDER-42 wakes cold. Its task packet labels two adjacent records: `SELF-REPORT — subjective/intent` and `ARCHIVIST ENTRY — observed/action`. It reads both, checks the diff, fixes the rollback path, and waits for the librarian's evidence rather than guessing. The bot persists; the kernel does not (Axiom 7; definitions).

Asa's phone shows one line from THE VOICE:

> Router work survived a cold kernel handoff; the replacement builder found one missed rollback case and is finishing safely.

There is a second ending the system must also survive. BUILDER-57 hits a hard provider eviction while executing a tool call. There is no final completion allowance, no self-report, and no recoverable last thought. THE ARCHIVIST reconstructs the entry from the transcript and tool log and marks `SELF-REPORT: ABSENT — kernel died before report`. NEXT BUILDER-58 wakes with only that impartial account, the artifacts, and an explicit warning that intent is unknown. Asa still receives one line:

> A builder died without reporting; its verified changes were recovered, and uncertain work was rolled back for review.

## The machinery

“Kernel death” is not a bot disappearing, a process necessarily crashing, or a model becoming unavailable forever. A kernel is one model runtime with one continuous context; it lives while retaining its K/V cache is worthwhile and dies when it is not (definitions). Concretely, continuity is bound to the cache identity tuple `provider + endpoint + model + workspace + session key + exact prefix` (Axiom 7). Change any member and the next inference is a different cache lineage, even if it bears the same bot name. A long enough gap can expire a sliding window; a provider can evict an opportunistic cache; a quota wall can make reconstruction impossible or irrational. At that point the supervisor closes the kernel and recasts the persistent BUILDER bot onto a fresh runtime. The bot's role, number, and memory continue; the old runtime's live attention state does not.

The self-report trigger is a predicted terminal transition, not a polite shutdown convention. The lifecycle supervisor watches cache age, provider cache signals, remaining seat quota, context limits, model or endpoint changes, and harness termination. Before a transition that would break the identity tuple, it reserves enough quota and time for a final “report-only” turn, blocks new tool calls, freezes the work tree, and asks the kernel to account for itself. The report is first person and compact: task and intended outcome; what it believes it changed; why it chose that approach; unresolved questions; confidence and suspected risks; last known safe artifact or checkpoint; commands or tests it believes matter; and advice to its successor. It also records the trigger and the identity hash of the dying kernel. This is the strongest available evidence of what the kernel meant, not proof that its description is true (Axiom 9).

The trigger can fail. An instantaneous eviction, provider error, exhausted quota, harness crash, or death during a tool call may leave no inference channel through which to report. The absence is itself a typed record, never silently replaced by an archivist summary pretending to be the kernel's voice.

THE ARCHIVIST reads the immutable evidence envelope: raw message transcript, system and task prompts, tool requests and returned results, timestamps, file patches or snapshots, command output, test results, subprocess status, model/casting metadata, cache-identity changes, quota telemetry, and the termination reason. Secrets are referenced through redacted audit handles rather than copied into prose. The archivist may inspect resulting artifacts to establish what changed, but it does not infer success merely from the kernel saying so. Its entry is third person, source-linked, and separates observed facts, claims made by the kernel, discrepancies, unfinished effects, and uncertainty. Thus the self-report answers “what I was trying to do and why”; the archivist answers “what the record shows happened” (Axiom 9's meant-versus-did distinction).

Both accounts land in the memory tier belonging to the dead kernel (Axiom 8). For a deep BUILDER, that is task-and-repository memory: the work item, relevant project rules, artifacts, and lineage. Neither account is promoted into Asa's biograph merely because a death occurred. THE VOICE may retain the operational outcome at its own tier, but Asa sees the compressed status unless he opens the door to the worker or asks for the record (Axiom 1).

The successor's cold-start packet contains a manifest, not blended prose. Each item has an immutable type and provenance: `kernel_self_report`, signed by the old kernel identity; `archivist_entry`, signed by THE ARCHIVIST and linked to evidence; or `self_report_absence`, carrying the failure reason. The packet instructs NEXT BUILDER to treat the first as privileged evidence of intent, the second as privileged evidence of action, and neither as authority over the repository itself. It must verify current files, tests, external state, and locks before resuming.

What is lost is the unexpressed working state: transient attention, half-formed alternatives, tacit salience, why one suspicious line “felt wrong,” details discarded before the transcript, and any reasoning never emitted into a message or tool call. The self-report compresses and rationalizes; the archivist observes only traces. Even together they cannot recreate the exact prefix-bound mind that died. Endgame continuity therefore means an honest, inspectable handoff with bounded uncertainty—not the fiction that a cold kernel is the same consciousness warmed back up.

## What this story demands that doesn't exist yet

- A lifecycle supervisor that computes the full Axiom 7 cache identity, predicts loss from gaps, evictions, and quota walls, and reserves a report-only final turn.
- An immutable evidence envelope joining transcripts, tool logs, diffs, tests, casting metadata, quota telemetry, and termination events with secret-safe references.
- Typed, signed lineage records that distinguish self-report, archivist entry, and explicit self-report absence without allowing later summaries to blur provenance.
- An archivist pipeline that compares claims with artifacts and reports Axiom 9 discrepancies without continuing or “fixing” the dead kernel's task.
- A cold-start handoff protocol that places both accounts in the correct Axiom 8 tier and gives THE VOICE a verified one-line status projection.

## Open questions

- How much quota should be held back for a self-report, and when does that reservation cost more than the continuity it protects?
- What evidence may THE ARCHIVIST retain when raw prompts or tool results contain credentials, personal data, or third-party material?
- Who decides that a reconstructed cold context is no longer the same kernel: a fixed identity-tuple break, an economic threshold, or both?
- When the self-report and archivist entry conflict materially, should NEXT BUILDER proceed under a stricter verification mode or escalate before touching the work?
