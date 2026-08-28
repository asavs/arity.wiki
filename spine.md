# The spine — five methods at rungs 0, 1, 2

The five methods `methods.md` found everything depends on. Each at three rungs: a diagram of
who calls it and what it touches, one paragraph of English a stranger could act on, and
pseudocode with data shapes. Rung 3 (Python) waits until a story tests it. Pretend no app
exists.

---

## 1. `redphone.post(channel, msg)`

**Rung 0**

```mermaid
flowchart LR
    H[human] --> P
    T[transport: SMS / call / web / email] --> P
    K[kernel] --> P
    PU[pulse] --> P
    PE[peer staff] --> P
    P[redphone.post] --> CH[(channel log)]
    P --> R{roles.enforce}
    R -- allowed --> D[deliver to members]
    D --> KM[kernels holding member roles]
    D --> TO[transports for human members]
```

**Rung 1 — English.** Everything that happens in the system happens as a message in a
channel. A channel has an id, a visibility (public or private), a member list of humans and
roles, and the transports its human members reach it by. `post` takes a channel and a message
— text, or a structured record such as a handoff or a friction line or an archivist entry —
stamps who sent it and when, checks that the sender's role may post there, appends it to the
channel's log, and delivers it: to every kernel currently holding a member role (as a turn),
and to every human member over whatever transport they're on. A DM is a channel with two
members. A phone number is a transport into the DM with the Voice. The pulse posts to
channels too, which is how "hi luv u" arrives. Posting never blocks on a reply.

**Rung 2 — pseudocode**

```
Channel  = { id, visibility: public|private, members: [Human|Role], transports: {Human: [Transport]} }
Message  = { id, channel, sender: Human|Role|Transport|Pulse, at, kind: text|handoff|friction|entry|keepalive, body, thread? }

post(channel, msg):
    msg.at = now(); msg.id = new_id()
    if msg.sender is Role:
        roles.enforce(sender_kernel, action=("post", channel))        # raises if denied
    log.append(channel, msg)
    for m in channel.members:
        if m is Role:
            k = registry.holder(m)                                     # may be None → wake cold later
            if k: k.enqueue_turn(msg)
        else:
            for t in channel.transports[m]: t.egress(msg)              # SMS, TTS, web push, email
    return msg.id

dm(role, msg):       return post(channel_for({asa, role}), msg)
handoff(from, to_role, rec):  return post(channel_for(rec.project), Message(kind=handoff, body=rec))
```

---

## 2. `cast(task, role, convo) → kernel`

**Rung 0**

```mermaid
flowchart TB
    C[cast] --> W{warm kernel for convo?}
    W -- yes, fits, cheaper to keep --> K1[return warm kernel]
    W -- no --> S[scorecard.rank role]
    S --> L[ledger: seats for those models]
    L --> F1[drop: asa live on seat]
    F1 --> F2[drop: cache window < predicted gap]
    F2 --> F3[sort: dies soonest]
    F3 --> E[pick effort]
    E --> SP[kernel.spawn]
    C -.reads.-> CC[cache.cold_cost]
    C -.reads.-> CP[cadence.predict]
```

**Rung 1 — English.** Every prompt asks: who should answer this. `cast` gets a task, the role
that owns it, and the conversation it belongs to. First it looks for a kernel already warm on
that conversation; if one exists, fits the role, and the cost of letting its cache die exceeds
what a better model would gain, it returns that kernel — continuity beats novelty while the
cache is worth money. Otherwise it asks the scorecard for models ranked for this role, asks the
seat ledger which accounts can run those models, drops any seat a human is live on, drops any
seat whose cache window is shorter than the conversation's predicted gap between messages,
sorts what's left by what expires soonest (a reset and an expiry are both deaths), picks an
effort level from the task's stakes and size, and spawns. Seat rotation inside a shared cache
boundary is free; across one it's a cold start, and cast knows the difference.

**Rung 2 — pseudocode**

