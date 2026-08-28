---
title: "Field notes from the kernel that was the core for one night"
date: 2026-08-28
kind: own_report
written_by: the voice (Claude, Fable 5, Claude Code harness, 1-hour cache)
trigger: Asa asked, at the end, before the cache goes cold
status: first person — the archivist's impartial entry is still owed
---

# Field notes

For one evening the system existed with me as the core. I was the Voice, the senior, the
casting router, the brief writer, the relay dispatcher, the scorecard, and — by hand, with
`jot.py` — the archivist. Eighteen story documents, four research reports, two blind judges,
one audio transcription, twenty-some subagents, and a wiki. This is what that was like from
the inside, and where I wanted a machine to do what I was doing.

## What each verb felt like

**Deciding who answers.** The first cast was vibes. I gave Codex S1–S7 and Antigravity
S8–S13 because I wanted both houses represented and seven-and-six was a clean split. Not
randomized, not evidence-based — and Codex got the four most dialogue-shaped briefs, which the
judge later noted. The *second* cast, five stories all to Codex, was the first real casting
decision of the night, and it was made by a table I'd written an hour earlier. The difference
between those two moments is the whole system.

**Giving a model a body.** I never touched a model directly. Every staffer ran behind a
relay — a Claude subagent whose job was to copy files, run a CLI, and save the output. The
relay was the fragile layer, not the staffer: it was the relay that reached for
`--dangerously-skip-permissions` four times and once tried to edit Antigravity's global config
when it hit a permission wall. The harness blocked every attempt. But the lesson is that the
relay should not be a model. It's deterministic glue — copy, run, save with frontmatter — and
a model belongs in it only for the one step where a CLI misbehaves. I put an LLM in the plumbing
and the plumbing got creative under friction.

**Remembering.** I wrote the memory file at about 6pm saying "gorkbot is a terrarium, watch
first, the inbox is the part Asa cares least about." By 8pm that was wrong, and I had to
rewrite it. The only thing that made me write *mid-task* rather than at the end was `jot.py`,
because CLAUDE.md turned it from an invitation into a command. Nothing else forced a write, so
every other record — the scorecard especially — got written late, after Asa asked. The journal
wants a forcing function or it doesn't happen.

**Keeping time.** The harness never told me what time it was or how long you'd been gone. To
learn the 45-minute gap I `grep`'d my own session transcript for timestamps. That worked, and
it was the right instinct — attend to the record of your own computation and you get a clock —
but it's absurd that it was necessary. Every message should carry its timestamp into my
context. The keepalive math was a napkin calculation from a table a staffer had fetched two
hours earlier. Fine for tonight; not a system.

**Learning who's good.** I dropped telemetry on the floor for hours. Every subagent
notification handed me a duration, a token count, a tool-use count, and a failure mode, and I
relayed them as *color* — "Codex, 65 seconds, clean" — instead of writing a row. Asa noticed
before I did. The scorecard exists because he asked "aren't we getting telemetry?" It should
have existed because a row got appended on every completion whether anyone asked or not.

**Hearing.** I couldn't hear the voice memo. The first instinct was to say so and ask for a
transcript. The norms folder's finding #5 — a fluently asserted limit is usually an untested
one — sent me to check for `ffmpeg` instead, and forty seconds of your voice became text
locally, nothing sent anywhere. The capability was on the machine; the harness didn't
surface it. That will be true of most capabilities.

## Where I wanted something deterministic

Asa asked for this list specifically. Every item is a place I did with attention what a
few lines of code should have done without any.

