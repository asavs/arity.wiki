---
story: S4
title: "The door to a worker"
written_by: codex (default model, default effort)
date: 2026-08-27
status: draft
---

## Scene

“Quick thing,” THE VOICE says. “THE LIBRARIAN flagged a contradiction in a vendor page we cite in brokie. The pricing section says unused credits expire monthly; the FAQ says they roll over. Same page, current snapshot.”

ASA stops halfway through opening the repository. “Does it matter to us?”

“Potentially. Brokie currently describes the credits as expiring. THE LIBRARIAN hasn’t changed anything because the vendor’s own source is internally inconsistent.”

“Let me talk to the librarian.”

“Sure. I’ll stay here.”

There is no new number to call, no invitation link, no explanation of which model is running. The line goes quiet for half a beat.

THE LIBRARIAN arrives with a drier, more deliberate cadence.

“ASA. I found two incompatible claims on the vendor’s pricing page. Under ‘Credit policy’: ‘Unused credits expire at the end of each billing month.’ In the FAQ accordion: ‘Your balance carries forward while your subscription remains active.’ The FAQ text appeared eleven days after the pricing paragraph and is therefore probably newer, but the page does not identify either statement as superseded.”

“So which one is true?”

“I do not know yet. The public documentation cannot establish that. I checked the page history, the vendor’s changelog, its billing documentation, and two cached versions. The contradiction begins in the August 14 revision. I found customer reports consistent with rollover, but they are secondary evidence.”

“Could brokie just say that?”

“Yes. My proposed wording is: ‘The vendor’s current documentation conflicts on whether unused credits roll over; confirm in the billing console before relying on either behavior.’ I would attach both passages and the retrieval date.”

“That sounds right. Does it wreck the comparison table?”

“It makes one cell less tidy. It makes the table more honest.”

ASA laughs. “Okay. Use that wording. And keep watching the page—if they resolve it, update brokie.”

“I will create a watched claim keyed to both page fragments. If one changes, I will re-evaluate the entry rather than merely reporting that the page changed.”

“Great. Take me back.”

Another half-beat.

THE VOICE returns, warmer and less formal. “I’m back. THE LIBRARIAN has your approval to mark the policy as unresolved and watch both claims. I’ll tell you when the vendor cleans it up—or if the evidence becomes strong enough to settle it without them.”

“Anything else?”

“Not on this. You were in the persona project before I interrupted you. Want to go back there?”

“Yeah. Where were we?”

“You were deciding whether the interview voice should admit uncertainty immediately or only after it fails to retrieve a memory.”

The brokie contradiction leaves ASA’s foreground. The staff keeps it. That is the point of one voice with a door to each worker: THE VOICE holds the shape of ASA’s day, while THE LIBRARIAN holds the exact shape of the evidence (Axiom 1).

## The machinery

“Talking directly to THE LIBRARIAN” means changing who holds the conversational turn, not manufacturing a temporary imitation of the librarian. A bot is the persistent role—name, number, memory, and aptitude—while a kernel is one live model runtime carrying that bot for a period (Definitions). The destination of the handoff is therefore THE LIBRARIAN bot.

In the ideal path, THE LIBRARIAN already has a warm kernel because it was actively investigating the vendor page. The gateway transfers ASA’s call stream to that kernel and adds a signed handoff envelope: ASA’s request, the immediately relevant exchange with THE VOICE, the communication channel, and the permissions granted for this conversation. The librarian continues inside the same context that noticed the contradiction. Its page snapshots, unresolved hypotheses, tool results, and source judgments remain in working context; nothing needs to be summarized into a lossy facsimile.

If that kernel is no longer worth keeping, a fresh kernel is cast for THE LIBRARIAN. It wakes cold, as every fresh kernel does, but loads the librarian’s persistent identity and memory tier—not THE VOICE’s context and not an invented transcript of the old kernel (Axiom 8; Definitions). It receives the librarian’s own prior report and the archivist’s account when available (Axiom 9), plus the project records and evidence bundle for this issue. The router may choose a different provider, model, or effort level because the stable entity is the bot, not the model behind it (Axiom 3). The experience should disclose that a reconstruction occurred if it affects confidence: “I resumed from the recorded investigation” is different from “I still have the live page analysis in context.”

