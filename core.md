# The core

What's left when every plug is unplugged. Defined by what it does, then named.

**One sentence.** The core keeps a bot the same bot while everything underneath it changes —
model, seat, harness, channel — and decides, every prompt, who should be underneath it now.

## Five verbs, and where each one actually lives

| Verb | Methods | Lives in | Commons? |
|---|---|---|---|
| **Decides who answers** | `cast`, `rank`, `cadence`, `cold_cost` | Three projects composed: **brokie** (the library of the latest deals, inference prices included), **API cocktail** (every seat's quota and running cost), **megaminds** evals + agent archetypes (a global database of model performance across tasks, that everyone contributes to) | Yes — all three are useful to anyone, not just Asa |
| **Gives a model a body for a period** | `spawn`, `turn`, `die`, `write_report` | **Harness plugs**: pi (minimal), Claude Code, Codex, Antigravity, omp, Hermes. Don't build this. Maybe a voice or texting adapter. Originals welcome but not required. | — |
| **Remembers across bodies** | `tiers.*`, `archivist.*` | A **journal**. Easy to let get out of hand — be careful. The commons here is provenance (GitHub-shaped) and the memory systems everyone is building. | Yes |
| **Keeps time** | `pulse.*`, `probe` | A **tiny pi plugin**. Not a significant piece. | — |
| **Learns who's good** | `evidence.*`, standing | The improvement side of *decides*. Same object, later in time. | Yes — it's megaminds |

So the core proper — the part that's original and small — is three things:

1. **The composer.** The casting logic that reads brokie, cocktail, and megaminds together and
   returns a kernel. Nobody else has these three in one place because nobody else has all three.
2. **Continuity.** The identity tuple, the two accounts, the tier compiler — what makes a bot
   outlive a kernel. The journal, kept honest.
3. **The multi-kernel policy.** See below.

Everything else is a plug or a commons.

## The multi-kernel principle

> We generally want to almost always use multiple kernels to do a given task — unless it's the
> actual user-model conversation. But even then we might be able to A/B test some models, if
> the user is willing to answer the same question twice.

One task, several kernels, by default. Not for redundancy — for evidence. Every task is a
sample for the role's scorecard (axiom 3), so running two or three candidates on it costs
tokens once and pays back in casting forever. The exception is the live conversation with
Asa, which is single-kernel for continuity's sake — and even that can be A/B'd when Asa is
willing to answer twice. Tonight's story fan-out was this principle by hand: thirteen samples,
two staffers, a blind judge.

## What it is not

It doesn't talk (comms plugs). It doesn't think (models). It doesn't hold keys (the proxy). It
doesn't store bytes (the store). It doesn't run a model (harnesses). Unplug everything and the
core sits holding a roster, a ledger, a journal, and a clock, and knows who to cast the moment
a message arrives.

## Name

Unresolved. The definition says *continuity* and *composition*. In the trimurti it's the
maintainer. Candidates that fall out of the function, none chosen: **keep**, **tether**,
**marrow**.
