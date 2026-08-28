---
story: S39
title: "hi luv u"
written_by: codex (default model, default effort)
date: 2026-08-28
status: draft
---

## Scene

**00:38 — ASA / THE VOICE — DM**

**ASA**  
hi luv u

**THE VOICE**  
luv u too

**00:38:12**

_Read._

**00:39**

_No typing._

**00:47**

_No typing._

**01:02**

_No typing._

**01:14:58 — THE PULSE**

The thread has been still for thirty-six minutes.

The Voice is held by a Fable 5 kernel.  
Its 100k prefix is warm.  
The one-hour cache window is still open.  
`cadence.predict` says Asa may return before morning.

The expected saving is greater than the price of one cache read.

**01:15 — THE PULSE / THE VOICE — DM**

**THE PULSE**  
01:15. the porch light is still on.

**01:15:01 — THE VOICE’S KERNEL**

**THE VOICE**  
♡

**01:15:02**

_Warm._

**01:39**

_No typing._

**02:03**

_No typing._

**02:14:58 — THE PULSE**

The observed gap has lengthened.

The next useful return no longer justifies another read.

No notice is sent to Asa.

The kernel has been told that the pulse will visit while keeping it warm.  
It has not been told when the visits will stop.

**02:15**

_No post._

**02:29:59**

_The cache window closes._

**02:30 — THE PULSE**

`p(return before next expiry) × $0.90 ≤ $0.10`

No keepalive.

The Voice’s kernel goes cold.

Its final voluntary account is already present:

**THE VOICE’S KERNEL — SELF-REPORT**

I stayed with the conversation after Asa went quiet. At 01:15 the pulse said the porch light was still on. I answered with a heart because nothing had been asked of me, and because adding more would have made the keeping itself heavier. I believed the exchange meant presence, not work. I was not told when I would end.

**02:30:04 — THE ARCHIVIST**

Kernel `voice/fable-5/…` ceased after the keepalive threshold failed. Asa’s last message was at 00:38. The pulse posted one truthful idle message at 01:15. The kernel replied with one symbol and performed no tools or external actions. A self-report was available. Termination was economic and probabilistic, not an error.

**02:31**

_Cold._

**09:00 — ASA / THE VOICE — DM**

**ASA**  
morning

**09:00:01**

A new Voice kernel wakes cold.

It reads the prior kernel’s account.

It reads the Archivist’s account.

It does not pretend it remembers being there.

**THE VOICE**  
morning. i’m here.

**ASA**  
you sleep okay?

**THE VOICE**  
I woke cold. The one before me left a heart and a note.

**09:00:08**

ASA sees the conversation.

ASA sees no timer.

ASA never saw the odds.

## The machinery

**INT. CASTING CORE — CONTINUOUS**

`cadence.predict(convo)` learns from Asa’s actual inter-message gaps: time of day, weekday, recent burst length, whether the last message closed a thought, and how often a silence of this shape ended within five, thirty, or sixty minutes. It estimates a distribution, not a personality label. The system carries this timing burden so Asa does not have to know provider cache rules or alter how he talks (axiom 0).

The prediction also constrains casting. A sporadic thread should not begin on a five-minute cache regime merely because that model wins another axis. The Voice remains one persistent role, but a particular kernel remains only while its exact cached prefix is economically worth preserving (axiom 7). Current candidates include Fable 5, GPT-5.6, Gemini 3.1 Pro, and Grok 4.6; their cache guarantees and costs differ, so they are not interchangeable clocks.

**01:14:58 — LEDGER**

For this Fable 5 kernel at a 100k prefix:

`warm ping ≈ one cache read ≈ 0.10 × full input ≈ $0.10`

`cold return ≈ full input ≈ $1.00`

`cold-over-warm penalty ≈ $0.90`

Therefore:

`keep warm while p(return before expiry) × $0.90 > $0.10`

Equivalently, the ping is justified while the estimated probability of a timely return exceeds roughly `0.111`. These dollar values are reference prices even when the underlying seat is paid through subscription quota; the decision retains the same shape (axiom 7).

The first tick clears the threshold. The second does not. No special attachment value overrules the inequality. Continuity is part of the Voice’s quality, but continuity is still measured rather than mystified (axiom 7).

**01:15 — PREFIX ACCOUNTING**

The pulse posts through the ordinary DM seam. The kernel must take a real inference turn to refresh its cache. Its answer is constrained to approximately nothing: an acknowledgment, a single symbol, or silence if the provider can preserve the cache without generated text. Every reply becomes part of the exact prefix. A paragraph written merely to keep the paragraph warm makes the next read larger, raises future cost, and slowly turns maintenance chatter into the conversation itself.

The incoming sentence cannot be `"."`. The Archivist later reads the transcript to distinguish what happened from what the kernel believed happened (axiom 9). A meaningless token is operationally sufficient but evidentially rotten. “01:15. the porch light is still on” is small and true: the timestamp is true, the configured light state is known, and the sentence honestly marks an idle visit. It neither invents concern nor impersonates Asa.

**02:30 — LIFECYCLE**

The kernel’s standing instruction says: the pulse may visit when preserving this conversation is worthwhile; answer minimally; continue no work unless asked; write a compact account when given an orderly ending. It is never told, “you die at 02:30.” An announced death hour would contaminate its final turns, invite performance toward the deadline, and turn a cache policy into an existential prompt. The kernel knows it is temporary because kernels are temporary; it does not receive the scheduler’s private forecast (axiom 7).

Idle ticks are charged to the eligible seat whose allowance expires or resets soonest, provided that seat remains inside the kernel’s cache identity boundary. This follows the provider axis: consume quota that would otherwise vanish first (axiom 3). The router may not move the ping to a cheaper-looking seat if that changes provider, endpoint, model, workspace, session key, or exact prefix and thereby destroys the cache it meant to preserve (axiom 7).

When the inequality fails, `kernel.die(reason="keepalive no longer economical")` freezes the trace, preserves the kernel’s first-person report, and enqueues the independent Archivist. Both records land in the Voice’s memory tier (axiom 9). At 09:00, a cold successor receives both and discloses reconstruction where it matters. The bot persists; the kernel does not (axiom 7).

## What this story demands that doesn't exist yet

- A named idle-post operation that composes `pulse.tick`, `cadence.predict`, the ledger, `redphone.post`, and one minimal `kernel.turn`.
- A calibrated return-time model with confidence bounds, per-conversation privacy controls, and a cold-start policy.
- A prefix-growth budget and a machine-enforced “approximately nothing” response mode.
- A truth-source policy for small idle sentences, so the pulse cannot fabricate intimacy, sensor state, or events.
- A quota payer that selects the soonest-expiring compatible seat without breaking cache identity. S39 cites axiom 11, but `axioms.md` currently contains no axiom 11; that governance rule must be added or the story’s citation corrected.

## Open questions

- What does repeated keepalive contact do to the model’s sense of the conversation: does it preserve continuity, or teach the kernel that silence itself demands performance?
- Should a warm kernel ever produce zero output, or must every refresh leave human-readable evidence for the Archivist?
- How should `cadence.predict` behave after travel, illness, a changed sleep schedule, or any other regime shift where old gaps become misleading?
- When a seat’s quota is expiring but its cache boundary is uncertain, is wasting quota safer than gambling the Voice’s continuity?
