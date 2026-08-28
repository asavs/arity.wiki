# Parts bin

Nothing here is the answer. Each of these solves a real, narrower problem — worth raiding for
ideas or infrastructure, not adopting wholesale.

| Project | What it actually is | What's worth borrowing | Why it's not the whole thing |
|---|---|---|---|
| **omp** (`~/.omp/agent`) | A coding-agent harness with a role→model doctrine and per-agent tool scoping | The role/tool-scoping *pattern* — read-only scout, no-edit reviewer, etc. — is exactly the "don't give a role tools it doesn't need" idea, already working | Its roles are software-engineering job tiers (scout, reviewer, task-opus), not persona/identity — a different taxonomy wearing a similar shape |
| **API cocktail** | Multi-provider API key vending/rotation proxy | Credential plumbing underneath any of this | Solves billing/keys, not identity or embodiment |
| **mcp-cocktail** | Benchmarks and guardrails competing MCP tool servers per domain | The scorecard/trial idea — evidence-based ranking instead of asserted doctrine — could apply to role→model fit too, not just tool-arm reliability | Built for tool reliability, not persona distillation |
| **Buzz** | A chat relay + desktop/mobile app with a named-agent roster and per-agent Nest | The UI and persona-nest shape (each agent: own memory, own workspace, @mention-addressable) is close to right | Relay is Block-hosted — sovereignty problem; registration needs a manual step through Block's desktop app, not automatable |
| **Hermes Bot Mode** | Open-source (MIT) multi-persona plugin for a desktop agent app | Isolated profile per persona (own model pin, own SOUL.md, own memory) is close to the target shape, and it's self-hostable. **Real-profile browsing** (2026-08): a snapshot of your own Chrome/Edge/Brave logins, tools `browser_navigate/click/type/snapshot/vision`, consent-gated, explicitly "not an isolation boundary" — the transport brokie's social operator needs, scoped to that role only | Still someone else's whole app to live inside of — so use it as the browser/comms plug, not the core |

**Reassessed 2026-08-28** after the five-house run and the harness-engineering playbook
(`research/2026-08-28-harness-engineering-notes.md`): omp and Hermes are *outer harnesses* and
they are likely to solve most seams. omp is the harness research shipped — hashline (Can.ac's
edit-format result that lifted 15 of 16 models), prewalk, snap compact — and it was the only
house where Gemini could run its own code tonight. Rule: **use them outright behind the seams;
copy the pattern, never the code; keep only the composer, continuity, and the trial.**
| **Grok Bot** | xAI's proprietary always-on agent product | The always-on, own-cloud-computer framing | Closed, no free tier — already disqualified once on cost/sovereignty grounds; revisiting it doesn't change either fact |
