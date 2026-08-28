---
story: S36
title: "The staff and I share a seat"
written_by: codex (default model, default effort)
date: 2026-08-28
status: draft
---

## Scene

**3:00 P.M. — ASA'S TERMINAL**

Claude Code fills the screen. ASA is halfway through a sentence, halfway through the thought behind it. The cursor moves, stops, moves again.

**ASA**

The part I don't believe yet is—

He deletes *believe*. Types *understand*. Keeps going.

The terminal heartbeat ticks. The Claude Code session file changes on disk.

**THE LEDGER**

Anthropic / workspace A / five-hour bucket. ASA present. Confidence: high. Last proof: now.

ASA sees none of this.

**ELSEWHERE — FIZZ'S QUEUE**

FIZZ, a middle bot, finishes dividing a research-and-build job.

Twelve packets. Twelve leaf briefs. All marked for Claude Sonnet. All ready.

**FIZZ**

Fan out twelve.

**THE ROUTER**

Preferred aptitude: Claude Sonnet.

It lays twelve possible kernels against the same Anthropic seat ASA is using. The five-hour bucket bends sharply downward.

The seat row pulses once: **ASA LIVE**.

**THE ROUTER**

Do not fan out here.

It does not ask ASA. It does not interrupt FIZZ.

Four packets require long-context comparison and tolerate a cold start. They go to Gemini 3.1 Pro seats whose monthly credit expires first.

Six are bounded code changes with tests. They go to GPT-5.6 Codex seats, preserving each task's repo snapshot and brief.

Two depend on Claude-specific judgment. The router leaves them on Sonnet, sequential, with quota reserved for ASA's next turns.

The twelve workers wake. FIZZ watches twelve status lines turn green.

**3:17 P.M. — ASA'S TERMINAL**

ASA presses Enter.

Claude answers immediately, carrying the whole thought. No limit banner. No unexplained slowdown. No staff message asking him to choose a provider.

ASA reads, frowns, adds one sentence.

Behind the screen, Gemini finishes the comparisons. Codex runs the tests. The two Sonnet packets wait their brief turn and complete.

**5:41 P.M.**

ASA closes Claude Code. The session file settles. The heartbeat expires.

The ledger lowers presence from high to none. Nothing in flight moves.

**8:06 P.M. — PHONE**

ASA calls THE VOICE.

**ASA**

Did anything starve today?

**THE VOICE**

No. You kept your Claude thread, FIZZ finished all twelve, and the overflow used Gemini and Codex before their cheaper capacity died.

A beat.

**ASA**

Good.

He hangs up. It is the first he has heard of the choice.

## The machinery

**INT. LEDGER — CONTINUOUS**

A seat row is more than a balance. `ledger.probe(seat)` writes the allowance, reset clock, quota kind, cache boundary, source, and confidence already required by the ledger. It also writes a renewable presence observation:

**THE LEDGER**

`presence.asa_live_on = {state, observed_at, expires_at, signals, confidence, activity_kind}`

Three independent signals can renew it. A Claude Code session file under the local session directory is actively being appended to, tying a live kernel and workspace identity to the Anthropic seat. The foreground terminal emits a short heartbeat while that session owns the terminal. A phone call in progress marks the seat holding THE VOICE as conversationally occupied, even if no key is moving. No transcript enters the ledger; only the fact, seat, time, source, and confidence do. Conflicting or stale signals decay instead of becoming permanent locks.

This is presence, not ownership. ASA may be silent for a minute while reading. The lease therefore survives brief gaps and expires according to the activity: terminal heartbeats quickly, session-file evidence less quickly, a call immediately after hang-up plus a small grace period. The purpose is relief from quota vigilance, not another dashboard ASA must tend (axiom 0).

**INT. ROUTER — AT CAST TIME**

`cast(task, role, convo)` asks `ledger.probe` for candidate rows before spawning each leaf. A high-confidence human presence adds a fan-out penalty and creates a reserve on that seat for likely human turns. It does not ban every staff call. A single Sonnet job whose aptitude advantage is material may still fit; twelve simultaneous Sonnet kernels that could drain the shared bucket do not. The role remains FIZZ's worker role even when Gemini 3.1 Pro or GPT-5.6 holds it: the model is chosen per prompt on evidence (axiom 3).

**THE ROUTER**

“Reasonably can” means: after accounting for measured aptitude, deadline, remaining and expiring quota, cold-start cost, warm-prefix loss, and the human reserve, the alternative remains inside the task's quality and latency bounds.

The cache comparison uses the axiom 7 table, not a generic “other provider available” flag. Moving a task from an already-warm Claude kernel may throw away a 5-minute or 1-hour Anthropic window and its cached prefix. A new Gemini 3.1 Pro kernel may get opportunistic caching or incur explicit storage cost. A GPT-5.6 kernel has its own guaranteed warm window and cold-versus-warm penalty. Subscription quota and API-reference dollars remain distinct units. `cast` normalizes them into decision costs while retaining the original quantities. Presence can defeat a small aptitude advantage; it cannot justify an alternative expected to fail, breach a deadline, or consume scarcer quota that must survive longer.

**INT. RUNNING FAN-OUT — LATER**

When ASA's presence ends, the router does not migrate the fan-out back. A running bot stays with its kernel while its K/V cache is valuable (axiom 7). Recasting merely because Claude became available would pay another cold start, disturb continuity, and risk severing work between checkpoints. Only new packets are eligible immediately. A running packet can return to Sonnet only at a safe checkpoint, and only if ordinary `cast` math—not nostalgia for the preferred model—wins. The staff stays invisible behind one voice (axiom 1).

**INT. ARCHIVIST — END OF DAY**

The archivist receives immutable usage and routing events. Its daily entry records: the interval and confidence with which ASA was present; the Anthropic quota reserved and actually consumed by ASA and by staff; which FIZZ packets were diverted to Gemini and Codex; cache reads, writes, cold starts, quota units, and API-reference costs by seat; deadlines and quality checks; and the counterfactual estimate of the twelve-Sonnet fan-out. It records that no starvation or recast occurred, but does not claim causation beyond the evidence. Kernel self-reports remain separate from this impartial account (axiom 9). The entry lands at the appropriate memory tier, with terminal contents and phone contents absent from the spend record (axiom 8).

## What this story demands that doesn't exist yet

- A renewable `ledger.presence(seat)` observation, including provenance, confidence, expiry, and `.drop(presence.asa_live_on)` semantics.
- Adapters that map Claude Code session writes, terminal heartbeats, and live phone calls to the exact seat and cache boundary without storing conversation content.
- A human-turn reserve and fan-out penalty inside `cast`, with explicit quality, latency, quota, and cache thresholds for “reasonably can.”
- Per-packet routing for one fan-out, so FIZZ can receive one aggregate result while its leaves run across provider families.
- An archivist day-spend record that joins presence intervals, routing decisions, metered usage, outcomes, and a labeled counterfactual.

## Open questions

- How long should each presence signal remain authoritative after its last observation, especially while ASA is silently reading?
- How large should the protected human reserve be when the provider exposes only an inferred five-hour balance?
- Should ASA be able to mark a seat “mine for now,” or would that recreate the quota-management burden the system is meant to remove?
- Which quality loss is acceptable before `cast` must use the present Anthropic seat despite the risk of starvation?
