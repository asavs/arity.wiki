# The Humanity Stack Survey: Architecture, Seams, Protocols, and Language Choices

*Dated: 2026-08-28*
*Evidence-first synthesis across the five seams of `gorkbot`.*

---

## Executive Architectural Summary

The software ecosystem surrounding LLMs is converging rapidly on a 5-layer stack. By separating pure statechart computation from asynchronous effect handlers (David Khourshid / Elm pattern), `gorkbot` achieves 100% pluggability across every layer:

$$\text{transition}(\text{state}, \text{event}) \longrightarrow (\text{new\_state}, \text{effects})$$

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ 1. INGRESS & SENSES (Transports, Speech, Ambient OS Front Doors)            │
│    • LiveKit Agents (WebRTC VAD/Barge-in), Pipecat, Cartesia WebSocket     │
│    • Asterisk AudioSocket (PCM16 TCP), Sendblue iMessage, Matrix SDK        │
│    • Tauri v2 Systray / Global Shortcut Daemons, Raycast Deeplinks          │
├─────────────────────────────────────────────────────────────────────────────┤
│ 2. MARKET & CASTING (Router, Quota Balancers, Cache Economics)             │
│    • RouteLLM (Matrix Factorization Win-Predictor), Not Diamond (Pareto)   │
│    • Quota-Reset Optimization: C_eff(t) decaying to 0 before deadline       │
│    • Prefix Preservation: Layer 1 (System) -> 2 (Tools) -> 3 (Map) -> 4/5  │
├─────────────────────────────────────────────────────────────────────────────┤
│ 3. THE SPINE & MIND (Pure Statecharts, Actor Supervision, Cadence)          │
│    • XState v5 getNextSnapshot, LangGraph Pregel Supersteps & Checkpoints   │
│    • Erlang/OTP / Rust Ractor Supervision Trees, Deterministic Replay       │
│    • Cadence & Pulse: Keepalive "hi luv u" evaluated against cold-cost math │
├─────────────────────────────────────────────────────────────────────────────┤
│ 4. THE HANDS & BODY (Tool Runners, Computer Use, Coding Sandboxes)          │
│    • Anthropic Computer Use API (XGA coordinate normalization)              │
│    • Native Rust windows-rs Direct3D DXGI Capture & UI Automation COM       │
│    • Model Context Protocol (MCP JSON-RPC 2.0 stdio/Streamable HTTP)        │
│    • Pi/omp Harness (Hashline CRC32 line anchors, Tree-sitter AST, ConPTY)  │
│    • Firecracker microVMs (<125ms boot over vsock), E2B sandboxes           │
├─────────────────────────────────────────────────────────────────────────────┤
│ 5. MEMORY & PROVENANCE (Tiered Stores, Temporal Graphs, Archivist)          │
│    • Letta / MemGPT 3-Tier Hierarchy (Core -> Recall -> Archival)           │
│    • Zep / Graphiti Temporal Knowledge Graph (valid_from / valid_to edges)  │
│    • OpenTelemetry GenAI Semantic Conventions, Langfuse / Phoenix Telemetry │
│    • Impartial Archivist: Passive observer auditing claims against tool log │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 1. Ingress & Senses (The Transport Seam)

### What Humanity Has Built
- **Voice & Real-Time Audio:** LiveKit Agents (`VoicePipelineAgent`), Pipecat (`FrameProcessor` pipeline), Cartesia (`wss://api.cartesia.ai/tts/websocket` with multiplexed `context_id`), ElevenLabs streaming, UsefulSensors Moonshine (RoPE variable-length streaming STT).
- **Telephony & Messaging:** Asterisk `AudioSocket` (3-byte TCP header + 16-byte UUID + 16-bit 8kHz PCM), Telnyx/Twilio SIP, Sendblue iMessage (with typing indicator webhooks), `matrix-rust-sdk` (Sliding Sync MSC3575/4186), Serenity/Hikari (Discord Gateway sharding + bucketed REST ratelimiting), Slack Bolt (Socket Mode with 3s `ack()` deadline).
- **Ambient Desktop:** Tauri v2 (`TrayIconBuilder` + `tauri-plugin-global-shortcut`), Raycast background extensions (`LaunchType.Background`).

### Key Finding: The Wire vs Statechart Boundary
Voice requires low-latency, full-duplex, cancellable chunked streams with VAD-gated barge-in; chat messaging requires discrete, idempotent, rate-limited transactional messages; ambient OS hooks are system interrupt events.
**Trap to avoid:** Attempting to force all transports into a single bidirectional streaming protocol at the wire level.
**Solution:** Transports adapt raw I/O to/from standard statechart `Event::UserMessage` / `Event::Interrupt` and `Effect::EmitMessage` / `Effect::AudioChunk`.

### Language Choice
- **Rust (`tokio` + lock-free ringbuffers):** Sub-millisecond audio packet framing, Asterisk AudioSocket bridging, and zero-jitter OS hooks.
- **Python / Node:** High-level channel bots (Discord, Slack, Telegram).

---

## 2. Market & Routing (The ModelProvider Seam)

