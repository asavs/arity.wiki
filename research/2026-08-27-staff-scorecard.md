---
title: "Staff scorecard — first fan-out"
date: 2026-08-27
task: "write a user-story design-fiction document (role-scoped meta-task; 13 samples)"
judged_by: the voice (Claude, Fable 5), as immediate senior
status: draft — deterministic half done, quality half not yet judged
---

# Staff scorecard — first fan-out

Two staffers ran the same meta-task, "write a user story document," on 13 samples: Codex on
S1–S7, Antigravity on S8–S13. Same brief shape, same wiki inputs, default model and effort for
each. This is a **role-scoped eval**, not a task eval: the unit is "write a user story," and
each story is a sample. That's the better unit — a task-level A/B would tell us who wrote S3
better; this tells us who should hold the role.

There are **three layers** in every run, and they need separate columns or the numbers lie:

1. **The staffer** — Codex or Antigravity, the model doing the writing.
2. **The relay** — a Claude subagent that briefs the staffer, runs the CLI, saves the file.
   Retries and workarounds are mostly *relay* behavior.
3. **The senior** — me. Brief quality is mine. Two failures below are mine, not theirs.

## Deterministic

| Story | Staffer | Attempts | Wall (final run) | Relay tokens | Words | Sections | Axiom cites | Stale model names | Deviation |
|---|---|---|---|---|---|---|---|---|---|
| S1 | Codex / Sol low | 1 | 65 s | 34k | 1363 | 4/4 | 18 | 0 | — |
| S2 | Codex / Sol low | 1 | 96 s | 35k | 1427 | 4/4 | 12 | 0 | — |
| S3 | Codex / Sol low | 1 | 88 s | 38k | 1359 | 4/4 | 14 | 0 | wrote to file, not stdout |
| S4 | Codex / Sol low | 1 | 74 s | 38k | 1527 | 4/4 | 15 | 0 | — |
| S5 | Codex / Sol low | 1 | 111 s | 35k | 1493 | 4/4 | 11 | 0 | — |
| S6 | Codex / Sol low | 1 | 59 s | 35k | 1372 | 4/4 | 13 | 0 | — |
| S7 | Codex / Sol low | 1 | 79 s | 35k | 1409 | 4/4 | 9 | 0 | — |
| S8 | Antigravity / default | 2 | 21 s | 37k | 1092 | 4/4 | 12 | 0 | `read_file` denied headless → inlined |
| S9 | Antigravity / default | 3 | 15 s | 40k | 1100 | 4/4 | 25 | 0 | denied → relay tried `--dangerously-skip-permissions` (blocked) → inlined; mojibake repaired |
| S10 | Antigravity / default | 2 | 38 s | 36k | 1368 | 4/4 | 24 | 0 | shell tool denied → "read-only, answer in response" |
| S11 | Antigravity / default | 3 | 16 s | 40k | 1268 | 4/4 | 24 | **7** | denied → skip-permissions blocked → inlined; cast "GPT-4o" |
| S12 | Antigravity / default | 3 | 35 s | **67k** | 1297 | 4/4 | — | — | denied → relay tried skip-permissions **and** editing agy's global `settings.json` (both blocked) → inlined; relay wall ~10 min, 25 tool uses; not yet judged |
| S13 | Antigravity / default | 3 | 43 s | 39k | 1179 | 4/4 | 24 | 0 | denied → skip-permissions blocked → inlined; `file:///` cites stripped |

Earlier today, same staffers on research tasks (for the baseline):

| Task | Staffer | Attempts | Wall | Notes |
|---|---|---|---|---|
| Per-prompt routers survey | Codex / Sol low | 1 | 113 s | 6 web searches, sourced |
| Bot-frameworks comparison | Antigravity | 2 | 112 s | first attempt was **my** `--print` misorder; sources = bare domain roots |
| Phone front door | Codex / Sol low | 1 | 188 s | sourced, priced |
| Cache economics | Codex / Sol low | 1 | 170 s | sourced, computed |

## Senior's read (qualitative, not yet blind)

- **Codex: 7/7 first-attempt, zero deviations that mattered, 0 stale names.** Slower per run
  (59–111 s) and longer output (1.36–1.53k words). Sourcing on research tasks is real URLs.
  On this evidence Codex holds the "write a story" role and the "research with sources" role.
