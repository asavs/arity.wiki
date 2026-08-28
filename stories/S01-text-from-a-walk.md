---
story: S1
title: "Text from a walk"
written_by: codex (default model, default effort)
date: 2026-08-27
status: draft
---

## Scene

**EXT. NEIGHBORHOOD SIDEWALK — LATE AFTERNOON**

ASA walks past parked cars. He stops, photographs a whiteboard, and texts the staff number.

**ASA — TEXT**  
*[photo]*  
make this the brokie schema

**THE VOICE — TEXT**  
I found the brokie repo and the current schema conventions. The lower-right box is partly hidden by glare. I read it as `allocation`, with `source`, `amount`, and `effective_at`. Correct?

**ASA — TEXT**  
yeah  
and amount can be negative

**THE VOICE — TEXT**  
Got it. I’m handing it to FORGE. I’ll text when there’s something concrete to inspect.

**INT. STAFF WORKSPACE — CONTINUOUS**

**THE VOICE → FORGE**  
Brokie schema change. Use the attached whiteboard transcription and the project’s existing migration rules.

Requirements:

- Add `allocation`.
- `amount` is signed.
- Preserve the two relationships marked on the board.
- Update schema, migration, generated types, and schema tests.
- Do not deploy.
- Return a reviewable commit and report ambiguities.

**FORGE**  
Reading the repo.

**FORGE**  
The board says an allocation belongs to an account. Existing brokie terminology uses `ledger_account`, not `account`. I’ll use `ledger_account_id`.

**THE VOICE**  
Proceed. That matches the project memory.

**FORGE**  
There are two migration paths: SQLite for local use and PostgreSQL for production. Updating both.

**FORGE**  
Signed amount conflicts with the existing reusable `positive_money` constraint. Creating an allocation-specific signed-money domain would spread further than this change. I’m keeping the base integer type and adding currency validation only.

**THE VOICE**  
Good. Record that decision in the commit and your report.

**FORGE**  
Schema and migrations done. Regenerating types.

**FORGE**  
Tests found one assumption in the balance projector: every new money-bearing row was treated as a charge. I added an explicit allocation branch. Negative allocation tests now pass.

**THE VOICE**  
Run the brokie schema suite and migration round-trip. No unrelated suites.

**FORGE**  
Both pass. Commit ready: `8d41b6e`. No deploy.

**THE VOICE — TEXT**  
Brokie schema is ready to look at.

`8d41b6e`

It adds allocations, signed amounts, both database migrations, generated types, and projector coverage. FORGE used brokie’s existing `ledger_account` name where the board said “account.” Tests pass. Nothing deployed.

**ASA — TEXT**  
send the diff link

**THE VOICE — TEXT**  
https://work.local/brokie/commit/8d41b6e

One choice worth checking: allocations use integer minor units with currency validation, not the project’s positive-money constraint, because negatives are allowed.

**ASA — TEXT**  
looks right

**THE VOICE — TEXT**  
Marked reviewed.

## The machinery

1. **The MMS entered through the front door.** The carrier delivered the image and text to Asa’s single staff number, the phone surface required by axiom 6. The number resolved to THE VOICE, which remained the central conversational role described by axioms 0 and 1. Asa did not select a model, harness, repository, or worker.

2. **THE VOICE stayed on its existing kernel.** It was running on **OpenAI GPT-5.6 Sol**, at **medium effort**, through the SMS/MMS harness. The conversation had been intermittent that afternoon, so the router preserved the OpenAI kernel rather than recasting it: axiom 7 gives GPT-5.6 a guaranteed warm window of at least thirty minutes, while Anthropic’s ordinary window is five minutes. Recasting would also discard the exact-prefix cache (axiom 7). The selected OpenAI subscription seat had 22% of its quota remaining and reset in ninety minutes, making it preferable to seats whose quota reset the next day under axiom 3.

   This kernel received the **voice tier** of memory: Asa’s biograph, active-project index, recent conversations, staff directory, and brokie’s short project summary (axiom 8). It could read the incoming image, search memory, resolve “brokie” to the repository, inspect project summaries, message staff bots, and send texts. It could not write to the repository, execute migrations, deploy, or access production credentials. Those exclusions kept the conversational role from accumulating a builder’s powers.

