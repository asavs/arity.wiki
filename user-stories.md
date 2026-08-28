# User stories

One person, one voice, a staff. Each story names the axioms it exercises. A story with no
axiom behind it is suspect; an axiom with no story is untested.

## The voice

**S1 · Text from a walk.** I text the number a photo of a whiteboard and "make this the brokie
schema." The voice reads the photo, knows which project brokie is, hands the schema work to a
builder, and texts me back when there's something to look at. I never said which model.
→ 1, 6, 3, 8

**S2 · Call from the car.** I call the number and talk for ten minutes about what's bugging me
about the persona project. The voice remembers it on Friday when I bring it up again at the
terminal. Same voice, same memory, different harness. → 1, 6, 7, 8, definitions

**S3 · Sporadic conversation.** I send one message, then nothing for forty minutes, then
another. The voice was cast on a seat whose cache window fits that rhythm. I never knew
Anthropic wanted a reply within five minutes. → 7, 0

**S4 · The door to a worker.** The voice tells me the librarian flagged a contradiction in a
vendor page. I say "let me talk to the librarian" and I'm talking to the librarian — its
context, its memory, its tools — and then I'm back with the voice. → 1, 2, 8

## The staff

**S5 · A new model drops.** A release paper lands. By the time I notice, the staff has read it,
checked Reddit and Twitter, run it against the last twenty recurring tasks alongside the
incumbents, and the casting for two roles has changed. I can see why. → 3, 2

**S6 · A seat is about to reset.** Gemini's quota resets in an hour with 40% left. The router
routes everything it reasonably can through Gemini for that hour. I never looked at a
dashboard. → 3, 7

**S7 · A kernel dies.** A builder's context goes cold mid-task. It wrote its own report before
it died; the archivist wrote an impartial one after. The next builder picks up from both, and
the record shows which account is which. → 9, 8, definitions

**S8 · A leaf that doesn't know me.** A deep engineering bot fixes a Windows path bug. It was
told the task, the repo, and the rules — nothing about me. It didn't need to, and it did
better for not having it. → 8, 2

## The world

**S9 · Someone posts a problem.** A stranger posts to `redphone.com/asas`: "your free-for-dev
listing for Neon is stale." A bot verifies, fixes the listing, replies. I see it in my inbox
already resolved. If it couldn't fix it, I'd have gotten an email. → 10, 2

**S10 · I move house.** I stand up the whole thing on a different machine. The number ports,
the memory comes with, the staff is the same staff. Nothing I built lives on someone else's
server except the wire. → 5, 6

## The staff, among themselves

**S11 · Bots talking without me.** The librarian finds a contradiction, hands it to the
researcher, who asks the builder for a fix, who ships it and tells the archivist. I find out
from the voice, after, in one sentence. Nobody waited for me. → 1, 2, 9

**S12 · The system runs the terrarium.** The "give a model a VM and watch" experiment was one
project. Once the staff works, it runs that experiment itself — stands up the VM, seeds the
empty prompt, watches, and the archivist writes up what each model did with an empty afternoon.
The red phone is where the model on the VM can reach out, at minimum. → 2, 3, 9, 10

**S13 · Two people.** Someone else — a collaborator on mog, say — has their own voice and their
own staff. Our staffs need to hand work to each other on a shared repo without either of us in
the middle, and without either voice knowing the other person's memory. Might be hard. → 1, 8,
4, 10

---

## Seeded from the project folders

