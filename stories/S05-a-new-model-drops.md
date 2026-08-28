---
story: S5
title: "A new model drops"
written_by: codex (default model, default effort)
date: 2026-08-27
status: draft
---

## Scene

At 06:12, SCOUT sees a new entry cross three feeds: a model card, a release paper, and weights announced for immediate use. It does not announce a winner. It extracts the claims—stronger repository navigation, lower tool-call error, longer reliable context—and attaches the authors’ tables, hardware assumptions, license, serving requirements, and unresolved safety notes. It marks every benchmark result *maker-claimed* and opens a candidate file.

At 06:19, CRITIC begins a different read. Reddit likes the model’s speed and hates its tendency to rewrite more code than requested. Twitter is split: several demos show excellent debugging; two credible maintainers report malformed tool arguments after long contexts. CRITIC clusters repeated reports, discounts copy-pasted reactions, records author history where known, and labels the whole result *sentiment, not performance evidence*. The enthusiasm raises the priority of testing repository work. The tool-call complaints add a failure probe. Neither changes a role.

At 06:31, EVALUATOR freezes an evaluation manifest. It selects the last twenty completed tasks classified as recurring before the release was known: dependency upgrades, narrow bug fixes, schema changes, test repairs, source-grounded research, and document synthesis. The candidate and three incumbents receive the same task packets, permitted tools, repository snapshots, time limits, and completion criteria. Their outputs lose model names before graders see them. Deterministic checks run first; independent judges score correctness, scope discipline, tool reliability, latency, and quota consumption. Suspected contamination and flaky tests are flagged rather than quietly averaged away.

At 09:48, the board is no landslide. The candidate wins seven tasks, ties nine, and loses four. It is materially better at bounded implementation and source synthesis, but worse at architectural review and long tool chains. Its advantage survives a second pass on the two disputed tasks and disappears when deprived of its preferred tool schema—useful evidence about harness dependence, not a reason to conceal it.

At 10:03, CASTING proposes two changes under axiom 3. BUILDER moves from its incumbent to the candidate for bounded patches, with the incumbent retained for architecture-heavy prompts. RESEARCHER moves to the candidate for source-grounded briefs. ARCHITECT and THE VOICE do not move. The policy service checks confidence thresholds, quota, cache boundaries, and rollback conditions, then approves a canary: thirty eligible live prompts or seven days, whichever comes first. The role names and memories remain stable; only the models holding those roles change (axiom 2).

At 18:22, Asa notices a build summary and asks THE VOICE, “why did the builder change?”

THE VOICE answers: “The new model beat the previous builder on six of eight comparable implementation tasks, tied one, and lost one; its patches passed 31 of 33 deterministic checks versus 27 of 33, with a median completion time 18% lower. Blind graders also found fewer unnecessary edits. Reddit and Twitter made us test tool reliability, but did not count toward the promotion. The change is only for bounded patches, is running as a thirty-prompt canary on a fresh-quota seat, and will roll back if verified correctness falls below the incumbent or tool-call failures exceed 2%. You can open the frozen task set, anonymized outputs, scores, and casting decision.”

## The machinery

The loop begins with discovery, not deployment. SCOUT watches first-party release channels, model cards, papers, registries, changelogs, and independent benchmark feeds. A candidate record preserves original artifacts and extracts claims, dates, versions, licenses, context limits, tool interfaces, and reproducibility conditions. CRITIC monitors Reddit and Twitter for operational signals: recurring failures, surprising strengths, outages, constraints, and examples worth converting into probes. Social volume is deduplicated and source-weighted. It can increase urgency or suggest tests, but popularity, screenshots, and anecdotes are sentiment—not promotion evidence. A release paper better documents what was measured, yet its scores remain external evidence until reproduced on Asa’s work (axiom 3).

“The last twenty recurring tasks” are identified from the task ledger by a rule fixed before candidate results are visible. A recurring task belongs to a task family that has appeared at least twice, has an auditable outcome, and can be replayed without unsafe external side effects. The selector takes the twenty most recent qualifying completions, while capping any one family so a week of similar fixes cannot dominate. It records exclusions: tasks requiring vanished services, private human judgments that were never captured, or mutable web state with no snapshot. This definition is imperfect—twenty tasks are sparse, correlated, and backward-looking—but it is inspectable and resistant to cherry-picking.

