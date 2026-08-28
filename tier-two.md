# Tier two — six methods the spine calls, at rungs 0, 1, 2

The spine (`spine.md`) calls these. Same three rungs, same casual register: a picture of who
calls it and what it touches, a paragraph you could act on, and pseudocode that's really just
the paragraph with the nouns made explicit. No apps.

---

## 1. `cache.cold_cost(kernel) → dollars`

**Rung 0**

```mermaid
flowchart LR
    CA[cast] --> CC[cache.cold_cost]
    PU[pulse.keepalive] --> CC
    LD[lifecycle.predict_death] --> CC
    CC --> T[(axiom 7 table: window, read ×, write ×, storage)]
    CC --> K[kernel: prefix size, seat, cache_expires_at]
    CC --> OUT[cost to go cold vs cost to stay warm, right now]
```

**Rung 1 — English.** This is the question "what does it cost if this kernel dies right now
and the next one has to re-read everything?" The answer depends on three things: how big the
prefix is (everything in the kernel's context so far), which provider it's on (each one has
its own window and its own prices for a cache read versus a full read — Anthropic charges a
tenth for a warm read, xAI a quarter), and whether the cache is even still warm (past the
window, it's already cold and the question is moot). It returns two numbers: what a cold turn
would cost, and what a warm turn costs, so that `cast` can decide whether to keep a kernel and
the pulse can decide whether a keepalive ping is cheaper than letting it die. It's a lookup
and a multiply. The reason it's its own method is that the table changes — providers move
prices and windows — and nothing else should have to know that.

**Rung 2 — pseudocode**

```
Table = { provider → { window_s, read_x, write_x, storage_per_hr?, price_in_per_M } }

cold_cost(k):
    t = Table[k.seat.provider]
    prefix_M = k.prefix_tokens / 1e6
    cold  = prefix_M * t.price_in_per_M                       # full re-read
    warm  = prefix_M * t.price_in_per_M * t.read_x            # cache hit
    if now() > k.cache_expires_at: warm = cold                # already dead; no discount
    if t.storage_per_hr: warm += prefix_M * t.storage_per_hr * hours_until_next_turn(k)   # Gemini explicit
    return { cold, warm, penalty: cold - warm, expires_in: k.cache_expires_at - now() }
```

---

## 2. `cadence.predict(convo) → p(gap)`

**Rung 0**

```mermaid
flowchart LR
    CA[cast] --> CP[cadence.predict]
    PU[pulse] --> CP
    CP --> H[(convo: recent gaps, time of day, channel)]
    CP --> S[signals: is a call live, is asa typing, is it 3am]
    CP --> OUT[p50 gap; p(return before t)]
```

**Rung 1 — English.** How long until the next message, probably. It looks at the last several
gaps in this conversation (tonight: 24 minutes, then 46), the time of day, which channel this
is (a live call has gaps of seconds; a DM at 1am has gaps of hours), and any live signal — is
Asa typing, is a call open. From that it gives two things: a typical gap (so `cast` can refuse
a seat whose window is shorter than that), and, for any given deadline, the odds Asa's back
before it (so the pulse can decide whether a keepalive is worth its price). It doesn't need
to be smart. A running median with a time-of-day discount beats any provider's default of
"assume they reply in five minutes." It gets better the longer it watches you.

**Rung 2 — pseudocode**

```
predict(convo, horizon=None):
    gaps = convo.recent_gaps[-8:] or PRIOR[convo.channel.kind]      # seconds; PRIOR: call≈5, dm≈1500, project≈7200
    med  = median(gaps)
    if convo.channel.kind == call and call_open(convo): med = 5
    if asa.typing(convo): med = min(med, 60)
    med *= hour_factor(now().hour)                                   # late night → longer
    p_return_before = lambda t: fraction(g <= (t - now()) for g in gaps)  # empirical, not fancy
    return { p50: med, p_return_before }
```

---

## 3. `ledger.probe(seat) → observation`

**Rung 0**

```mermaid
flowchart LR
    PU[pulse.tick] --> PR[ledger.probe]
    CA[cast] -.on demand.-> PR
    PR --> A[provider usage API, if any]
    PR --> B[response headers: remaining, reset]
    PR --> C[throttle shape: 429s, retry-after]
    PR --> D[account page, scraped]
    PR --> E[own session files: presence]
    PR --> OUT[(seat row: remaining, reset_at, expires_at, presence, confidence, source)]
```

**Rung 1 — English.** Providers don't tell you cleanly how much of a seat is left or when it
resets, so the ledger has to *learn* it from whatever leaks. In order of trust: a real usage
API if the provider has one; the rate-limit headers that come back on every response; the
shape of a 429 and its retry-after; the account page, scraped; and — for presence — whether one
of Asa's own session files is being written right now on that seat. Each observation is
stamped with where it came from and how much to trust it, and a reset is *verified* by seeing
the number go up, not assumed from the clock. The pulse runs this on every tick; `cast` can
ask for a fresh one when it's about to spend big. The point is that the seat row is always a
best guess with a confidence, never a fact, and casting knows that.

**Rung 2 — pseudocode**

```
Observation = { seat, remaining, reset_at, expires_at, presence, source, confidence, at }

probe(seat):
    obs = []
    if seat.provider.has_usage_api:  obs.append(usage_api(seat), conf=0.9)
    if seat.last_headers:            obs.append(parse_ratelimit(seat.last_headers), conf=0.7)
    if seat.recent_429s:             obs.append(infer_from_throttle(seat.recent_429s), conf=0.5)
    if seat.account_page_url:        obs.append(scrape(seat.account_page_url), conf=0.4)
    presence = any(f.mtime > now()-60 for f in session_files(seat))          # S36
    best = max(obs, key=conf) if obs else seat.last_observation.decayed()
    if best.remaining > seat.last_observation.remaining: best.reset_verified = True
    seat.update(best, presence=presence)
    return best
```

---

## 4. `archivist.write_entry(dead_kernel)`

**Rung 0**

```mermaid
flowchart LR
    D[kernel.die → enqueue] --> AE[archivist.write_entry]
    AE --> ENV[(evidence envelope: transcript, tool log, diffs, timings)]
    AE --> RP[(kernel's own report, or ABSENT)]
    AE --> CMP{compare claims to artifacts}
    CMP --> E[entry: third person, source-linked]
    E --> TW[tiers.write into the kernel's tier]
    AE -.never.-> WORK[continue the work]
    AE --> PUB{public part?} --> RPH[redphone public history]
```

**Rung 1 — English.** When a kernel dies, the archivist — Opus, because this is the job it
would do anyway — gets the evidence envelope and the kernel's own report, if there is one. It
reads the transcript and the tool log, compares what the kernel *said* it did to what the
artifacts *show* it did (the diff exists or it doesn't; the tests ran or they didn't), and
writes a short third-person entry with links back to the evidence: what happened, what
changed, what's still open, and — if the kernel claimed something the artifacts don't support —
that, plainly. If the report is absent, the entry says so in its first line, because a
successor needs to know it's reading one account, not two. The entry goes into the tier the
kernel belonged to, next to the kernel's own report, each labeled. The archivist never picks
up the work; it only records. If the kernel was public-facing, a scrubbed version of the
entry goes to the public history.

**Rung 2 — pseudocode**

```
Entry = { kernel, at, summary, changes: [{claim, evidence_link, verified}], open, flags, sources }

write_entry(env, report, reason):
    claims = report.believed_changes if report else infer_claims(env.transcript)
    checked = [ {claim=c, link=find_artifact(env, c), verified=bool(link)} for c in claims ]
    e = Entry(kernel=env.kernel, at=now(),
              summary=third_person(env, checked),
              changes=checked, open=report.open if report else infer_open(env),
              flags=[ "REPORT_ABSENT: " + reason ] if not report else [],
              sources=[env.transcript_ref, env.tool_log_ref] + [c.link for c in checked if c.link])
    if env.ended_with_open_promise: e.flags.append("orphaned")          # S30
    tiers.write(env.kernel.role.tier, kind=entry, body=e, by=archivist)
    if env.kernel.role.public: redphone.publish(tiers.redact(e, boundary=public))
```

---

## 5. `kernel.write_report() → report`

**Rung 0**

```mermaid
flowchart LR
    D[kernel.die] --> WR[kernel.write_report]
    WR --> RES[ledger.reserve: one report turn]
    WR --> K[the kernel, one last turn, no tools]
    K --> R[report: intent, believed changes, open, advice]
    R --> TW[tiers.write — own account]
    R --> AE[archivist reads it next]
```

**Rung 1 — English.** The kernel's own account, in its own words, before it goes. `die`
reserves one turn's worth of quota first so a quota wall can't take the kernel and the report
in the same breath. Then the kernel gets a single prompt with no tools: what were you trying
to do, what do you believe you changed and why, what's still open, what's the last thing you
know is safe, and what would you tell whoever's next. It's first person and it's short — the
archivist will do the verifying, so the report doesn't have to prove anything, it has to say
what it *meant*. It's stamped with the identity tuple so the archivist can match it to the
envelope. If the turn fails — eviction mid-sentence — whatever came back is kept as a partial
and marked so.

**Rung 2 — pseudocode**

```
write_report(k, reason):
    if not ledger.reserve(k.seat, REPORT_TURN_TOKENS): return ABSENT("no quota for report")
    try:
        text = k.turn(REPORT_PROMPT(reason), tools=[], max_tokens=REPORT_TURN_TOKENS)
    except Death as d:
        return PARTIAL(d.partial_text, reason=str(d))
    return Report(kernel=k.id, identity=k.identity, at=now(), body=parse(text), trigger=reason)

REPORT_PROMPT = "You're being visited one last time. No tools. In a few lines: what you were
doing, what you believe you changed and why, what's open, the last thing you know is safe,
and one piece of advice for whoever picks this up."
```

---

## 6. `scorecard.rank(role, task_class) → [models]`

**Rung 0**

```mermaid
flowchart LR
    CA[cast] --> SR[scorecard.rank]
    SR --> EV[(evidence store: trials, judge scores, deterministic cols)]
    SR --> ST[(standing: per role × model × task shape)]
    SR --> AP[role.aptitude_wanted]
    SR --> OUT[ordered models, with a confidence and a reason]
```

**Rung 1 — English.** Given a role and the kind of task, which models should hold it, in what
order. It reads the evidence store — the blind-judged scores and the deterministic columns from
past runs of this role — and the standing table, which is the part that remembers being wrong:
a model caught inventing a P1 on this task shape is pushed down until it earns its way back. It
weighs those against what the role says it wants (citation discipline, speed, cheapness) and
returns an ordered list, each with a confidence and a one-line reason so the Voice can answer
"why did the builder change?" with evidence instead of vibes. If there's no evidence for a
role yet, it says so and falls back to the role's declared wants — and that first run becomes
the evidence. Tonight this method ran by hand: Codex 21.6, Antigravity 15.8, Codex holds the
role.

**Rung 2 — pseudocode**

```
rank(role, task_class):
    rows = evidence.for(role, task_class)                     # [{model, judge_mean, first_attempt_rate, stale_names, ...}]
    if not rows: return fallback(role.aptitude_wanted, reason="no evidence yet")
    scored = []
    for m in models_seen(rows):
        s = weighted(rows[m], weights=role.aptitude_wanted)   # quality, reliability, speed, cost
        s *= standing.factor(role, m, task_class)             # <1 if caught wrong recently; recovers with clean runs
        scored.append((m, s, reason=top_two_factors(rows[m])))
    scored.sort(desc)
    return [ {model, confidence=s/scored[0].s, reason} for (model, s, reason) in scored ]
```

---

## What these six add to the picture

- Two of them (`cold_cost`, `predict`) are just arithmetic over a table and a list of gaps.
  They're their own methods because the table and the list change, not because they're hard.
- `probe` is the one that's genuinely messy: it's five unreliable sources and a confidence.
  Everything about quota rests on a guess, and the system should always know it's guessing.
- `write_report` and `write_entry` are the two halves of axiom 9, and the order matters:
  reserve quota, then the kernel speaks, then the archivist checks it against the artifacts.
- `rank` is where "getting worse on record" lives. Standing is a multiplier under 1, and it
  recovers. That one line is the whole difference between a router and a staff.
