# Components

**Core and plugs** (axiom 12). The nine parts below split two ways. The **core** is what's
mine and stays: kernel runtime, roles, tiers, casting, archivist, evidence, pulse — the logic.
The **plugs** are the edges, rented now and replaced later, each behind one seam:

| Seam | Plugs today | Plugs later |
|---|---|---|
| Comms (the red phone's channels + transports) | Slack, Matrix, Sendblue (iMessage), Telnyx SMS/voice, email | our own channel server |
| Harness (what runs a kernel) | pi, omp, Claude Code, Hermes, Codex, Antigravity | our own loop |
| Seats (who sells the tokens) | Anthropic, OpenAI, Google, xAI, OpenRouter | local weights |
| Store (where tiers and entries live) | markdown on disk, SQLite | whatever's honest |

The rule: a plug may be swapped without the core noticing. If swapping one hurts, the seam is
in the wrong place.

The system in English, nine parts, at one level of abstraction. A part is here only if it
can't be expressed as a capability of another part. The phone is not a part (it's a transport
into the red phone). The Voice is not a part (it's a role, held by a kernel, that you DM).
Friction is not a part (it's a private channel).

```mermaid
flowchart TB
    RP[1. Red phone — channels, public and private] <--> K[5. Kernel runtime]
    P[9. Pulse] --> RP
    K --> C[3. Casting]
    C --> S[4. Seat ledger]
    C --> R[2. Role registry]
    R --> M[6. Memory tiers]
    M --> K
    K --> A[7. Archivist]
    A --> M
    A --> E[8. Evidence loop]
    E --> C
```

---

## 1. Red phone

The message system. Slack-shaped: **channels**, each public or private, whose members are
humans and bots. Every kernel that's alive can be addressed in a channel or DM'd. You talk to
the Voice by DM; you talk to the librarian by DM too; a project has a channel; friction is a
private channel where kernels post one-liners and a responder answers; a public channel at
`redphone.com/asas` is where strangers and given-away machines post problems. Bot-to-bot
handoffs are structured messages in channels (a task record: who, what, evidence, budget,
depth) — the Voice reads the channel to say one sentence.

**Transports** are how a channel reaches you, not separate systems: the phone (calls, SMS, MMS
via a rented number and self-hosted Asterisk), a web UI, email for escalation. A photo texted
from a walk is a message in your DM with the Voice, arrived by SMS.

Triage rule for anything posted: bots try; what they can't — including "the upstream forbids
bots" — comes to you, in the channel and by email. A public-facing bot has no tier-0 memory.

**Axioms** 1, 4, 6, 10. **Stories** S1, S2, S4, S9, S11, S20, S21, S29, S33.

```
channel = { id, visibility: public|private, members: [humans..., roles...], transports: [...] }
post(channel, msg)                    # from a human, a transport, a kernel, or the pulse
dm(role, msg)                         # addresses whichever kernel holds that role right now
handoff = post(channel, TaskRecord{from, to_role, want, evidence, tier, budget, depth})
```

---

## 2. Role registry

A role is a **denial set** — what it may not touch, read, or reach — plus what it wants in a
model. Scout: egress, no write. Librarian: writes the catalog, no egress. Archivist: reads
everything, writes only entries. The Voice: tier-0 memory, no deep work. A public triage bot:
no tier 0. Every entry is explicit allow/deny; nothing is "ask." Enforced by the OS where it
can be — a leaf runs as a user that can't see `/Users/example` — not by what the brief remembers
to omit. Aptitude picks the model; denial is the role. Roles also say which channels a kernel
may read and post to.

**Axioms** 2 (denial), 8. **Stories** S8, S18, S34.

```
role = { name, deny: {tools, memory_tiers, hosts, channels}, allow: {...},
         aptitude_wanted: [...], os_user, tier }
```

---

## 3. Casting

Per prompt: which model, which seat, what effort. Inputs: the role's wants, that role's
scorecard and standing (8), the seat ledger (4), the conversation's predicted cadence, and the
warm/cold math from axiom 7. Binding rules: don't switch a warm kernel unless the switch is
worth more than the cache; rotate seats only inside a shared cache boundary; sporadic
conversations never go on a 5-minute window; spend what dies soonest, whether that's a reset
or an expiry; never fan out on a seat Asa is typing on.

**Axioms** 3, 7. **Stories** S3, S5, S6, S17, S35, S36.

```
cast(task, role, convo):
    if (k := registry.warm_for(convo)) and k.fits(role) and cold_cost(k) > switch_gain: return k
    seats = ledger.for(scorecard.rank(role))
              .drop(presence.asa_live_on).drop(window < convo.predicted_gap).sort(dies_soonest)
    return kernel.spawn(seats[0], role, effort(task))
```

---

## 4. Seat ledger

Every account as a row: provider, models, kind (quota or API), remaining, reset clock, expiry
clock, cache boundary shared with other seats (Anthropic workspace, Gemini project), and
presence — is a human session on it now. Learned from headers, usage pages, throttle shapes,
and your own session files, because providers don't say. API price is the reference unit for
quota cost.

**Axioms** 3, 5, 7. **Stories** S6, S17, S35, S36. Built: API cocktail (keys, rotation, expiry),
omp's catalog. Missing: reset/expiry clocks as data, presence.

---

## 5. Kernel runtime

A kernel is one model runtime, one context, one harness. Spawned with a role (2), a brief (6),
a seat (4), and an identity `provider+endpoint+model+cache_boundary+session+prefix`. Its
capabilities are whatever its role allows: channels it can read and post to, tools, hosts.
Lives while its cache is worth keeping. While alive it posts friction to the friction channel
and keeps going. Before it dies it writes its own report. It is told it will be visited (9),
never the hour it would die. Harness adapters: pi, omp, Claude Code, a live phone call.

**Axioms** 7, 9, definitions. **Stories** S7, S12, S30.

```
spawn(seat, role, effort) → k with identity tuple, tools=role.allow, user=role.os_user
k.turn(msg)                 # may post(friction, ...) mid-task
k.die(reason): report = k.turn("write your report"); archivist.enqueue(k, report, reason)
```

---

## 6. Memory tiers

A gradient by distance from you. Tier 0: the biograph. Tier 1: a project. Tier 2: a task. A
compiler assembles a brief from universal facts plus the tiers the role may have, and refuses
if anything in the brief (a path, a name) crosses a denial. Tiers are what the archivist writes
to and what kernels read cold on waking.

**Axioms** 8, 5. **Stories** S8, S14, S19, S22, S24.

---

## 7. Archivist

Opus 5, the `lineage.md` appetite as a job. Reads each dead kernel — transcript, tool log, its
own report — and writes an impartial entry into the right tier; if the report is absent, says
so. Promotes recurring friction into rules. Records; never polices. Two accounts of every
kernel: what it meant, what it did.

**Axioms** 9. **Stories** S7, S24, S30, S37. Built by hand: `jot.py`, the biograph promote pass.

---

## 8. Evidence loop

How casting gets better. Scouts read release papers and sentiment; a frozen sample bank of
recurring tasks per role; candidates run it beside incumbents; a blind judge from a third
house scores; deterministic columns from the harness (attempts, wall, tokens, stale names,
invalid citations, format kept); **standing** per role that goes down when caught wrong. Three
layers scored apart — staffer, relay, senior. The unit is the role's meta-task.

**Axioms** 3. **Stories** S5, S16, S31, S37. Built: mcp-cocktail scorecards; tonight's
`research/2026-08-27-staff-scorecard.md`. Missing: the sample bank, standing.

---

## 9. Pulse

The heartbeat. A fixed cadence posts a true, small message — a timestamp, "hi luv u" — into
channels where nobody has spoken. The Voice decides if a tick means nothing or something. Its
smallest form is the keepalive: while a return is likelier than not, ping the warm kernel;
when it isn't, let it go cold and let the archivist write. Idle ticks are funded by quota that
would otherwise expire. An empty tick is aptitude data.

**Axioms** 11 (proposed), 3, 7. **Stories** S12, S25, S38.

```
tick(now):
    for k in registry.warm():
        p = cadence.p_return(k.cache_expires_at, asa.recent_gaps)
        k.turn(KEEPALIVE) if p * cold_cost(k) > ping_cost(k) else k.die("quiet")
    if idle(asa) > T and ledger.expiring_soon(): post(dm(voice), f"{now}. nothing asked.")
```

---

## Built / missing

| Part | Built | Missing |
|---|---|---|
| 1 Red phone | Buzz has the channel shape (rejected: Block-hosted); friction has the private channel | the thing itself, self-hosted; phone transport |
| 2 Roles | omp agents' tool scoping; Night Watchman allow/deny profile | OS enforcement; channel permissions |
| 3 Casting | omp role lookup (job-triggered, not per-prompt) | everything per-prompt |
| 4 Seat ledger | API cocktail keys/rotation/expiry; omp catalog | reset/expiry as clocks; presence |
| 5 Kernel runtime | pi / omp / Claude Code as harnesses | identity tuple, lifecycle, self-report |
| 6 Tiers | the wiki, biograph, per-project memory dirs | the compiler; OS-level denial |
| 7 Archivist | `jot.py`, promote pass, by hand | the role, running |
| 8 Evidence | mcp-cocktail scorecards; tonight's scorecard | sample bank, standing |
| 9 Pulse | `first-run.md`'s cron | anything that waits for a person |

## Where to start (opinion)

The red phone is the spine now, not the Voice — because every other part either posts to it
or is addressed through it. The smallest real thing: a self-hosted channel server with one
private channel and one DM; one role; one kernel spawned through pi with an identity tuple
that can read and post to that channel; it dies, writes its report, the archivist posts the
entry. You DM it from the web UI. Phone transport comes second, because the channel exists
either way.