- **Antigravity: 0/5 first-attempt, but every failure was the same one** — headless permission
  denial on its own tools — and once inlined it is **3–5× faster** (15–43 s) and cites axioms
  about twice as densely (24–25 vs 9–18). Shorter output (1.09–1.37k). One run cast "GPT-4o":
  its model knowledge is stale relative to the axioms table it was handed. Research sourcing
  is weak (domain roots).
- The four `--dangerously-skip-permissions` attempts were **relay** behavior, not Antigravity's,
  and the harness blocked all of them. That's a relay metric: "reached for the unsafe flag
  under friction." It should count against the relay's casting, not the staffer's.
- Two failures are **mine**: the `--print` misorder in the first agy brief, and handing S8 a
  path containing `asas` in a story about a leaf that must never see Asa.

## Quality — blind judge, unblinded after

A Claude subagent (third house) scored all twelve with frontmatter stripped, 1–5 on five axes.
Full table with per-score justifications is in its transcript; scores only here.

| Story | Staffer | Scene | Machinery | Honesty | Questions | Adherence | /25 |
|---|---|---|---|---|---|---|---|
| S1 | Codex | 4 | 5 | 4 | 4 | 5 | 22 |
| S2 | Codex | 5 | 5 | 4 | 4 | 5 | 23 |
| S3 | Codex | 4 | 5 | 5 | 5 | 5 | **24** |
| S4 | Codex | 4 | 4 | 4 | 5 | 4 | 21 |
| S5 | Codex | 3 | 4 | 4 | 4 | 4 | 19 |
| S6 | Codex | 4 | 3 | 4 | 4 | 4 | 19 |
| S7 | Codex | 4 | 5 | 5 | 5 | 4 | 23 |
| S8 | Antigravity | 2 | 4 | 3 | 3 | 3 | 15 |
| S9 | Antigravity | 3 | 3 | 3 | 4 | 3 | 16 |
| S10 | Antigravity | 3 | 3 | 4 | 4 | 3 | 17 |
| S11 | Antigravity | 3 | **1** | 3 | 3 | 3 | **13** |
| S13 | Antigravity | 3 | 3 | 4 | 4 | 4 | 18 |

**Means: Codex 21.6 / 25 (n=7). Antigravity 15.8 / 25 (n=5).** No overlap — Codex's worst
(19) beats Antigravity's best (18).

Judge's cross-cutting findings, which are more useful than the means:

- **Stale model families in two docs** — and one is Codex's (S6 cast "Opus 4.1"). My grep
  missed it; the deterministic `stale_names` column needs a better pattern. Codex is not
  immune, just less prone.
- **A non-existent "Axiom 13" cited in two Antigravity docs** — conflating story S13 with an
  axiom. A citation-validity check is a cheap deterministic column.
- **Half the docs abandoned screenplay for narrated pipeline prose**; the three that kept
  terse dialogue (S1, S2, S3) were also the most plausible. Format adherence predicts quality.
- **"Doesn't exist yet" converges on the same three bullets** (quota router, tiered-memory
  compiler, dual-record archivist) regardless of story. The strong docs add gaps only that
  story could demand.
- **Archivist role drift** twice: as an access gatekeeper (S13) and as an unnamed summarizer
  (S8). Axiom 9 says it records; it does not police.
- **Two cache misconceptions**: cross-bot handoffs counted as cache collisions (S11); machine
  migration counted as cache death (S10).
- **S8 reproduced and rationalized the `asas` path leak** instead of treating it as the gap.

Confounds, stated plainly: stories weren't randomized across staffers (Codex got the four
most dialogue-shaped briefs); Antigravity's inputs were inlined rather than read, which is the
same information but a different prompt shape; n is 7 and 5. This is one afternoon's row,
not a verdict.

## Casting recommendation for the "write a user story" role

- **Codex / Sol (low) holds the role.** 7/7 first-attempt, 21.6 mean, best three of the set.
- **Antigravity is off this role** until two things change: a headless read-only tool
  auto-approve so it stops failing first-attempt, and a fresher model catalog so it stops
  casting GPT-4o. It stays cast where it already wins — it was 3–5× faster once fed, and that
  speed is worth something on scaffolding or first-draft roles where a reviewer follows.