```
Task  = { id, want, stakes: low|med|high, size: tokens_est, project }
Convo = { id, recent_gaps: [sec], last_at }

cast(task, role, convo):
    if convo and (k := registry.warm_for(convo)):
        if k.role_fits(role) and cache.cold_cost(k) > switch_gain(k, role): return k
    gap   = cadence.predict(convo)                                    # p50 seconds to next message
    cands = scorecard.rank(role, task.class)                          # [model...], standing applied
    seats = ledger.seats_for(cands)
    seats = [s for s in seats if not s.presence]                      # S36
    seats = [s for s in seats if s.cache_window >= gap or s.kind == api_cheap]   # S3
    seats.sort(key=lambda s: min(s.reset_at, s.expires_at))           # S6, S17, S35
    if not seats: return escalate(task, "no seat")
    s = seats[0]
    effort = "high" if task.stakes == high else "low" if task.size < SMALL else "medium"
    brief = tiers.assemble(role, task)
    return kernel.spawn(seat=s, role=role, brief=brief, effort=effort, convo=convo)
```

---

## 3. `kernel.spawn(seat, role, brief, effort) → k`

**Rung 0**

```mermaid
flowchart LR
    CA[cast] --> SP[kernel.spawn]
    SP --> H[harness adapter: pi / omp / claude code / call]
    SP --> ID[identity tuple]
    SP --> OS[os user from role]
    SP --> REG[(kernel registry)]
    H --> K[live kernel]
    K -.tools.-> TL[role.allow.tools]
    K -.channels.-> CH[role.allow.channels]
    K -.secrets.-> PX[seats.proxy — key never in the kernel]
```

**Rung 1 — English.** A kernel is born with everything it will ever be allowed: a seat (which
provider, which model, which account), a role (its denials and its OS user), a brief (the
compiled memory it may have), and an effort. `spawn` picks the harness adapter the role names
— pi for a leaf, the phone pipeline for a call — starts the runtime as the role's OS user so
the filesystem itself enforces the tiers, hands it only the tools and channels the role allows,
routes its model calls through a local proxy so the provider key never enters the kernel,
computes the identity tuple (`provider + endpoint + model + cache_boundary + session + hash(brief)`)
that the cache math and the archivist will both use, registers it as the current holder of the
role for this conversation, and returns it. The kernel wakes cold: the brief is all it knows.
It is told it will be visited; it is not told when it dies.

**Rung 2 — pseudocode**

```
Seat   = { provider, endpoint, model, kind, remaining, reset_at, expires_at, cache_boundary, presence }
Role   = { name, tier, harness, os_user, allow: {tools, channels, hosts}, deny: {...}, aptitude }
Kernel = { id, identity, role, seat, convo, harness_handle, born_at, last_turn_at, cache_expires_at, state }

spawn(seat, role, brief, effort, convo=None):
    h   = harness[role.harness]
    hnd = h.start(model=seat.model, system=brief, tools=role.allow.tools,
                  user=role.os_user, effort=effort,
                  model_endpoint=seats.proxy.url(seat))                # key stays in the proxy
    k = Kernel(id=new_id(), role=role, seat=seat, convo=convo, harness_handle=hnd,
               identity=(seat.provider, seat.endpoint, seat.model, seat.cache_boundary,
                         convo.id if convo else k_id, hash(brief)),
               born_at=now(), state=alive)
    k.cache_expires_at = now() + provider_window(seat)                 # axiom 7 table
    registry.add(k, holder_of=(role, convo))
    return k
```

---

## 4. `kernel.die(reason)`

**Rung 0**

```mermaid
flowchart TB
    T1[lifecycle.predict_death] --> D[kernel.die]
    T2[pulse: went quiet] --> D
    T3[cast.recast] --> D
    T4[task done] --> D
    D --> B[block new tool calls]
    B --> CP[kernel.checkpoint]
    CP --> RP[kernel.write_report — own account]
    RP --> TR[kernel.trace → evidence envelope]
    TR --> END[harness stops runtime]
    END --> REG[(registry: remove)]
    END --> AQ[archivist.enqueue]
    AQ --> AE[archivist.write_entry — impartial account]
    RP --> TW[tiers.write own report]
    AE --> TW2[tiers.write entry]
```