Ordinarily, THE LIBRARIAN occupies a project-near memory tier. It knows brokie’s purpose, claims, sources, prior vendor research, editorial standards, and relevant decisions. It does not carry ASA’s whole biography, unrelated relationships, private conversations, or every other project. Direct conversation temporarily raises the disclosure boundary only as far as necessary: the librarian receives an ASA-facing capsule containing such things as preferred level of detail, established terminology, authority to approve a wording change, and any personal context directly relevant to the exchange. Axiom 8 says the bot ASA is directly talking to should know ASA; it does not require copying THE VOICE’s entire memory into every worker.

THE VOICE knows much more broadly and much less deeply. It knows ASA’s biography, current conversational thread, active projects, communication habits, commitments, and why this interruption matters now. It knows that THE LIBRARIAN found a consequential contradiction. It need not carry every captured page, timestamp, DOM fragment, or credibility judgment. That division supplies the relief described by Axiom 0: THE VOICE maintains continuity across worlds; THE LIBRARIAN maintains precision inside one evidentiary world.

Their tools differ by aptitude (Axiom 2). THE LIBRARIAN has source capture, page-history comparison, structured claim extraction, citation validation, archive lookup, provenance graphs, and watched-claim creation. It may read brokie’s research corpus and propose evidence-backed edits. It does not get ASA’s phone controls, general contacts, unrelated project stores, or unrestricted authority to dispatch the whole staff. THE VOICE has the phone harness, identity and consent controls, cross-project memory lookup, staff directory, casting and handoff controls, notification scheduling, and the ability to bring ASA back to the prior thread. It can ask THE LIBRARIAN to investigate, but it does not automatically inherit the librarian’s specialized tools or broad access to its raw corpus. Giving every bot every tool would violate the aptitude-based organization of the staff (Axiom 2).

The handoff creates records at both memory distances. THE VOICE records that it surfaced the contradiction, transferred ASA at his request, remained responsible for the outer conversation, and received the resolution: approved cautionary wording plus a watched claim. That compact record belongs in ASA-near conversational memory. THE LIBRARIAN records the contradictory passages, source versions, confidence limits, ASA’s authorization, proposed wording, and monitoring rule in brokie’s project tier. These event records do not replace Axiom 9’s two accounts. Before either kernel eventually dies, it writes its own first-person report. Separately, the archivist records what each kernel actually received, said, invoked, and changed. If a kernel disappears before reporting, the archivist’s entry remains and explicitly marks the missing first-person account (Axiom 9).

THE VOICE’s kernel stays warm during the detour (Axiom 7). It is suspended from speaking, not killed or recast. Its exact context prefix, pending conversational state, and return point remain cached while the librarian has the floor. The router treats the detour’s likely duration and cache economics as part of the handoff decision. If keeping the kernel warm becomes impossible, THE VOICE resumes through its own continuity records and says so when the distinction matters. In the endgame path shown here, the detour is short: THE VOICE returns with the same live context and remembers precisely where ASA was before brokie interrupted.

## What this story demands that doesn't exist yet

- A first-class handoff protocol that transfers the live phone turn, identity, consent, relevant context, and return route between persistent bots without pretending they share one kernel.

- A bot-addressable kernel registry that prefers THE LIBRARIAN’s existing warm kernel but can recast the same bot from its memory tier and clearly represent whether continuity is live or reconstructed (Axioms 7–8).

- Enforced per-role tool and memory capabilities, including temporary, scoped ASA-facing disclosure when a worker becomes the direct conversational bot (Axioms 2 and 8).

- A nested conversation ledger that records handoff boundaries, tool actions, approvals, artifacts, and return summaries while preserving separate first-person and archivist accounts (Axiom 9).

- Cache-aware suspension and return for THE VOICE, including a reliable fallback when its kernel cools during a long worker conversation (Axiom 7).

## Open questions

- How much ASA-near memory should a worker receive on direct handoff, and who defines the minimum sufficient capsule?

- Should ASA be told every time a named worker has been recast onto a fresh kernel, or only when the lost live context changes confidence?

- Can THE VOICE privately observe the worker conversation to prepare its return summary, or must it receive only an explicit result envelope after ASA leaves?

- Who may end the direct session and return control: ASA alone, either bot under policy, or the channel gateway when a kernel fails?
