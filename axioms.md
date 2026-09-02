# Axioms

The high-level statements, in Asa's words where possible. Everything else in this wiki is
downstream of these. Add one only when it's been said out loud and confirmed.

## 1. One voice, a staff, and a door to each

> I can talk to the bot who talks to me, and it manages all the other bots who are working on
> stuff they're good at + getting better. But if I want, I can directly talk to the other bots too.

That's the whole thing. The talking is the center, not a feature added later.

## 2. The staff is organized by aptitude, not by project

Bots are defined by what they're good at. Not one-bot-per-repo. What they're good at is not
fixed — they get better.

## 3. Getting better means the casting gets better

A bot is a **role** with a stable name and memory. The **model behind it is chosen per prompt**,
on evidence. The evidence comes from constantly reading model makers' release papers, the
sentiment on Reddit and Twitter, the evals, and then A/B/C-testing candidate models on the same
real tasks as they come up.

Three axes, weighed together every prompt:

- **Provider** — quota remainders; use the seats about to reset first, to maximize tokens over time.
- **Model** — known strengths (e.g. Claude excels at architecture and design).
- **Effort** — the balance of cost and speed.

This is what megaminds.com is.

What's actually rare here, checked 2026-08-27 (see [[research/2026-08-27-per-prompt-routers-codex]]):
per-prompt quality/cost routing itself is a partially-built commodity — RouteLLM and vLLM
Semantic Router are self-hostable, OpenRouter Auto / Not Diamond / Microsoft / AWS are managed.
Nobody verified does **quota-reset-aware seat selection** (the closest thing is an open feature
request on CLIProxyAPI asking for exactly it), and nobody does the **closed loop**: discover new
models from papers and sentiment, A/B them on the user's own recurring tasks, and retrain the
per-prompt policy without an operator. Those two are the part that's mine.

**Corollary — many kernels per task.** Almost always run a task on multiple kernels, unless
it's the live conversation with Asa. Every task is a sample; running candidates side by side
is how the scorecard gets its evidence. Even the live conversation can be A/B'd when Asa is
willing to answer the same question twice.

**Corollary — the three legs.** Deciding who answers composes three things that are each
useful to everyone: brokie (the deals library, inference included), API cocktail (quotas and
running cost), and megaminds evals + archetypes (a global, contributed database of model
performance by task). See [[core]].

## 4. The meeting place forms; it isn't built

This isn't original and doesn't need to be. Anyone using an LLM right now is pursuing the same
shape — a convergence body, like GitHub for provenance. If it's what I want and it's what
everyone needs, then the meeting place is everybody building it independently and also
forming together, like water droplets toward a swirling gravity well.

So: build mine. Keep the shape visible. Shared shape is how the droplets find each other —
which makes these axioms, not the code, the thing worth publishing.

## Definitions

**Kernel** — a single model runtime. One live model instance with one continuous context. It
might span one prompt or a few. It can run in any harness: Claude Code, omp, a voice mode, a
phone call. A kernel lives while its K/V cache is worth keeping and dies when it isn't.

**Bot** — the thing that persists across kernels: name, number, memory, role. A bot is held by
one kernel at a time.

**Harness** — where a kernel runs. Interchangeable; the bot doesn't care.

So the layers are: **bot** (persists) → **kernel** (one model, one period) → **harness** (one
surface). Axiom 7 is about how a bot moves between kernels.

## 7. The voice is a role, held by one model at a time, for a period

> Not one model always, but one model for a period while the K/V cache is efficient to
> maintain — and the object of a larger A/B/C testing experiment for the role of "talk to Asa."

What persists is the kernel: the name, the number, the memory. The model holding it is sticky
for as long as the cached context makes switching expensive, then eligible for recasting. The
"talk to Asa" role is not exempt from axiom 3 — it is tested like every other role, just on a
slower clock, because continuity is part of what's being measured.