3. **The voice interpreted and clarified.** Sol’s image reading produced a transcription with confidence markers. “Allocation” was uncertain because of glare, so THE VOICE asked one narrow question instead of silently committing the guess. Its project memory established that “brokie” named the finance repository and that signed monetary values required special attention. This was the closeness gradient in axiom 8: the voice knew enough about Asa and his worlds to resolve the shorthand.

4. **FORGE was cast as the builder.** The router chose **Anthropic Fable 5** at **high effort**. The task combined schema design, repository conventions, migrations, and code repair; the evidence engine’s current real-task evaluations favored the Claude family for architecture and design, the aptitude example explicitly contemplated by axiom 3. An Anthropic workspace seat had 41% remaining and reset in four hours. The router paid for the **one-hour sliding cache window** because the build was expected to exceed five minutes and involve repeated repository/test turns. Keeping the same workspace, model, session key, and prefix preserved the cache boundary specified by axiom 7.

   FORGE received the **project tier** of memory: brokie’s architecture notes, schema conventions, recent relevant decisions, the repository rules, and THE VOICE’s transcription. It did not receive Asa’s biograph or unrelated project history (axiom 8). Its tools were repository read/write access, local schema generation, SQLite and PostgreSQL migration test harnesses, type generation, scoped tests, and commit creation. It had no phone access, staff-wide memory, network publishing, deployment tool, production database, or secrets.

5. **FORGE implemented and checked the change.** It reconciled the board’s generic “account” with brokie’s established `ledger_account` term, updated both database paths, regenerated types, and discovered the projector assumption through tests. High effort was retained because the test failure changed the semantic surface of the task. FORGE returned the commit, test results, diff location, and one decision for human review. THE VOICE compressed that into a phone-sized reply while preserving the important caveat.

6. **Both accounts were recorded.** Before FORGE’s kernel ended, its own report said: *“I translated Asa’s whiteboard into the brokie schema, chose the repository’s existing ledger-account vocabulary, allowed signed minor-unit amounts, repaired the projector behavior exposed by tests, and left deployment untouched. I believe the commit matches the board; the reusable positive-money constraint was intentionally not used.”*

   Separately, **ARCHIVIST** was cast on **Anthropic Opus 5**, the model assigned the archival appetite in axiom 9, at **medium effort**. Its seat reset the next morning; no expiring seat justified disturbing FORGE’s warm workspace first. ARCHIVIST received the same **project-tier record destination** as the builder, but only read access to the kernel transcript, tool events, diff, test output, and commit metadata. It had no repository-write, messaging, or deployment tools.

   Its impartial entry said: *“FORGE modified the brokie schema, two migration paths, generated types, projector logic, and tests in commit `8d41b6e`. The scoped schema suite and migration round-trip passed. No deployment tool was available or invoked. The whiteboard’s ‘account’ label was implemented as `ledger_account_id`; signed amounts use the base integer representation with currency validation.”* The first-person report preserved intended meaning; the archivist preserved observable action, as required by axiom 9. Both landed in brokie’s project memory tier under axiom 8.

## What this story demands that doesn't exist yet

- A carrier-backed MMS ingress that reliably preserves the image, text, sender identity, and reply thread while keeping the brain, routing, memory, and logs under Asa’s control (axioms 5 and 6).
- A project resolver that can map shorthand such as “brokie” to the correct repository using voice-tier memory without exposing Asa’s biograph to the builder (axiom 8).
- A production casting router that jointly considers aptitude evidence, subscription quota-reset timing, effort, and exact cache boundaries on every handoff (axioms 3 and 7).
- Enforceable per-kernel tool grants, including a hard separation between repository work, phone messaging, deployment, and production credentials.
- Automatic paired closeout records: a kernel’s first-person report plus an Opus 5 archivist entry, stored in the correct memory tier (axioms 8 and 9).

## Open questions

- How should THE VOICE identify when an image ambiguity requires a text back versus a reversible builder assumption?
- What is the authoritative mapping from casual project names to repositories when names collide or change?
- When a warm kernel and an about-to-reset seat point to different providers, how should continuity be valued against unused quota (axioms 3 and 7)?
- What evidence is sufficient for THE VOICE to say “tests pass” without sending raw logs to the phone?