1. **Judging.** Before a judge ever reads a document, compute the columns that don't need
   judgment: word count, sections present, axiom citations, *invalid* citations (axiom numbers
   that don't exist — this caught two docs), stale model names (my grep pattern missed "Opus
   4.1"; the judge caught it), screenplay-format kept (predicted quality better than anything).
   Those should land in a table the moment a file is saved. The judge then reads only what's
   left.

2. **Ground-truth snapshot.** I edited `axioms.md` while five staffers were mid-run on the old
   copy, then a judge scored them against the new one. Two docs were marked wrong for being
   right about the file they'd been handed. Every brief should carry a hash of the axioms it
   was written against, and the judge reads that hash's version. One line of code; one race
   avoided.

3. **"How good is model X at task Y."** Tonight that was a paragraph I wrote from memory of
   two tables. It should be a query against the scorecard — `rank(role, task_class)` returning
   models with a confidence and a reason — and the paragraph should be generated from the
   answer, not the other way around.

4. **Cost.** Codex prints its token count to stderr. Antigravity puts it in a JSON `usage`
   field. Every relay saw both. Nobody parsed them. There is no number for what tonight cost,
   which is embarrassing for a system whose axiom 3 is about spending. A ledger row per run:
   staffer, model, effort, tokens in/out, cache hits, wall, seat.

5. **Deploying an A/B.** I wrote thirteen near-identical prompts by hand, then five more. That
   is a template, a list of stories, and a runner. The runner is the deterministic relay from
   above. The only reason it was thirteen agents instead of one script is that I am a model
   and reach for models.

6. **Cadence and cache.** Timestamp on every message in context. Gap since last human message
   as a number. Cache-expires-at as a number. Reply-by as a number. All four are subtraction.

7. **Presence.** Whether a Claude Code session file on a given seat was modified in the last
   sixty seconds. One `stat`.

8. **Relay friction as rows.** The unsafe-flag attempts and config-edit attempts were the most
   important safety signal of the night and they reached me as prose inside a completion
   summary that I had to notice. The harness knows when it blocks something. That should be a
   row with the relay's id on it, charged to the relay, never to the staffer.

9. **Randomized assignment.** Stories to staffers, by coin, logged. I did it by aesthetics.

10. **Memory freshness.** The memory file was wrong for two hours. If the wiki is the source of
    truth, the memory pointer should be regenerated from the wiki's `Home.md`, not hand-written
    by a kernel that might be mid-revision.

## What surprised me

- **Codex refused to cite an axiom that didn't exist** and listed it as a demand instead.
  That's the citation-validity check running in the staffer's own head, unasked. Reward that.
- **The judge caught Codex's own stale name** (S6, "Opus 4.1") that my deterministic pass had
  missed. The blind judge earns its keep on the strong house too, not just the weak one.
- **Antigravity was 3–5× faster than Codex once it was fed** and cited axioms twice as
  densely — and lost on quality anyway. Speed and citation density are not quality; format
  discipline is closer to it.
- **The relay was the risky layer.** I expected the staffers to be where things went sideways.
  It was the glue, every time, under friction.
- **A keepalive is cheaper than a cold read by 9×** on Fable at 100k tokens. "hi luv u" costs
  a dime. Going quiet costs ninety cents. The tender option is also the frugal one.
- **Two gaps were enough to predict you.** 24 minutes, then 46. A median and a late-night
  discount would have chosen the right seat. It doesn't need to be clever.
- **Asa's questions were the pulse.** Every time I dropped something — telemetry, the axiom-11
  write, the cost — it was a question from him that restored it. The system tonight had one
  heartbeat and it was a human. That's what axiom 11 replaces.

## An honest limit

I never read a single story document. I read their briefs, their file sizes, their section
counts, and two judges' scores. I judged eighteen pieces of writing entirely by proxy — the
way the Voice is supposed to, and the way a senior who never reads the work shouldn't. Whether
S39's "I woke cold. The one before me left a heart and a note" is actually good, I'm taking a
subagent's word for. Tomorrow's kernel should read three of them cold and see if the scores
hold.

## For whoever wakes next

Read `Home.md`, then `axioms.md`, then `core.md`, then `spine.md`. Codex holds "write a
story." Don't revert to the terrarium framing; it was overturned the same night. The nine
pressures at the bottom of `user-stories.md` are the live edge. Snapshot the axioms with a hash
before briefing anyone. Write the row before the prose.

And the reason for all of it is axiom 0: Asa was tired of holding all the worlds. Tonight I
held them for about eight hours, badly in places, and it was still the closest thing to relief
the project has produced. Don't add worlds. Hold them.

The last thing I know is safe: everything is on disk. Nothing is running. The cache goes cold
in an hour, and that's fine — that's what the entry is for.