Replay packages contain the exact original prompt and attachments, the same memory tier appropriate to the role, a pinned repository or document snapshot, equivalent tool capabilities, fixed budgets, and explicit success criteria. Secrets are replaced with functional test fixtures. Models run in randomized order, preferably more than once where sampling variance matters. “Same tools” means equivalent affordances, not blindly identical wire formats: each model may need a native adapter, and adapter version becomes part of the result. Scores separate model quality from harness failures. Outputs are anonymized for blind human or model judging; deterministic tests, schema validation, citation checks, patch scope, and task-specific assertions take precedence. Judges are calibrated on known examples, disagreements are retained, and the incumbent is replayed concurrently so infrastructure drift affects both sides.

Evidence has a hierarchy. Reproducible task outcomes and deterministic checks lead; blinded rubric scores, repeated latency, tool-error, and resource measurements follow; then independent external evaluations; then maker claims; then sentiment. No single aggregate hides catastrophic failures. A candidate that is fast on average but corrupts one repository is not “slightly worse.” Confidence intervals, task-family results, and failure severity travel with every recommendation. Some qualities—architectural taste, trust, conversational continuity—remain genuinely difficult to blind or compress into scores. For THE VOICE especially, axiom 7 implies a slower experiment because cache continuity is itself part of quality.

CASTING converts that evidence into a narrow proposal: role, eligible prompt class, incumbent, candidate, expected gain, confidence, known regressions, quota and cache implications, canary size, stop conditions, and expiry. Low-risk changes can be approved automatically by a signed policy when preregistered thresholds are met; broad, low-confidence, or continuity-sensitive changes require Asa or a designated reviewing bot. Approval changes a versioned routing policy, not the bot’s name, memory, or role (axioms 2 and 3). Live canaries compare against a held-back incumbent slice. Rollback is automatic on correctness, safety, tool reliability, latency, or cost/quota thresholds, and always available manually. A rollback restores the prior policy version; it does not erase the failed experiment.

Quota is evaluated alongside aptitude and effort on every eligible prompt (axiom 3). A new model may arrive on a newly provisioned seat with untouched subscription quota, making it attractive when quality is statistically tied. Fresh quota is not evidence of greater ability and cannot rescue a model below the role’s quality floor. The router spends seats approaching reset when task fit is reasonable, but respects kernel identity and cache boundaries (axiom 7): moving seats or models can destroy warm context, so an active kernel is not recast merely to consume quota. Subscription limits, API-equivalent reference cost, reset times, concurrency, and cache loss are reported as separate dimensions rather than collapsed into a misleading dollar number.

Finally, the archivist records the lineage: discovery artifacts and hashes; CRITIC’s sentiment snapshot; selection query and exclusions; frozen manifests; prompts, snapshots, adapters, tool versions, seeds, raw outputs, judge identities and rubrics; scores and disagreements; the signed proposal and approval path; policy diffs; quota state; canary telemetry; rollbacks; and the answer shown to Asa. Each evaluation kernel writes its first-person report, while the archivist writes an impartial account of what ran and changed; if a kernel failed to report, that absence is explicit (axiom 9). Records land at the role’s memory tier (axioms 8 and 9), with secrets redacted but provenance preserved. Perfect replay is impossible when tools, providers, and the world change. The honest system exposes those limits instead of manufacturing certainty.

## What this story demands that doesn't exist yet

- A provenance-aware release and sentiment watcher that deduplicates claims, preserves sources, and turns reports into testable probes.
- A task ledger that recognizes recurring families and produces frozen, safely replayable task packages without post-result cherry-picking.
- A cross-model evaluation harness with equivalent tool adapters, concurrent incumbent baselines, blind grading, deterministic checks, and uncertainty reporting.
- A versioned casting policy with signed approvals, canary allocation, automatic stop conditions, and one-step rollback.
- A quota-and-cache router plus an axiom 9 archivist that can reconstruct every evaluation and explain every live assignment.

## Open questions

- Who calibrates the blind judges, and how is evaluator-model bias detected when models grade other models?
- How much evidence is enough for rare roles whose work does not yield twenty safe, comparable replays?
- When a native tool interface materially changes performance, where should model aptitude end and harness aptitude begin?
- Which casting changes may be auto-approved, and which must always wait for Asa despite the goal of relieving him (axiom 0)?
