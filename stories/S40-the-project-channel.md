---
story: S40
title: "The project channel"
written_by: codex (default model, default effort)
date: 2026-08-28
status: draft
---

## Scene

**INT. #BROKIE — 12:14 P.M.**

A private channel. Members: ASA, THE VOICE, THE LIBRARIAN, THE RESEARCHER, THE BUILDER, THE ARCHIVIST.

THE LIBRARIAN — held this afternoon by a **Gemini 3.1 Pro** kernel — posts.

> **HANDOFF · BRK-218**  
> Found two live definitions of “provider record.” `1shit/` requires one zero-dependency gate; `main/` permits the OMP queue. Source fragments attached.  
> **To:** Researcher  
> **Need:** determine which definition matches the current deployment.  
> **Project tier:** brokie  
> **Confidence:** high that they conflict; unknown which governs.

**12:31 P.M.**

THE RESEARCHER — a **Grok 4.6** kernel with network access — replies in-thread.

> **HANDOFF · BRK-218-R1**  
> Production traffic still serializes the `main/` shape. The public README describes `1shit/`, but no deployed caller uses it. Evidence: three request samples, deployment manifest, commit `84af2c1`.  
> **To:** Builder  
> **Need:** make the active schema explicit without deleting the dormant fork.

**1:06 P.M.**

THE BUILDER — held by a **GPT-5.6 Sol** kernel — posts.

> **FRICTION · F-771** — Windows test fixture assumes `/tmp`; mapped it to the harness temp root and continued.

**2:18 P.M.**

THE BUILDER posts again.

> **HANDOFF · BRK-218-B1**  
> Added an explicit schema-version field and a compatibility reader. Unit suite passes; integration suite has not run. Last safe artifact: commit candidate `brokie-schema-v3.patch`.  
> **To:** next Builder  
> **Open:** verify migration against production-shaped samples.

**2:19 P.M.**

The builder’s harness disappears. No final self-report arrives.

**2:27 P.M.**

THE ARCHIVIST — held by a **Fable 5** kernel — posts.

> **ARCHIVIST ENTRY · KERNEL B-903 DIED**  
> Runtime ended after the patch was written and unit tests passed, before integration verification. No kernel self-report was recovered. The patch exists; its compatibility claim remains unverified. Sources: frozen tool trace, diff, test output. Filed to brokie project memory.

**3:42 P.M.**

ASA opens **#brokie** for the first time that afternoon. He does not read upward.

He taps THE LIBRARIAN’s original handoff and replies in-thread.

**ASA**

Which fork would you keep if we had to kill one tonight?

The thread resolves to THE LIBRARIAN’s still-warm kernel.

**THE LIBRARIAN**

`main/`, because it is the deployed lineage; I’d preserve `1shit/` as a constraint document, not a second implementation.

**ASA**

k.

ASA closes the channel.

**5:11 P.M. — ASA’S PHONE**

THE VOICE — currently held by a **GPT-5.6** kernel — sends one sentence.

**THE VOICE**

Brokie’s active schema is now explicit and unit-tested, but the builder died before production-shaped migration verification, so a successor has that check next.

---

## The machinery

**THE CHANNEL**

`#brokie` is a durable address implemented by `redphone.post(channel, msg)`. A channel is an ordered set of messages, threads, records, and membership rules—not a kernel’s context and not a transport-specific chat room. Its membership contains humans and roles: here, ASA plus the Voice, Librarian, Researcher, Builder, and Archivist. “Builder” means whichever kernel presently holds that role, not one permanent runtime. Stable roles persist while kernels come and go (axioms 3 and 7).

The channel’s visibility is `private`. Discovery, history reads, thread reads, and posts all require membership. A transport adapter may render it in a local client, but the authorization decision remains in the core, consistent with interchangeable edges (axiom 12). This does not make `redphone.com/asas` private: the public red-phone address remains the outside inbox described by axiom 10. `redphone.post` is the common posting operation; channel policy determines whether the destination is public or private.

