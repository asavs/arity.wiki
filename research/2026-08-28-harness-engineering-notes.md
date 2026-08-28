---
title: "Harness engineering — the six-layer playbook, read against gorkbot"
date: 2026-08-28
source: "'Harness Engineering: Agent = Model + Harness, The 6-Layer Production Playbook' — independently compiled Aug 2026 (header says Google; front matter says not affiliated or endorsed). Extracted text in 2026-08-28-harness-engineering-playbook-source.txt. Sent by Asa."
---

# What it says, in one breath

Agent = Model + Harness. Six layers: **guides** (feedforward: AGENTS.md, each line a past
failure), **sensors** (feedback: linters, tests, validators first; LLM-as-judge only when a
rule can't be deterministic, and then as advice not a gate), the **agentic loop** (plan,
execute, verify, fix; bounded by retries, time, tokens, dollars, tool calls; escalate with a
decision packet), **memory** (the filesystem; checkpoint files; the recovery test), **permissions**
(the harness is the security boundary; scope/rate/reversibility/visibility; least privilege),
**observability** (start/finish, tool outcomes, cost per task, trip wires). The **ratchet**: every
failure becomes a permanent fix at the strongest layer — memory < prompt < guide < sensor <
environment. Evidence that harness beats model: same Claude Sonnet 4.5 from 30.9% to 74.6% on
GAIA; LangChain 30th → 5th on Terminal Bench with no model change; Can.ac's **hashline** —
15 of 16 LLMs improved by changing only the edit/tool format. Multi-agent: typed handoffs,
shared *state* not shared *context*, an independent verifier no producer can override.

# Read against what we built this week

| Playbook layer | gorkbot | Status |
|---|---|---|
| Guides | `axioms.md`, `staff-conventions.md`, role personas, the brief | exists; not yet dated line-by-line ("a guide with 200 undated lines is technical debt") |
| Sensors | `glean.py` (computational), the blind judge (inferential) | built in the right order — deterministic first, judge as advisory — by accident, then on purpose |
| Agentic loop | the harness loop in `gorkbot.py`; the trial's run step | bounds exist for handoff depth/budget; **no wall-clock, dollar, or tool-call budget yet** |
| Memory | tiers, two accounts, the archivist, checkpoint = own report | the recovery test is S7; passed in demo |
| Permissions | roles as denial sets; OS user; key proxy | in-process only; the playbook's "harness is the boundary" is axiom 2's denial idea said harder |
| Observability | `store/*.jsonl`, FACTS.json, RELAY.md, start/end .ts | partial; **no trip wires**; cost per *verified* task is the metric and we don't have it |

Where the playbook and the wiki say the same thing in different words:

- "Every handoff includes task identity, artifact pointer, evidence, assumptions, deadline" = our
  `TaskRecord` and axiom 1's "a record, not a message."
- "The verifier must be independent; producer bias is real" = the trial's judge from a third
  house, and axiom 9's archivist that records and never continues the work.
- "Shared state, not shared context" = tiers by distance (axiom 8) and the red phone as channel
  log, not a group chat everyone reads.
- "Count completed tasks that needed no manual intervention and still produced acceptable
  evidence" = the validity gate plus `calls_look_real`, generalized.
- The ratchet = the pressures list, the friction ledger, and `norms-metacognition/`.

Where it corrects us:

- **Budgets.** Table IV: max retries 3, wall 30 min, tokens 100k, $5, tool calls 50, and a
  defined stop that returns the best artifact. Tonight Claude ran 39 minutes and $19.75 with no
  bound but its own judgment. The loop needs a capability budget as data, like the cache table.
- **Trip wires.** "Same error repeats 3× → escalate," "cost exceeds 2× average → pause,"
  "new domain contacted → block." We have none. The relay reaching for the unsafe flag four
  times was a trip wire that didn't exist.
- **Guide hygiene.** Date every rule; remove rules a sensor now enforces. The axioms are dated
  by session, not by line.
- **Sensors that pass 100% are suspicious.** Antigravity's canned-response harness passed its
  own demo. The playbook's "adversarial tests" is the stub detector, generalized.
- **When not to build a harness.** One-off, exploratory, creative → the conversation is the
  harness. Most of tonight's *thinking* correctly had none; the *fan-outs* needed one.

# On "read and copy, or use outright"

The playbook's inner/outer split settles it. **Inner harness** = what the lab bakes in
(tool-calling, safety, context). **Outer harness** = what the product team builds around the
model — guides, sensors, permissions, memory, observability. omp and Hermes are *outer*
harnesses built by other teams, and very good ones: omp is hashline + prewalk + snap-compact,
i.e. the sensor/edit/compaction research shipped; Hermes has the browser-with-your-logins
transport, skills that ratchet, and a channel-shaped UI.

So per axiom 12: **use them outright behind the seams, and copy only what has to be ours.**

- Harness seam → **use omp** (and Codex, Claude Code on home turf). Proven tonight: Gemini via
  omp ran; Gemini via Antigravity couldn't. Don't write a loop; write the ACP client that talks
  to theirs.
- Browser/social transport → **use Hermes' real-profile browsing** for brokie's operator: it's
  a consent-gated copy of your own logins, snapshot not live profile, tools named
  `browser_navigate/click/type/...`. It is *not* an isolation boundary (their words) — the
  operator role gets it as a denial-scoped tool, never the Voice.
- What stays ours because nobody else has all three: the **composer** (brokie + cocktail +
  megaminds read together), **continuity** (identity tuple, two accounts, tiers), and the
  **trial**. Read omp and Hermes for *how they do* guides, sensors, and compaction; copy the
  pattern; never fork the code.

The test for "copy vs use," from the playbook's own ratchet: if a seam fails and the fix
belongs in *their* layer, file it upstream (mcp-cocktail's exhaust pipeline already knows how).
If the fix belongs in the composer, the record, or the trial, it's ours.