**How long a kernel wants to live**, checked 2026-08-27
(see [[research/2026-08-27-prompt-cache-economics-codex]]). Caches never survive a model switch,
at any provider. Assured warm window and the cost of losing a warm 100k prefix:

| Provider | Warm window | Read price | Cold-vs-warm penalty (100k) |
|---|---|---|---|
| Anthropic | 5 min sliding, or 1 h sliding (2× write) | 0.10× | $0.90 on Fable 5 |
| OpenAI GPT-5.6 | ≥30 min guaranteed; refresh unverified | 0.10× | $0.36 on Sol |
| Gemini 3.1 Pro | implicit: opportunistic; explicit: you pay storage ($0.45/h per 100k) | 0.10× | $0.18 |
| xAI Grok 4.6 | none guaranteed; evictable any time | 0.25× | $0.15 |

Collision with axiom 3's quota axis: rotating seats mid-kernel keeps the cache only inside a
shared boundary — Anthropic **workspace**, Gemini **project**; OpenAI / xAI / OpenRouter unverified.
So a kernel's identity is `provider + endpoint + model + workspace + session key + exact prefix`,
and the quota router may only swap seats inside that.

Two refinements from Asa:

- Most seats are **subscription quota, not API dollars**. The API price is a fair *reference* for
  quota cost — the shape of the decision holds, the unit differs — but the router has to know
  which kind of seat it's spending.
- The cache rules must be explicit and must drive casting. Example: a conversation that's going
  to be **sporadic should not be cast on Anthropic**, whose warm window demands a reply within
  five minutes. Knowing this by heart is exactly the tiredness axiom 0 is about. The router
  carries it so Asa doesn't.

## 8. Memory is tiered by distance from Asa — deferred to 1.0.1

Every fresh kernel wakes **cold** and is told a few universal basic facts, and has read access
to a variety of files. How much of Asa it's told depends on how close it sits to him:

> A super deep nested engineering bot doesn't need to know Asa. Somewhere in between might. The
> one I'm directly talking to should.

So there is no single "the memory." There's a gradient: the voice/reception knows the biograph; a middle
bot knows the project; a leaf bot knows the task. Giving a leaf the whole picture isn't
generosity — it's the same mistake as giving it every tool (axiom 2's corollary).

1.0.0 doesn't build this yet (deferred 2026-09-02) — it needs the kernel and its levers assembled more cleanly first. For now every kernel wakes with one wake line, its role prompt, its skills, and its recent ledger entries.
## 9. Two accounts of every kernel

Each kernel writes **its own report** before it dies — first person, what it did and what it
thinks it meant. Separately, an **archivist** (Opus 5 — the `lineage.md` appetite, given a job)
reads the kernel's contents and writes an **impartial** entry. And the archivist is the
**fallback**: if a kernel goes cache-cold without ever writing its report, the archivist's
account is the only one, and the record says so.

The two aren't redundant. The kernel's own report is the best evidence for what it *meant*; the
archivist's is the best evidence for what it *did*. Same distinction the biograph already
draws between interview and transcript. Both land in the tier from axiom 8 that the kernel
belonged to.

**Corollary — the staff, too.** Found 2026-08-28: five houses ran the same brief and none was
asked how it went. The judge scored artifacts, the senior scored conditions, and the one
account that could have explained *why* a house cut the module map or faked a call was never
collected. Every staff run ends by resuming the house's own session and asking it, with no
tools, for its report — before the archivist writes, and before the senior forms a view.
A fresh model asked afterward is not the subject; that would be fiction.

**Corollary — evidence outlives the house.** A house's demo overwrote the CLI's own JSON
result; another's session log was never exported. The relay copies transcripts *before* the
house runs anything, and the record is never stored where the house can write.

## 11. Keep the cache warm (formerly "the pulse", replaced 2026-09-02)

The pulse (`Tick`) is gone. A keepalive timer replaces it: since a return is likelier than not, and a ping costs less than losing a subscription seat's warm cache, ping the warm kernel with a single token before its warm window closes. That keeps the K/V prefix alive without cluttering the conversation or the ledger.