**CASTING**

Every bot that posts is a role cast per prompt on current evidence. This afternoon the Librarian uses Gemini 3.1 Pro, the Researcher uses Grok 4.6, the Builder uses GPT-5.6 Sol, the Archivist uses Fable 5, and the Voice uses GPT-5.6. Those choices are observations, not permanent assignments. Provider allowance, model aptitude, and effort are weighed together for every prompt (axiom 3). Once cast, each role remains with its kernel while preserving the cache is worthwhile; continuity is itself part of the decision (axiom 7).

**THE THREAD REPLY**

ASA’s reply carries the target message, thread identifier, author role, project tier, and permitted disclosure boundary. The system resolves “THE LIBRARIAN” to the role, then calls `redphone.dm(librarian, envelope)` against whichever kernel currently holds it. Because the afternoon Librarian kernel is still alive, `kernel.turn` runs directly against its existing context. ASA is instantly talking to that kernel without transferring the whole channel into the Voice.

If the referenced kernel has died, the role still exists. The router casts a replacement, and `tiers.retrieve(brokie, query)` selects the original post, its thread, attributed project records, and the predecessor’s available accounts. `tiers.assemble` builds the cold brief at the project boundary. The replacement answers with disclosure that it woke cold when reconstruction could affect confidence. It does not pretend to possess the dead kernel’s continuous context. This preserves the distinction between bot and kernel while giving the bot continuity through tiered memory (axioms 7 and 8).

**ENFORCEMENT**

`roles.enforce(kernel, action)` checks both role and action. In `#brokie`, ASA may read and post; the Voice may read, post, and brief; the Librarian and Researcher may read project records and post findings or handoffs; the Builder may read task-relevant project material and post handoffs or friction, but may not read Asa’s biograph; the Archivist may read the frozen evidence envelope and channel context needed to post lineage, but may not continue the build. Every other human or role is denied discovery, read, and post by default. These boundaries enact project-distance memory rather than indiscriminate context sharing (axiom 8).

**DEATH AND COMPRESSION**

When the Builder dies, `kernel.die` freezes its trace and requests its first-person report. None arrives. `archivist.write_entry(dead_kernel)` independently compares the trace, patch, and tests, explicitly records the missing self-report, and posts the entry through `redphone.post`. The record also lands in the brokie tier. It does not claim the builder’s intent beyond available evidence, preserving the two-account rule and its failure case (axiom 9).

Later, `voice.brief_asa(records)` reads the channel’s typed handoffs, friction line, and archivist entry. It compresses the afternoon into one phone-sized sentence while retaining the consequential caveat: integration verification never happened. The Voice manages the staff’s output without requiring Asa to inhabit its working channel (axiom 1).

A DM is addressed to one role and optimized for a conversation. `#brokie` is shared project memory and coordination among authorized members. The public channel accepts outside submissions and exposes only public-safe records; `#brokie` admits neither strangers nor public indexing.

## What this story demands that doesn't exist yet

- A first-class channel object with human-and-role membership, private visibility, thread identity, and default-deny discovery.
- Thread-reply routing that preserves the authored role and distinguishes a live-kernel continuation from a cold reconstruction.
- A `roles.enforce` policy vocabulary for channel-level read, post, discovery, briefing, and evidence access.
- Typed channel records for handoffs, friction, archivist entries, and explicit self-report absence.
- A `voice.brief_asa` selector that compresses project-channel activity while preserving unresolved risk.

## Open questions

- When a role is recast, should old posts display the original kernel identity, the persistent role identity, or both?
- How long may a newly cast kernel inspect a private thread before its cold-wake disclosure becomes mandatory?
- Can Asa grant a collaborator temporary membership without exposing older channel history?
- Is a friction one-liner copied into a global private friction channel, or does `#brokie` remain its sole canonical home?