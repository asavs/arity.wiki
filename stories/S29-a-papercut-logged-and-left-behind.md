---
story: S29
title: "A papercut, logged and left behind"
written_by: codex (default model, default effort)
date: 2026-08-28
status: draft
---

## Scene

INT. WINDOWS BUILD MACHINE — AFTERNOON

A test runner streams green checks through a cp1252 console.

A BUILDER kernel works down a migration plan.

BUILDER  
Run fixture exporter.

The exporter reaches an emoji status marker.

CONSOLE  
`UnicodeEncodeError: 'charmap' codec can't encode character '\u2705'`

The process exits before writing the final fixture.

The BUILDER reads the traceback once. Checks the console code page. Checks that the artifact is otherwise intact.

BUILDER  
Papercut. Local. Repeatable.

One tool call:

`#friction machine=win-build-03 shape=cp1252/non-ascii-output impact=2/5 — emoji marker crashes fixture export; work continues without marker`

The line receives `friction_id=FR-1842`.

The BUILDER removes the marker from this invocation, reruns the exporter, and gets the fixture.

BUILDER  
Delegate durable fix.

A structured handoff appears in the SUBAGENT queue:

`Fix FR-1842. Make console status output encoding-safe on Windows. Preserve Unicode where supported. Add regression coverage. Return resolution and evidence only.`

A LEAF BUILDER wakes with the repository, task, machine class, and applicable rules. Nothing else.

The original BUILDER returns to the migration.

BUILDER  
Next fixture.

CUT TO:

INT. ARCHIVE JOB — 02:00

A CRON tick wakes the ARCHIVIST: Opus 5, high effort.

No conversation. No inbox. A batch.

The ARCHIVIST reads the night’s joined records:

`FR-1842 → RES-1842: encoding-safe output wrapper; tests pass`

`FR-1719 → RES-1719: ASCII fallback for progress glyph`

`FR-1604 → RES-1604: remove emoji from cp1252 subprocess output`

Same machine. Same failure shape. Three repositories. Three local repairs.

The ARCHIVIST opens each trace, verifies the encoding failures, diffs, and tests. It rejects the superficial pattern — “ban emoji” — and names the durable one:

`Non-ASCII diagnostic output must not be written raw to an encoding-limited Windows console.`

ARCHIVIST  
Third verified occurrence. Promote.

It writes a signed rule proposal, its three evidence links, scope, confidence, exceptions, regression probe, and rollback condition.

The proposal passes deterministic validation.

A universal machine-class rule advances from CANDIDATE to ACTIVE:

`WIN-CONSOLE-001`

The role policy gains a denial:

`DENY raw non-ASCII console writes when stdout encoding cannot represent the text.`

The approved wrapper becomes the guardrail.

CUT TO:

INT. NEXT LEAF KERNEL — MORNING

A fresh BUILDER kernel wakes cold on `win-build-03`.

Its brief contains one relevant inherited line:

`WIN-CONSOLE-001 — route diagnostic output through encoding-safe console writer; raw incompatible writes are denied.`

The kernel never sees the three incidents.

It prints a check mark.

The console emits `[OK]`.

The work continues.

## The machinery

S29 invokes the two operations that `methods.md` identifies as undemanded: `k.turn(post(friction, ...))` and `archivist.promote(friction → rule)`. The first is the smallest possible interruption. The live BUILDER uses `redphone.post(channel, msg)` to put one structured line in the private `#friction` channel: machine class, normalized failure shape, impact score, and enough evidence to find the trace. It then uses `redphone.handoff(from, to_role, TaskRecord)` to give the durable repair to a subagent. That division follows aptitude-based staffing (axiom 2): the parent preserves its task context while a leaf owns the bounded fix.

The friction post is neither an escalation nor a public red-phone submission. Axiom 10 defines the red phone as the public address where outside problems arrive; S29 exposes an internal door the present axioms do not define. Reusing `redphone.post` is mechanically convenient, but the channel is private and the event type is `friction`, not `problem_submission`.

