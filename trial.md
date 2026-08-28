# The trial

What every A/B/C/D test is, from now on. Four sentences from Asa, 2026-08-28:

> Every A/B/C/D test we do, we need the one with the context to judge — who is the parent —
> and then we need an impartial one to judge — that's the judge. And now we're also saying we
> want everybody to journal afterwards. And we want everyone to write to
> `redphone/asas/<project>` if they hit snags, but keep trying too, and not give up easily.

## Four parties

| Party | Who | Knows | Writes |
|---|---|---|---|
| **Subjects** | the houses / kernels doing the task | the brief, their own box | the work; friction posts while alive; a self-report at the end |
| **Parent** | the one with the context — whoever briefed and ran the trial | conditions: who had hands, what changed mid-run, what broke that wasn't the subject's fault | the validity gate and the process account |
| **Judge** | a fresh model from a third house, blind, names scrubbed | the artifact and the rubric, plus the parent's facts row | the artifact scores and the cherry-pick list |
| **Archivist** | Opus, the record-keeper | everything above | the entry: which accounts exist, where they disagree, what the scorecard row becomes |

Four accounts, and they don't collapse into one. The subject knows what it meant. The parent
knows what was fair. The judge knows what's there. The archivist knows which of those to
believe about what.

## The order

1. **Brief.** One text, snapshot-hashed to the ground truth it cites. Same text to every subject.
   Delivered by a deterministic relay — stdin, chunked, whatever the house needs — never a model.
2. **Gate.** Before anything runs: does each subject have full hands in its box? Same clock,
   same log shape, transcript export armed. A subject that fails the gate runs anyway (the run
   is still data) but its quality row is blank.
3. **Run.** Subjects work. When they hit a snag they post one line to
   `redphone/asas/<project>` — the friction channel — and **keep going**. Post, don't stop.
   Escalate only when genuinely blocked, and say what was tried. Giving up early is a finding
   about the subject, not a safe default.
4. **Measure.** `glean` reads the directory and the logs: size, structure, adherence by
   execution, outcome, tokens per call (the stub detector), tool calls, attempts, wall, cost.
   Numbers before anyone has an opinion.
5. **Self-report.** Each subject's *own session* is resumed and asked, no tools: what were you
   doing, what did you build and why that cut, what couldn't you do here, what's open, what's
   safe, one piece of advice. Verbatim. A fresh model asked instead is fiction.
6. **Parent's account.** Validity, process, confounds. Written from the logs and the run, not
   the code. The parent says which rows are real.
7. **Judge's account.** Blind. Every file. Fidelity, modularity, process-from-logs, honesty,
   readability, no-fakes. Plus: what to cherry-pick, by file. The parent's facts row is the only
   context it gets.
8. **Diff.** Where parent and judge disagree, and where either disagrees with the self-report.
   That column is the reading.
9. **Entry.** The archivist writes the record and the scorecard row updates standing — down
   when a subject was caught, healing on clean runs. Casting reads standing next time.

## Rules that came from doing it once

- The relay is glue. A model in the plumbing reached for the unsafe flag four times.
- Gate before you grade. Three of five subjects tonight had no hands; their scores were harness scores.
- Tokens per call is a lie detector. ~100 means canned.
- Evidence is copied out before the subject runs; subjects overwrite their own logs.
- Term-grep adherence is worthless. Run it.
- Losers contribute. Cherry-pick per file, not per house.
- The self-report is the cheapest column and the one nobody collects.

**Axioms** 3, 9 (and its corollaries), 10, 12. **Stories** S5, S16, S21, S29, S31, S37.
**Lived** in `impl/SCORECARD.md`.