### What Humanity Has Built
- **Intelligent Routers:** RouteLLM (LMSYS Matrix Factorization win-rate classifier: routes to strong model if $P(M_s \succ M_w \mid x) > \alpha$), Not Diamond (Pareto multi-objective cost/quality optimizer with multi-turn session horizon modeling), vLLM Semantic Router (embedding cosine similarity thresholding), OpenRouter Auto (`openrouter/auto`).
- **Gateways & Proxies:** LiteLLM (latency TTFT exponential moving average + RPM/TPM usage-based load balancing + 3-state circuit breakers), Portkey AI Gateway, `CLIProxyAPI` (OAuth / subscription seat pooling and round-robin rotation).

### Quota-Reset Dynamic Optimization Math
For subscription seats with fixed periodic reset deadlines $T_i$ (Anthropic 5h rolling, daily tiers, monthly allowances):
$$C_{\text{eff}}(i, t) = C_{\text{nominal}}(i) \times \left(1 - \frac{R_i(t)}{Q_i \cdot \max(0.01, (T_i - t)/\Delta T_i)}\right)_+$$
When unused quota remains near expiration, $C_{\text{eff}} \to 0$. The router routes speculative rollouts, background RAG indexing, and pre-caching to these expiring seats.

### Prompt Cache Invariant (Prefix Ordering)
KV caches require exact byte prefix matches. To maximize 90% read discounts:
1. `Layer 1`: System Persona & Core Brief (**STABLE** - Breakpoint 1)
2. `Layer 2`: Tool & Function Schemas (**STABLE, Alphabetical** - Breakpoint 2)
3. `Layer 3`: Workspace Map & Static Facts (**STABLE** - Breakpoint 3)
4. `Layer 4`: Append-Only History (**GROWING** - Breakpoint 4)
5. `Layer 5`: Dynamic Volatile Tail (Timestamps, User Turn, Ephemera)

---

## 3. The Spine & Mind (The Statechart & Cadence Seam)

### What Humanity Has Built
- **Pure State Machines:** XState v5 (`getNextSnapshot` pure reducer vs effectful actor execution), LangGraph (Pregel supersteps, checkpointer snapshots for time-travel debugging and replay), Elm Architecture.
- **Actor Frameworks:** Erlang/OTP (`gen_statem`, supervision trees), Rust `ractor` (MPSC actor mailboxes).

### Cadence & The Pulse
- Keepalive ping ("hi luv u") is evaluated against prompt cache economics:
  $$\text{Ping if } P(\text{return}) \times \text{Cold Cost} > \text{Ping Cost}$$
- Idle ticks are funded by tokens that would otherwise expire at the quota reset deadline.

---

## 4. The Hands & Body (The ToolRunner Seam)

### What Humanity Has Built
- **Computer Use:** Anthropic Computer Use API (`computer_20250124` with XGA $1024 \times 768$ coordinate normalization), UI-TARS (end-to-end VLM direct coordinate prediction), Cradle, Native Rust OS Automation (`windows-rs` Direct3D DXGI Desktop Duplication `IDXGIOutputDuplication`, `uiautomation-rs` COM accessibility tree, `enigo`, `rdev`, `active-win`).
- **Protocols:** Model Context Protocol (MCP JSON-RPC 2.0 over `stdio` and Streamable HTTP), OpenAI strict schemas (`strict: true` with grammar-constrained CFG decoders).
- **Coding Harnesses & Sandboxes:** Pi / omp (`hashline` CRC32 content-addressable line anchors preventing stale file corruption, Tree-sitter AST mutations, ConPTY process supervision), Firecracker microVMs ($<125\text{ms}$ boot over `vsock`), E2B sandboxes.

### The Female Join Interface
```rust
#[async_trait]
pub trait ToolRunner: Send + Sync {
    fn manifest(&self) -> ToolManifest;
    async fn invoke(&self, input: Value, ctx: ExecutionContext) -> Result<Receiver<ToolEvent>, ToolError>;
    async fn open_interactive_session(&self, ctx: ExecutionContext) -> Result<(Sender<SessionCommand>, Receiver<ToolEvent>), ToolError>;
}
```

---

## 5. Memory & Provenance (The RecordStore & Observer Seams)

### What Humanity Has Built
- **Tiered Memory:** Letta / MemGPT (3-tier: Core in-context working memory, Recall conversation history, Archival infinite vector storage), Zep / Graphiti (temporal knowledge graph where every edge has `valid_from` and `valid_to` intervals), Microsoft GraphRAG (hierarchical Leiden community detection & summaries), LanceDB (embedded columnar vector/FTS store).
- **Telemetry & Evaluation:** OpenTelemetry GenAI Semantic Conventions (`gen_ai.request.model`, `gen_ai.usage.input_tokens`), Langfuse, Arize Phoenix (LLM-as-a-judge with Bradley-Terry rating models to eliminate position and verbosity biases).

### The Impartial Archivist Pattern
- The archivist is a **passive observer** sitting on the event wire.
- It verifies claimed model actions against the concrete tool execution log (`ToolCompleted` events).
- If a model claims it modified a file or ran a test but no corresponding tool event exists in the audit stream, the archivist records a discrepancy to the scorecard.