The subagent is created through `cast`, `tiers.assemble(role, task)`, and `kernel.spawn`. Its brief contains the task tier, repository facts, applicable machine rules, and the narrow evidence capsule for FR-1842. It does not receive the parent’s whole context or personal material, matching tiered distance (axiom 8). `roles.enforce(kernel, action)` limits it to the relevant repository and denies unrelated channels. When done, it posts a typed resolution linked to the friction ID, including diff, tests, and remaining caveats.

At night, `pulse.tick(now)` supplies the wake-up: a fixed-cadence scan notices the scheduled archive batch and starts it. The requested “axiom 11” does not exist in `axioms.md`, so it cannot honestly be cited. The pulse is present in the machinery, but its autonomous heartbeat currently lacks an axiom. That absence is part of what S29 reveals, not something the fiction silently repairs.

The ARCHIVIST is cast as Opus 5 because axiom 9 explicitly assigns that model family to the impartial, lineage-hungry reading of kernel evidence. It runs at high effort over a bounded batch of normalized `(friction, resolution)` pairs. A nightly batch is preferable to per-kernel promotion because recurrence is a population property: one kernel can report an incident, but it cannot know that two independently resolved incidents share the same machine, failure signature, and durable remedy. Batching also permits deduplication, cross-repository comparison, and a single evidence-backed promotion rather than several reactive rules. It keeps archival judgment outside the working kernel’s incentives and context.

`archivist.promote(friction → rule)` concretely produces four artifacts:

- A signed `rule_proposal` containing the normalized pattern, three source-linked incidents, scope, confidence, counterexamples, test probe, and rollback condition.
- An ACTIVE universal fact, `WIN-CONSOLE-001`, scoped to encoding-limited Windows consoles: use the encoding-safe writer and preserve Unicode only when representable.
- A role denial enforced below the prompt: a leaf BUILDER may not perform a raw incompatible console write when the harness can determine the stream encoding.
- A guardrail implementation and regression test that convert unsupported markers to a stable fallback such as `[OK]`.

The ARCHIVIST does not continue the engineering work; it compares claims with traces and artifacts, consistent with the separation between a kernel’s intent and the archivist’s impartial account (axiom 9). `tiers.write` stores the incidents and resolutions in their project/task tiers, while the approved cross-project rule lands in universal facts. This is a core policy record rather than harness-specific folklore, preserving the replaceable seams of axiom 12.

For the next leaf task, `tiers.assemble(role, task) → brief` evaluates machine class, role, and denials. It selects `WIN-CONSOLE-001`, includes its short operative form, and omits the three source incidents because the leaf needs the rule, not the archive. `kernel.spawn` therefore wakes the next cold kernel already constrained by the accumulated lesson. The prompt explains the requirement; `roles.enforce` and the guardrail make it real.

## What this story demands that doesn't exist yet

- A typed private friction event with impact score, machine identity, normalized shape, trace link, and stable ID.
- A reliable join between friction records and later resolution records, including unresolved and disputed outcomes.
- `archivist.promote(friction → rule)` with recurrence thresholds, evidence requirements, scoping, approval states, rollback, and audit history.
- A universal rule schema that can compile into both prompt facts and enforceable role denials or harness guardrails.
- A pulse-owned nightly scheduler; the requested axiom 11 is absent and autonomous wake-up has no present axiomatic basis.
- Machine-class detection available to `tiers.assemble` without leaking unnecessary host or user identity to leaf kernels.

## Open questions

- Is three verified occurrences sufficient for automatic activation, or should promotion stop at CANDIDATE pending review?
- Who may override `WIN-CONSOLE-001` when exact Unicode output is itself the task?
- Should recurring friction be grouped by physical machine, OS/encoding class, harness, or some combination?
- Does the internal friction channel belong inside the red-phone component, or require its own axiom and interface?