Mined 2026-08-27 from `C:\Users\example\Projects\` by a staffer reading READMEs and plans only.
Each cites its source.

**S14 · The thirteenth headspace.** I say "I want to take another run at headspace." The voice
doesn't open an empty directory. It knows there are thirteen eras and twenty git roots, that
the pitch sentence never moved, and it reads me the four convictions the last twelve rebuilds
kept insisting on before any builder touches a keyboard. The builder starts from the lineage,
not from my memory of it. → 8, 9, 0, 2
*`headspace-fable/LINEAGE.md` — "What carried between eras was the idea, restated from memory each time."*

**S15 · Thirty worktrees, four drives.** Mog checkouts are in `Projects\mog-*`,
`.codex\worktrees`, `C:\tmp`, and `AppData\Local\Temp\opencode`. I ask the voice "what's dirty
and what's already merged." Leaf bots inventory each one read-only, the archivist writes the
bucket recommendation, and I get one table with a keep / review / remove column and a
confidence. Nothing moves until I say so. → 2, 9, 8, 1
*`mog/notes/agent-scan-queue.md` — A01–A08 and the "report only — no delete, no commit" policy.*

**S16 · The bake-off that judges itself.** Six models build the same arena against one brief.
The harness renders, hashes, and scores them — and also writes down where its own check is
blind (a name-based collider regex that gave grok a free pass). The casting for "3D geometry
builder" updates from the scored result, and the blind spot is filed as a task for the harness,
not swallowed. → 3, 9, 2
*`mog-bakeoff/REPORT.md` — "Harness limitations (read before trusting a '0 violations')."*

**S17 · The keys expired Tuesday.** Three NVIDIA keys all expire on the same date; two Gemini
trials have 45 and 90 days of credit left; the proxy tracks budget but doesn't enforce it.
Mid-build a route 401s. The router already knew the expiry date, had drained the seat closest
to death first, and re-cast the builder on the seat with the most reset-time remaining. I find
out in the report, not from a stack trace. → 3, 7, 5
*`API cocktail/KEY_ROTATION.md`, `API cocktail/NEXT.md`, the expiry dates in `API cocktail.txt`.*

**S18 · Secrets in a text file.** Same file: account emails, passwords, API keys, all in
plaintext in my notes. A leaf builder asks for "the Gemini key." The voice hands it a scoped
credential from the vault, never the file, and never the other accounts. The deep bot gets
exactly one key for exactly one job, the same way it gets exactly one tool. → 8, 5, 2
*`API cocktail/API cocktail.txt` — the raw credential list.*

**S19 · Two brokies, one repo.** A builder is handed brokie and finds `1shit/` (zero-dep, "one
door" gate) and `main/` (0.2.0, OMP Librarian queue), both live, both README'd as *the*
Brokie. It doesn't pick one silently. It reports the fork to the voice, the voice asks me one
question, and the answer lands in the project-tier memory so the next builder never has to
ask. → 8, 9, 1, 0
*`brokie/1shit/README.md` vs `brokie/main/README.md`.*

**S20 · The upstream that refuses bots.** The Librarian finds a stale free-for-dev listing.
Brokie's upstream says in its own `CLAUDE.md`: no AI-edited contributions, PRs closed and
accounts blocked. The bot fixes it in my index, does *not* open a PR, and escalates to me by
email with the diff ready. The red phone rule — bots try, what they can't do comes to me —
includes "can't because they said so." → 10, 2, 5
*`free-for-dev/CLAUDE.md` — "This repository does not accept AI edited contributions."*

**S21 · A builder logs friction and keeps going.** A builder hits an OpenRouter 429 in a tool
burst. It doesn't stop and it doesn't ask me. It files one line to friction with an id, keeps
working around it, and a responder bot points it at the resolved friction from the last time
this happened on this machine. Two bots, no me in the middle, and the thread is findable by id
forever. → 2, 10, 9, 1
*`friction/README.md` — `friction log`, `friction responder`, `friction mine`.*

**S22 · Publishing is a procedure I'd forget.** Introspection-kernel is a `git subtree split`
of one directory inside pc-vitals-eval. The rules — sprint-only commits, never rewrite history
after a publish, keep KV snapshots out of git — are written down once. I say "publish the
kernel." A middle bot that knows the project runs the split, checks fast-forward, and refuses
if a mixed commit would make the public history lie. → 8, 2, 5
*`pc-vitals-eval/PUBLISHING-introspection-kernel.md`.*

**S23 · No CI, by design.** Civitai-pipeline has three test suites and no CI on purpose; the
SPA is the product; three retired surfaces live only in git history. A builder assigned a
scorer bug runs the pytest suite and the Vitest suite because the project tier told it which
two apply to `agent/scorer.py` and `mixerTree.js` ("must mirror"). It doesn't run Playwright
and it doesn't resurrect the terminal carousel. → 8, 2
*`civitai-pipeline/CLAUDE.md` — "all on demand — there is no CI, by design."*

**S24 · Find the July conversation.** Game grammar exists as `gg/`, `game-grammar/`, and
`game grammar/`, with snowglobe 1–3 and four loom labs, plus `asas-dream.txt` and
`fable-sol-eremus.txt` — transcripts I saved by hand. I say "what did Fable and I decide about
tokenization in July?" The voice finds it because the archivist had already filed those
kernels' accounts under the game-grammar tier, even though the kernels never wrote their own.
→ 9, 8, 7, 1
*`game grammar/`, `game-grammar/`, `gg/`.*

**S25 · The empty folder.** On August 21 I made `Projects\money\` and nothing else. Six days
later the voice says "you started something called money on the 21st and it's empty — was that
the API-cocktail budget thing, or new?" It remembers the intent from the call that day; I
don't have to. → 0, 1, 8, 6
*`money/` — created 2026-08-21, zero files.*

**S26 · Traps learned from my own transcripts.** mcp-cocktail mines every Claude Code
transcript on the machine for five failure shapes and turns them into PreToolUse guardrails.
When a new leaf builder is cast, it inherits the traps for its domain as hooks — not as a
memory of me, not as the biograph, just the rules. The staff got better without any single bot
getting bigger. → 2, 3, 8
*`mcp-cocktail/ROADMAP.md` — P1–P5 trap miner, `traps.json`, PreToolUse hook.*

## Seeded from the biograph and memories

Mined 2026-08-27 from the biograph, the per-project memory dirs, and the norms folder.

**S27 · One command short.** I tell the voice snakecharmer 0.7.1 is ready. It knows from the
biograph that the things I care about most stall exactly here: version bumped, notes written,
tag never cut, post never sent. So instead of agreeing, it says "tag and release now? I have
the notes," and does it in the same conversation. The stuff I don't care about ships fine
without help; this is the one place the voice should push. → 8, 1, 0
*`memory/user-asa-journey.md`; `biograph/daily/2026-08-16.md`*

**S28 · Don't ask me what I already told you.** I hand the voice a delegating call ("you're
the biographer, whatever works") and it comes back with a four-option structured question. I
reject it and answer in one terse line, again. The voice that knows me should know when
knowing me means not asking. Reserve the question for risk that is new, not for stakes that
are high. → 1, 8, 0
*`norms-metacognition/00-current-findings.md` (#3)*

**S29 · A papercut, logged and left behind.** A builder hits a cp1252 console crash on an
emoji marker. It writes the friction with an impact score in one tool call, hands the fix to a
subagent so its own context stays clean, and keeps going. Overnight a cron bot reads the pile
of (friction, resolution) pairs and files improvements. Nobody stopped, nobody emailed me. The
red phone is the outside door; this is the inside one, and the axioms don't have it yet.
→ 2, 9, 10
*`biograph/daily/2026-08-24.md`, `2026-08-25.md`*

**S30 · The bot that says it's waiting.** A wrapper delegates to a CLI and ends its turn with
"waiting for the monitor to notify me." It has actually halted; nothing is coming to wake it,
and the CLI keeps writing into a worktree nobody will commit. The archivist notices the kernel
died with an open promise and no live children, records it as orphaned, and the voice never
tells me "it's running" when it isn't. → 9, 7, definitions
*`norms-metacognition/2026-07-26-wrapper-phantom-wait.md`; finding #4*

**S31 · The reviewer that made it up.** The reviewer bot flags two P1 blockers: a missing test
file and a publish that "will fail." Both are false; `git show HEAD:path` and the green CI
prove it. That miss is evidence. The reviewer role's casting weights it, the model behind the
role loses ground on this task shape, and P1s from that seat come to me as hypotheses until it
earns them back. Getting better has to include getting worse on record. → 3, 2
*`memory/project_reviewer-can-hallucinate.md` (mog-template)*

**S32 · Show me the picks before the command runs.** The staff is about to provision a VM.
Before anything executes, the voice texts me one scannable list: shape, region, disk size,
service account, each with the alternative and one line of why. Last time I caught a wildly
oversized disk and a wrong label only after the command had run once. The voice managing the
staff doesn't mean the arbitrary decisions get made silently. → 1, 6, 5
*`biograph/people/asa-working-style.md` ("enumerate every arbitrary decision")*

**S33 · That machine isn't ours.** A builder needs a host for the friction inbox and finds
`pythia` on the tailnet, already running, already Ubuntu. It stops. Pythia is the Oracle VM I
gave to a model "to do as they please," and no bot of mine probes it, even read-only. It
provisions a fresh micro instead. "Mine over rented" needs a third state: mine, but given
away. → 5, 2, 8
*`memory/pythia-vm-off-limits.md` (friction); `biograph/daily/2026-08-24.md`*

**S34 · Which one looks it up.** I ask the voice to check whether Neon still gives 0.5 GB
free. The researcher owns the question; it sends a scout, because only the scout has network
egress; what comes back goes to the librarian, because only the librarian may write to the
catalog. When I said "the scout and the researcher overlap" the fix was to define roles by
what they're denied, and the denials don't overlap. Axiom 2 says aptitude; aptitude alone
left me with a mess. → 2, 8
*`archetypes/README.md` ("separated by denial"); `biograph/daily/2026-08-27.md`*

**S35 · The $0 rule and the expiring credit.** The router wants Grok's bot mode for a
chat-shaped job. It has no free tier, $120 a month, so it's out; that's the rule, not a mood.
The same router spends the $10 monthly Gemini credit before the $300 welcome credit because
the small one dies first, and it knows a GCP project with no billing account is a hard ceiling
while a budget only emails me. Quota-reset (S6) is one clock; expiry is another. → 3, 5
*`memory/project_billing_strategy.md`, `project_zero_cost_gemini_pattern.md`; `brokie-three-versions.md`*

**S36 · The staff and I share a seat.** Three Buzz seats and my own terminal all draw from one
Anthropic 5-hour bucket. It's 3pm, I'm mid-thought at the keyboard, and Fizz is about to fan
out twelve Sonnet subagents. The router sees I'm live on that seat and spreads the fan-out
across Gemini and Codex instead. The staff never starves the conversation I'm actually in.
→ 3, 7, 0
*`biograph/projects/buzz-night-watchman.md`; `biograph/projects/omp-harness.md`*

**S37 · The subject writes its own report.** A new model is up for the builder role. Part of
the evidence is a report on how it did, and that report is written by the candidate itself, in
its own voice, not ghost-written by the archivist and not by whoever runs the eval. The
archivist's impartial account sits beside it. Same rule as megaminds: a stand-in's prose
breaks the whole thing. → 9, 3
*`memory/report-authorship-rules.md` (megaminds)*

**S38 · I give it the floor.** I tell the voice "what do you want to do? burn the most Claude
you can, then go do that." It picks the missing bottom layer of game grammar, chooses an
18-agent workflow, builds marrow, and when the builder dies on a session limit a finisher
picks it up. The record shows I handed over, not that I asked. What I still can't get is the
loop without me: nothing heartbeats, nothing prompts itself. → 1, 2, 9, 0
*`biograph/daily/2026-08-25.md`; `2026-08-24.md` (heartbeat quote)*

## Written for methods no story demanded

Added 2026-08-28 after `methods.md` found five methods with no story behind them. We thought
of the ideas after the first thirteen; that's not the stories' fault.

**S39 · hi luv u.** I haven't said anything for forty minutes. The voice's kernel is warm on
a seat with a one-hour window and the odds I'm back before it closes are decent, so the pulse
posts a small true thing into our DM — a timestamp, or "hi luv u" — and the kernel answers with
almost nothing. Two hours later, with the odds gone, it lets the kernel go cold and the
archivist writes the entry. I never see a countdown. → 11, 7, 9, 0

**S40 · The project channel.** brokie has a private channel. The librarian, the researcher,
and whichever builder is on it post there — handoff records, friction one-liners, the
archivist's entries when a kernel dies. I'm a member; I mostly don't read it. When I do, I can
reply to any bot in-thread and I'm talking to that kernel. The Voice reads this channel to tell
me one sentence. → 1, 10, 8, 9

---

## Pressure on the axioms

Stories that don't fit cleanly. Each is a candidate amendment, not yet made:

- **S33** — axiom 5 needs a third state: *mine, but given away* (pythia).
- **S34** — axiom 2 says aptitude; the archetypes work says roles are separated by **denial**,
  and aptitude alone produced overlap. Both may be true: aptitude picks the model, denial
  bounds the role.
- **S29 / S21** — an *inside* friction door that isn't the red phone and isn't the voice.
  Axiom 10 covers the outside; nothing covers this.
- **S31** — axiom 3's "getting better" has to include **getting worse on record**.
- **S36** — axiom 7's cache/quota math has a human in it: the router must know when Asa is
  live on a seat.
- **S38** — nothing in the axioms makes the system prompt *itself*. Every story so far starts
  with Asa or a stranger. The heartbeat is missing.
- **S17 / S35** — quota reset (S6) and credential/credit **expiry** are two different clocks;
  axiom 3 names one.
- **The fan-out itself** — axiom 3's eval unit should be the **role's meta-task** ("write a
  user story"), with each specific task as a sample, not task-level A/B. And there are three
  layers to score — staffer, relay, senior — and the relay's retries must not be charged to
  the staffer. See [[research/2026-08-27-staff-scorecard]].
- **S8's path leak** — the leaf was handed `C:\Users\example\...` in a story where it must never
  see Asa. Axiom 8's tiers will fail at the filesystem level first.
