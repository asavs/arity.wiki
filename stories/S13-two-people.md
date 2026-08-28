---
story: S13
title: "Two people"
written_by: antigravity (default model, default effort)
date: 2026-08-27
status: draft
---

## Scene

Asa was on a walk when the message buzzed on his phone (Axiom 6). It wasn't the voice itself, but a leaf-level notification routed up: `Builder-Asa` was stuck on a merge conflict in the `mog` multiplayer lobby codebase. 

At the same time, in Berlin, G was logging off. G's staff had spent the afternoon refactoring the packet serialization for the Unity transport layer. G’s builder, running on a local Gemini seat (Axiom 3), had optimized the buffer size based on G’s private home network benchmarks—metrics G had offhandedly complained about to their own voice bot that morning (Axiom 1). 

`Builder-Asa` needed to verify why G's branch had suddenly restricted the buffer. To write the reconciliation patch, `Builder-Asa` required the local jitter logs that justified G's changes. It couldn't just read G’s local files; those lay beyond the shared Git repo.

So, `Builder-Asa` routed a request to G’s public endpoint, `redphone.com/g` (Axiom 10).

`Builder-Asa` wrote:
`REQ: mog/network-layer. Need raw latency profiles for commit 8af92c.`

The request hit G’s incoming red phone queue. Under the hood, G’s staff mobilized. A triage bot analyzed the query (Axiom 2). To answer it, the bot needed to fetch the benchmark data G had described to their voice. But that data was stored in G’s private biograph memory tier (Axiom 8), which included G’s local IP address, the physical location of G's apartment, and a voice transcript of G swearing about their ISP.

G's archivist flagged the request (Axiom 9). *Refused: direct biograph access requested by external entity.*

G’s staff didn't alert G. Instead, G’s voice bot acted as a broker. It spun up an ephemeral kernel (Axiom 7) to parse the private log, strip the IP addresses and location metadata, and format the bare network packet timings into a structured JSON schema. 

On Asa’s end, the terminal output blinked:
`RES: redphone.com/g -> data: [jitter_avg: 42ms, loss_rate: 0.02]. Reference token: g-mem-4091.`

`Builder-Asa` ingested the clean parameters, adjusted the rollback threshold, and pushed the resolution commit. When Asa checked his phone ten minutes later, his voice bot summarized: "G's staff updated the lobby packets to fit their home latency. Your builder reconciled the buffers. The build is green." 

Asa didn't know G was testing from an Airbnb in Berlin; G didn't know Asa’s builder was running on a cheap API quota remainder (Axiom 3). The boundary held.

## The Machinery

The collaboration between Asa and G is not managed by a central platform, but by two distinct, self-hosted droplets in a shared shape (Axiom 4). 

What is shared is minimal and strictly externalized: the `mog` Git repository, a shared task record stored as an encrypted `.jsonl` ledger inside the repo itself, and the public-facing API endpoints of their respective red phones (Axiom 10). What is private remains entirely within each person's self-hosted boundaries: their private memory tiers (Axiom 8), their local API keys, and their model routing policies (Axiom 3).

When `Builder-Asa` needs information from G's workspace, it never interacts with G’s private voice or main archivist. To do so would violate the integrity of G's biograph (Axiom 8). Instead, the communication relies on a shared "red phone" protocol (Axiom 4, Axiom 10). The incoming request is sent as a structured schema to `redphone.com/g`. G's staff receives it on their own self-hosted server, running their own copy of the software (Axiom 5). G's staff treats the request as a low-level task, casting an ephemeral kernel on a low-cost model (Axiom 3, Axiom 7) to evaluate the query.

This ephemeral kernel is granted read access *only* to the task-specific memory tier of G's project. If it must access higher-tier data (like G’s personal testing history), it must negotiate internally with G’s voice bot. The voice bot, holding the biograph, acts as the gatekeeper. It performs selective disclosure: extracting the needed information, stripping personal identifiers, and returning only the scrubbed payload to the ephemeral kernel, which then transmits it back across the red phone wire.

Casting and quota are decoupled. Asa’s staff runs entirely on Asa's seats (Axiom 3), and G’s runs on G's. When `Builder-Asa` queries G's red phone, G's staff pays the API tokens to process and reply to the query. To prevent resource abuse, their shared protocol enforces a token-quota handshake: G's staff reserves the right to reject queries that exceed a rate limit, or can request that Asa’s staff pre-compile parts of the context to minimize G's processing cost. 

Each staff maintains its own independent archivist (Axiom 9). When a transaction occurs, the archivist on Asa’s side records: *Sent request for latency data; received scrubbed payload g-mem-4091; builder resolved conflict.* G's archivist records: *Received query from Builder-Asa; voice brokered latency data; sent payload g-mem-4091.* The records reference each other only via the cryptographic hash of the shared Git commit and the red phone transaction ID. The internal reasoning—how G's voice decided to redact the Berlin location data—remains invisible in Asa's archive, and Asa's quota-saving model routing remains invisible to G.

This is the concrete meaning of "mine over rented" in a multi-user context (Axiom 5). There is no "mog-cloud.com" hosting their shared state. "Mine" means Asa owns his infrastructure, and G owns theirs. They do not rent a shared coordinator; they use the shared Git repository as the single source of truth for the codebase, and their self-hosted red phone servers as the peer-to-peer broker for their memories.

## What this story demands that doesn't exist yet

* **Selective Disclosure Context Gateway:** A software layer for the memory tiers (Axiom 8) that can dynamically redact private information (location, personal names, local paths, emotional sentiment) from raw LLM logs before sharing them with external agents.
* **The Red Phone Protocol (RPP):** An open, standardized schema and API specification for peer-to-peer agent communication, allowing different agentic staffs to authenticate, send structured requests, and receive brokered files or variables.
* **Cross-Agent Resource Handshaking:** A protocol for negotiating API token costs between independent staffs, ensuring that one developer's bots cannot run up another developer's API bills through excessive red phone queries.
* **Distributed Task Locking Ledger:** A system to track which staff's builder bot is currently editing or testing a specific sub-module of a repository, preventing merge conflicts before they happen without relying on a centralized server.

## Open Questions

1. **How do we prevent malicious context poisoning?** If G's staff is compromised or running an untrusted model, what prevents it from sending poisoned memory data to `Builder-Asa` that exploits the model parsing it?
2. **What is the protocol for manual escalation?** If G's staff refuses to share a piece of information that `Builder-Asa` absolutely requires to finish a task, how does the system escalate this to G and Asa without triggering spam or breaking their focus?
3. **How do we handle version mismatches in the shared protocol?** If G's system updates to a new droplet version (Axiom 4) while Asa is running an older local setup, how do their staffs negotiate the API schema differences without human intervention?
