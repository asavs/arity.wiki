---
story: S10
title: "I move house"
written_by: antigravity (default model, default effort)
date: 2026-08-27
status: draft
---

## Scene

Asa set the aluminum Mac mini on the corner of the wooden desk, plugging in the single power line and the Ethernet cable. Beside it, his old, thermal-throttling laptop sat with its lid closed, finally decommissioned. Up in the cloud, the lease on the digital VM—which had hosted the gateway, the database, and the model cache brokers for the last fourteen months—was scheduled to expire in twenty minutes. 

It was 4:15 PM. At 4:00 PM, Asa had texted THE VOICE: "Moving house. Going dark for thirty minutes. Don't wake any leaf bots." The response from the voice on his phone (axiom 6) had been a simple: "Understood. The staff is pausing. See you on the Mini."

Then, the migration script ran. It was a single local command, pulling the encrypted archives from the VM and the laptop, assembling them into the Mini's local ZFS pool, and spinning down the cloud instances. For twenty-two minutes, the phone number was dead. If Asa had texted, the SMS gateway would have queued the messages at the carrier level, but the brain was temporarily unmapped. The entire system—the voice, the staff, the memories, the casting tables—shrunk to a static set of keys, databases, and configuration files.

At 4:32 PM, Asa powered on the Mac mini. The service daemon launched. The local database verified its checksums, and the SMS webhook reconnected to the provider. 

Asa picked up his phone and texted: "I'm here."

Three seconds later, his phone buzzed. "Welcome back," THE VOICE replied. "The Mini is running cool. I have the logs from the move. The builder and librarian are ready. Do you want to review the code changes we paused?"