In the REPL, a background thread sends one throwaway one-token call on the same prefix once the window has thirty seconds left, at most three times per silence, and only on subscription seats where the ping is free. It never touches the journal or the conversation.
## 12. An elegant core, and everything else plugs in

> Have an elegant kernel and be able to plug in anything we need — Sendblue or Slack or pi or
> omp or Hermes. Then, instead of plugging, build our own for each purpose. Either way it
> doesn't matter, because we've practiced DRY and SOLID really well and everything can be
> plugged in and out as the community approaches the singularity.

So the thing that's *mine* (axiom 5) is the core and the seams. The edges — how messages
arrive, which harness runs a model, which provider sells the seat — are rented today and
replaced one at a time, and the system shouldn't notice. The interfaces are the product. This
is also how axiom 4's droplets merge: shared seams, not shared code.

Name clash to resolve: "kernel" already means *one model runtime* (definitions). The elegant
core needs its own word.

Two corollaries:

- **The template.** Break down every app we'd use — its plugins, MCPs, CLIs, skills — into a
  theoretical template of seams. Then reverse-engineer each seam from open-source versions (or
  by reading, or with a crawler) so the proprietary thing and our own thing are
  interchangeable behind it, back and forth, seamlessly.
- **Home turf.** Each model runs in its maker's harness by default — Claude Code for Claude,
  Codex for GPT, Antigravity for Gemini — so every model is happy at home. The second omp
  beats Antigravity on the scorecard for a role, the harness plug swaps and nothing else
  notices. Harness is a casting axis, evidenced like the others (axiom 3).
- **The harness seam is a protocol.** Found 2026-08-28 (`impl/SCORECARD.md`): five houses,
  one brief, four permission systems — three houses couldn't run their own code, and the same
  Gemini model went from "doesn't import" to "runs" purely by changing harness. Home turf only
  works behind one agent client protocol that hands every house the same read/write/run in its
  box, the same brief delivery, the same clock, and the same log. Until then a cross-house
  comparison is a harness comparison.

## 10. The red phone is a public address, not an alarm

> A public inbox/outbox where people can post problems to. `redphone.com/asas` — I'd be able
> to see my inbox. Or we can just have models try and fix the problems themselves, or escalate
> to me over email.

So the red phone is where problems *arrive*, from anyone — a person, one of my bots, someone
else's bot. Triage is: bots try to fix it; what they can't, they escalate to me by email. The
front voice (axiom 1) is the inside door; the red phone is the outside one.

And it's public by design. `redphone.com` is the shared shape; `/asas` is my droplet. This is
where axiom 4's gravity well would actually live if it lived anywhere.

## 6. The front door is a phone

> I should be able to call and text. I should also be able to send photos and links and stuff.

The one voice has a phone number. Voice calls, SMS/MMS, images, URLs. Not a chat app, not a
terminal — those can exist too, but the phone is the door that's always in the pocket.

Corollary to axiom 5: a phone number is always rented from a carrier; nobody owns one. The rule
applies to everything *behind* the number — the brain, the memory, the routing, the logs — not
to the wire itself.

## 5. Mine over rented

A rule, not a mood. When a vendor's thing and my own machine both work, mine wins, even when it
costs setup time. Write it down so it stops being re-argued.

## 13. The seam test: the droplet and the collective

> Truly, this app is a member of a collective humanity trying to build software around their LLMs.
> The meeting place isn't built by one person; it forms as everyone builds their own droplets toward
> the same swirling gravity well.

Every chunk we design or build must answer three questions before it is considered done:

1. **The Male Join (Replaceability):** Can this entire chunk be ripped out tomorrow and replaced
   by an external tool (Pi, Hermes, LiteLLM, a Rust daemon) without any other part of the system noticing?
2. **The Female Joins (Pluggability):** What explicit sockets does this chunk expose? Can an alien
   binary (a Rust computer-use hook, an MCP server, an external vector DB) plug in cleanly with zero
   glue in the core?