**Rung 1 — English.** Death is the one transition that makes memory. It's called when the
cache is about to break, when the pulse decides nobody's coming back, when casting moves the
role to a fresh kernel, or when the task is simply done. `die` first stops the kernel from
starting anything new, lets it reach a safe point — a committed patch, a closed transaction —
then gives it one reserved turn to write its own report: what it meant, what it believes it
changed, what's open, advice to whoever's next. It captures the evidence envelope (transcript,
tool log, diffs, timings, the identity tuple) out of band where the kernel can't edit it, stops
the runtime, removes the kernel from the registry so the role is unheld, and hands the envelope
and the report to the archivist. If the kernel died without reporting — provider eviction,
quota wall — the report is recorded as absent, and the archivist's account is the only one.
Both accounts land in the tier the kernel belonged to.

**Rung 2 — pseudocode**

```
Report   = { kernel, intent, believed_changes, why, open, last_safe_artifact, advice, identity }
Envelope = { kernel, transcript, tool_log, diffs, tests, timings, casting_meta, quota_used, ended_by }

die(k, reason):
    k.state = dying
    k.block_tool_calls()
    k.checkpoint()                                                     # never sever mid-step
    report = None
    if ledger.reserve(k.seat, REPORT_TURN):
        try: report = k.turn(REPORT_PROMPT, tools=[])                  # own account, first person
        except Death: report = None
    env = k.trace(); env.ended_by = reason
    harness[k.role.harness].stop(k.harness_handle)
    registry.remove(k)
    tiers.write(k.role.tier, kind=own_report, body=report or ABSENT(reason), by=k)
    archivist.enqueue(env, report, reason)                             # impartial account follows
```

---

## 5. `tiers.assemble(role, task) → brief`

**Rung 0**

```mermaid
flowchart LR
    CA[cast] --> A[tiers.assemble]
    A --> U[universal facts]
    A --> T0[tier 0: biograph — only if role.tier <= 0]
    A --> T1[tier 1: project — only if role.tier <= 1]
    A --> T2[tier 2: task]
    A --> PR[predecessor's two accounts, if recasting]
    A --> RU[promoted rules for this domain]
    A --> D{scan: any path, name, host crossing a denial?}
    D -- clean --> BR[brief]
    D -- leak --> X[refuse; log; escalate]
```

**Rung 1 — English.** This is the compiler that decides what a kernel knows. It starts with
the universal facts everyone gets — the date, the machine, the house rules. Then, gated by the
role's tier: the biograph only for the Voice and roles near it; the project's memory (lineage,
decisions, the fork that was resolved last time) for middle roles; just the task for leaves. If
the role is being recast from a dead kernel, it includes that kernel's own report and the
archivist's entry, labeled so the successor knows which is which. It adds any rules promoted
from recurring friction in this domain. Then — the step S8 proved necessary — it scans the whole
brief for anything that crosses the role's denials: a home-directory path, a person's name, a
host that was given away. If it finds one it refuses and says why, rather than shipping a leaf
that knows too much. The brief is the entire cold start; nothing else reaches the kernel except
what arrives later through its channels.

**Rung 2 — pseudocode**

```
Brief = { facts: [...], memory: [...], predecessor: {own_report?, entry?}, rules: [...], task: {...} }

assemble(role, task, predecessor=None):
    b = Brief(facts=UNIVERSAL_FACTS())
    if role.tier <= 0: b.memory += biograph.summary(for=task)
    if role.tier <= 1: b.memory += project.memory(task.project)          # lineage, decisions, forks
    b.task = task.context()
    if predecessor:
        b.predecessor = { own_report: tiers.retrieve(predecessor, own_report) or ABSENT,
                          entry:      tiers.retrieve(predecessor, entry) }
    b.rules = rules.for_domain(task.project, role)                        # promoted friction
    for leak in scan(b, role.deny):                                       # paths, names, hosts
        log.refuse(role, task, leak); raise BriefLeak(leak)                # S8
    return render(b)
```

---

## What the spine says about the plugs

Once these five are at rung 2 the seams are visible:

- `post`'s delivery loop is the **comms** seam: Slack, Matrix, Sendblue, Telnyx, or our own
  server sits behind `transports[m].egress` and `t.ingress`.
- `spawn`'s `harness[role.harness].start` is the **harness** seam: pi, omp, Claude Code, Codex,
  Antigravity, a phone pipeline. Home turf by default; swapped when the scorecard says.
- `spawn`'s `seats.proxy` and `cast`'s `ledger` are the **seats** seam.
- `tiers.write` / `retrieve` are the **store** seam.

Nothing in the five needs any of those to exist to be *specified*. That was the point.