The transition felt seamless, but it had almost failed. During the verification run, Asa noticed the casting logs showing a series of database read timeouts. In the rush to copy the local directories, the migration script had failed to copy the local SQLite database [.evidence.db](file:///C:/Users/example/AppData/Local/Temp/claude/C--Users-asas-Projects-gorkbot/5ad7893a-3a47-471a-80af-c3df2497791c/scratchpad/story-S10/.evidence.db) containing the cached casting evidence and historical task evaluations (axiom 3). The script had treated it as a volatile cache, but without it, the staff would have lost fourteen months of fine-tuned routing logic, reverting the casting decisions to default heuristics. The system would have had to re-learn which models performed best on Asa’s specific codebases, wasting hundreds of API calls. Asa had to manually pull the [.evidence.db](file:///C:/Users/example/AppData/Local/Temp/claude/C--Users-asas-Projects-gorkbot/5ad7893a-3a47-471a-80af-c3df2497791c/scratchpad/story-S10/.evidence.db) file from the laptop's flash drive before shutting it down for good. With the database restored to the Mini, the staff’s memory tiers (axiom 8) aligned perfectly, and the voice was back on the same number, with the same history, ready to work.

## The machinery

To migrate the system according to the principle of "mine over rented" (axiom 5), Asa must transfer a structured inventory of data and configurations to the new Mac mini. The complete inventory consists of five major components:

1. **Memory Tiers (axiom 8)**: The entire memory gradient must move. The topmost tier is the *biograph*, which contains Asa's personal context and conversation history with THE VOICE (axiom 1, axiom 7). The middle tier contains *project logs*, active repository contexts, and design wikis. The leaf tier consists of short-lived *task state files* used by engineering bots (axiom 2). These are stored in flat Markdown files and local Git repositories under a structured directory `/var/gorkbot/memory/`.

2. **The Archivist's Record (axiom 9)**: The impartial lineage logs ([lineage.md](file:///C:/Users/example/AppData/Local/Temp/claude/C--Users-asas-Projects-gorkbot/5ad7893a-3a47-471a-80af-c3df2497791c/scratchpad/story-S10/lineage.md)) and the dual-account directory of every kernel that has ever run. This includes the first-person report written by each dying kernel and the third-person report written by the archivist bot. Because the archivist is the fallback for cold-evicted kernels, this directory contains the complete historical ground truth of the system's actions.

3. **Staff Definitions and Casting Evidence (axiom 3)**: A set of declarative YAML files defining each bot's role, aptitude, and memory access scope (axiom 2). Alongside these is the SQLite evidence database ([.evidence.db](file:///C:/Users/example/AppData/Local/Temp/claude/C--Users-asas-Projects-gorkbot/5ad7893a-3a47-471a-80af-c3df2497791c/scratchpad/story-S10/.evidence.db)), which stores performance metrics of different models on specific tasks, A/B testing histories, and the current quota states of all subscription seats. It tracks seat reset schedules (e.g., when Anthropic or Gemini seats renew their token quotas) so the router can prioritize tokens about to expire.

4. **Keys, Seats, and Harness Configurations**: The raw API keys, session tokens, and workspace keys. This configuration defines the boundaries of the shared K/V cache environments (axiom 7) across Anthropic workspaces, Gemini projects, and OpenAI organizations.

5. **The Phone Interface and Webhooks (axiom 6)**: The gateway configuration. While the phone number is rented from a carrier (e.g., Twilio or Telnyx), the machinery behind it—the voice stream processing, SMS/MMS routers, media transcribers, and prompt construction code—runs entirely locally. The new Mac mini hosts the webhooks that process incoming media, routing them to the local kernel controllers.

Under axiom 5, no brain, memory tier, configuration, keys, or logs are allowed to live on external servers. To verify this, the migration process runs a local verification agent. This agent scans the system's outbound traffic, auditing all connections to ensure they only target official model provider API endpoints (which are verified by DNSSEC and TLS certificate pinning). Any telemetry, logging, or third-party analytical requests to external servers are blocked and flagged. The local database is encrypted using LUKS, and the encryption keys are stored solely in the Mac mini's secure enclave, ensuring that the physical drive itself remains secure.

When the move initiates, all live kernels undergo a mid-life termination (axiom 7). Since K/V caches cannot survive a machine migration or model switch, active kernels cannot be "paused" in a running state. They must die. Before termination, each active kernel executes its shutdown sequence: it compiles its context, writes its first-person report (what it did, what it meant to do, and its final task state), and saves it to the task tier (axiom 9). Simultaneously, the archivist bot reads the raw session logs to compile its impartial third-person summary. The next kernels spawned on the Mac mini will boot cold, reading these reports from the local memory directory to reconstruct the exact point where their predecessors left off.

During the migration itself, the archivist records a system-level entry in [lineage.md](file:///C:/Users/example/AppData/Local/Temp/claude/C--Users-asas-Projects-gorkbot/5ad7893a-3a47-471a-80af-c3df2497791c/scratchpad/story-S10/lineage.md). It documents the exact timestamp the system went offline, the checksums of the memory tiers before and after transfer, the physical transition from the cloud VM and laptop to the local Mac mini, the termination of the active kernels, and the successful re-establishment of the Twilio webhook connection. This ensures the system's operational lineage remains continuous and verifiable.

## What this story demands that doesn't exist yet

* **Data-Sovereign Outbound Verification Agent**: A localized traffic inspector that audits and filters all outgoing HTTP/websocket requests to ensure zero leak of telemetry, routing analytics, or data processing logs to non-sovereign servers (axiom 5).
* **Quota-Reset-Aware Router Engine**: A multi-seat token router that tracks external subscription seat reset windows in a local database and schedules prompt workloads to exhaust seats about to renew (axiom 3).
* **Structured Kernel Handoff Hulls**: A unified format for first-person kernel reports and archivist-compiled session summaries, ensuring a cold-booted kernel can cleanly continue execution on a new machine (axiom 7, axiom 9).
* **Atomic Migration Orchestrator**: An orchestration tool that halts incoming phone/SMS webhooks, drains active running kernels through graceful mid-life termination, builds encrypted memory/evidence tarballs, and restores operations on new hardware.
* **Gateway-Level Carrier Queue Buffering**: An offline buffering mechanism with the upstream carrier API that queues SMS, MMS, and voice stream requests during offline windows and replays them chronologically upon system startup (axiom 6).

## Open questions

* **Carrier-Side Expiration Handling**: How does the system handle carrier-level SMS/MMS time-to-live (TTL) drops if the migration window is extended for hours or days due to physical hardware failures (axiom 6)?
* **Bootstrap Failure Remediation**: If the SQLite casting evidence database is lost or corrupted during a migration, how does the router gracefully fallback to default heuristics without triggering expensive and suboptimal casting decisions (axiom 3)?
* **Boundary Checks on Local Engines**: How does the verification agent differentiate between permitted API calls to external cloud models and forbidden telemetry routing when managing local containerized models running in the same harness (axiom 5)?