3. **The Boundary of Intent (Why Ours vs. Rented?):** What is the specific, unbuilt opinion we own
   (quota-reset-aware casting, the "hi luv u" pulse, the impartial archivist), versus commodity
   execution that collective humanity will build better than us?

The stack audit across the five seams (see [[research/2026-08-28-the-humanity-stack-survey]]):

- **Ingress & Senses (Transports):**
  - *What humanity built:* LiveKit Agents (WebRTC VAD/barge-in), Pipecat, Cartesia streaming WebSockets, Asterisk AudioSocket (PCM16 TCP), Sendblue iMessage, Matrix SDK, Serenity/Hikari (Discord Gateway/REST buckets), Tauri v2 desktop daemons.
  - *The Join:* Transports ingest raw wire protocols and emit `Event::UserMessage` / `Event::Interrupt`; receive `Effect::EmitMessage`. Core logic never touches telephony or WebSockets.
  - *Language:* Rust for audio packet framing & OS hooks; Python/Node for messaging bots.
- **Market & Routing (ModelProvider):**
  - *What humanity built:* RouteLLM (Matrix Factorization win-rate classifier), Not Diamond (Pareto cost/quality optimizer), vLLM Semantic Router, OpenRouter Auto, LiteLLM (latency/usage load balancer + circuit breakers), CLIProxyAPI (seat pooling).
  - *The Join:* Accepts `CallModel`, returns `ModelCompleted` / `ModelFailed`. Quota-reset dynamic weighting ($C_{\text{eff}} \to 0$ before expiration deadline) and prefix cache layer preservation (System $\to$ Tools $\to$ Repo Map $\to$ History $\to$ Tail) plug in here.
- **The Spine & Mind (Pure Statechart):**
  - *What humanity built:* XState v5 (`getNextSnapshot` pure reducer), LangGraph (Pregel supersteps, checkpointer snapshots for deterministic replay), Erlang/OTP / Rust Ractor supervision trees.
  - *The Join:* `transition(state, event) -> (new_state, list[effects])`. Pure reducer with zero I/O. Runs in Python, WASM, or an actor node.
- **The Hands & Body (ToolRunner):**
  - *What humanity built:* Anthropic Computer Use API (XGA coordinate scaling), UI-TARS (VLM coordinate prediction), native Rust `windows-rs` Direct3D DXGI GPU desktop capture + `uiautomation-rs` COM accessibility trees, MCP (JSON-RPC over stdio/Streamable HTTP), Pi/omp (`hashline` CRC32 line anchors, Tree-sitter AST mutations, ConPTY supervision), Firecracker microVMs ($<125\text{ms}$ boot over `vsock`).
  - *The Join:* Accepts `ExecuteTool`, returns `ToolCompleted`. Supports unary, streaming, and interactive PTY sessions.
- **Memory & Provenance (RecordStore & Observer):**
  - *What humanity built:* Letta/MemGPT (3-tier: Core working memory $\to$ Recall history $\to$ Archival vector store), Zep/Graphiti (temporal knowledge graph with `valid_from` / `valid_to` edge lifetimes), GraphRAG (Leiden community summaries), LanceDB, OpenTelemetry GenAI Semantic Conventions, Langfuse/Phoenix (Bradley-Terry eval judges).
  - *The Join:* `RecordStore` accepts structured records. `Observer` passively sniffs events and effects on the wire, letting the impartial archivist audit claimed model changes against real tool logs without invading the agent loop.
---

## 0. The why

> I'm having such a hard time keeping all these things and separate worlds together in my head.
> I just need a central single point of contact that's deeper inside than just the computer
> screen and keyboard. There are so many models. So many.

This is what the whole thing is for. Not throughput. Relief. One place to stand.

Axiom 1 follows from this — the one voice isn't a feature, it's the point. The staff, the
casting, the evidence engine all exist so that the one voice can be trusted to hold the worlds
so Asa doesn't have to.