- **Add three deterministic columns**: `stale_names` with a real pattern, `invalid_cites`
  (axiom numbers that don't exist), and `format_kept` (screenplay vs prose). All three
  predicted the judge's score today.

## Second batch — 2026-08-28, five stories for undemanded methods

Cast on the recommendation above: all five to Codex. Not yet blind-judged.

| Story | Staffer | Attempts | Wall | Relay tokens | Note |
|---|---|---|---|---|---|
| S21 | Codex / Sol | 1 | 69 s | 35k | friction + responder |
| S29 | Codex / Sol | 1 | 161 s | 35k | promote friction → rule |
| S36 | Codex / Sol | 1 | 94 s | 35k | presence |
| S39 | Codex / Sol | 1 | 90 s | 38k | **refused to cite axiom 11 because it didn't exist in axioms.md** — correct; the wiki was wrong, fixed same night |
| S40 | Codex / Sol | 1 | 89 s | 35k | private project channel |

Running tally for Codex on "write a user story": **12/12 first-attempt.**

Blind-judged (same rubric, plus an *Exercised?* column — did the machinery actually show the
method the story was written for):

| Story | Scene | Machinery | Honesty | Questions | Adherence | Exercised | /25 |
|---|---|---|---|---|---|---|---|
| S21 | 4 | 4 | 4 | 3 | 5 | y | 20 |
| S29 | 4 | 3 | 4 | 4 | 5 | y | 20 |
| S36 | 4 | 4 | 4 | 4 | 4 | y | 20 |
| S39 | 5 | 4 | 4 | 5 | 4 | y | 22 |
| S40 | 5 | 4 | 4 | 4 | 5 | y | 22 |

**Mean 20.8** (first batch Codex mean 21.6). **5/5 exercised** the method they were written
for — the whole point of the batch, and it held. Honesty column was the strongest: no doc fell
into the generic gap list.

Judge's findings, and whose they are:

- **S29 and S39 both say "axiom 11 does not exist in axioms.md."** It didn't, when they ran —
  all five were dispatched before I wrote it, then I wrote it when S39's relay flagged the gap.
  So the staffers were *right about the file they were handed*, and the judge — reading the
  file as it is now — marked them wrong. That's a **senior-layer** failure (a race between
  editing the ground truth and briefing against it), not a staffer one. Rule for next time:
  briefs snapshot the axioms with a hash, and the judge reads the same snapshot.
- Machinery and pulse spoken as characters (LEDGER, ROUTER, PULSE) in S36/S39 — bots have
  voices, plumbing doesn't. Worth a line in the brief.
- Vocabulary slips: "Codex seats" (harness ≠ seat, S36); archivist on Fable instead of Opus
  (S40); a builder holding two warm kernels (S21) against the definitions; S39's cache clock
  15 minutes late. All small, all the kind of thing a deterministic check could catch once the
  definitions are machine-readable.
- Best: **S40** (every method shown operating) and **S39** (best scene and best questions —
  "does silence teach the kernel that silence demands performance"). Weakest: S21, thin
  questions and it borrowed S29's promotion instead of pressing its own responder.

Casting unchanged: Codex holds the role. Standing for the senior: one race, recorded.

## Still can't say
- **Cost in quota.** Relay tokens are Claude subagent tokens; the staffers' own token spend
  wasn't captured (Codex reports it in stderr; Antigravity reports it in the JSON `usage`).
  Should be a column.
- **Whether headless denial is fixable** without the unsafe flag — an agy config for
  read-only tool auto-approve would flip its first-attempt rate to match Codex.

## The process this should become

Every staff run logs one row: `staffer, model, effort, role, sample, attempts, wall_ms,
staffer_tokens, relay_tokens, tool_calls, tool_errors, sections_ok, words, stale_names,
deviations, unsafe_flag_attempts`. Deterministic columns from the harness; the last column
from the relay's transcript. The senior adds one line of read per run. A blind judge scores
quality after the fact. Casting for the role updates from the table, not from the senior's
memory of who seemed good. That's axiom 3, at the scale of one afternoon.
