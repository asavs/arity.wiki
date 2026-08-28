# Multi-Agent Model Selection & Routing Comparison (August 2026)

This report compares three multi-agent/bot systems on their model selection, routing granularity, and dynamic capabilities.

## Comparative Overview

| Feature / System | **Nous Research Hermes Agent (Bot Mode)** | **xAI Grok Bot** | **omp / 'oh my pi'** |
| :--- | :--- | :--- | :--- |
| **Model Choice Grain** | Pinned per Bot profile or changed per session ([Source](https://nousresearch.com)) | Managed & routed automatically per prompt/role ([Source](https://x.ai)) | Pinned per role or pinned via agent frontmatter ([Source](https://github.com/can1357/oh-my-pi)) |
| **Mid-Conversation Auto-Switching** | **No** (Only switches on provider error fallback) ([Source](https://nousresearch.com)) | **Yes** (Automatically routed based on task/role) ([Source](https://x.ai)) | **Yes** (Switches automatically by turn intent/role) ([Source](https://github.com/can1357/oh-my-pi)) |
| **Quota & Rate-Limit State Awareness** | Reacts to rate limits using credential rotation/fallbacks ([Source](https://nousresearch.com)) | Managed SaaS limit handling; no proactive tracking ([Source](https://x.ai)) | Reacts with credential rotation, backoff, and fallbacks ([Source](https://github.com/can1357/oh-my-pi)) |
| **Feedback Loop Modifies Model Choice** | **No** (Learning loop writes/refines `SKILL.md` cards only) ([Source](https://github.com/NousResearch/Hermes-Bot-Mode)) | **No** (Static SaaS routing heuristic) ([Source](https://x.ai)) | **No** (Verification loop fixes code bugs, not routing) ([Source](https://github.com/can1357/oh-my-pi)) |
| **Self-Hostable** | **Yes** (Open-source, supports local Ollama/SQLite) ([Source](https://github.com/NousResearch/Hermes-Bot-Mode)) | **No** (Proprietary cloud VM SaaS environment) ([Source](https://x.ai)) | **Yes** (Open-source CLI, Bun/Rust local runtime) ([Source](https://github.com/can1357/oh-my-pi)) |

---

## Detailed System Analysis

### 1. Nous Research Hermes Agent 'Bot Mode' (Bundled in Hermes Desktop)

*   **Model Selection Granularity:**
    *   Models are **pinned per bot profile** (in the bot's advanced settings / profile configs) or can be switched **per session** via the GUI's model selector or the `/model` CLI command ([Source 1](https://nousresearch.com), [Source 2](https://github.com/NousResearch/Hermes-Bot-Mode)). It does not automatically choose models per individual prompt.
*   **Mid-Conversation Auto-Switching:**
    *   **No.** It does not automatically switch models mid-conversation based on task type. Mid-conversation switches are manually triggered via the `/model <name>` command or the GUI. The only automatic switches are error-triggered fallback events ([Source 1](https://nousresearch.com)).
*   **Quota & Rate-Limit State Awareness:**
    *   **Reactive, not proactive.** It manages rate limits automatically by supporting "credential pools" (rotating multiple keys) and "fallback providers" (automatically switching to a different provider/model if the primary hits a 429/quota error) ([Source 1](https://nousresearch.com), [Source 2](https://hermes-agent.ai)). However, it does not proactively calculate reset timings or quota status to influence model routing prior to encountering errors.
*   **Feedback Loop Modifying Model Choice:**
    *   **No.** While it has a built-in "learning loop" that writes and refines persistent `SKILL.md` files through self-evaluation to improve execution capability, this loop does not change or self-optimize future model selection settings ([Source 1](https://github.com/NousResearch/Hermes-Bot-Mode), [Source 2](https://fastino.ai)).
*   **Self-Hostability:**
    *   **Yes.** The Hermes Agent is open-source (MIT license) and fully self-hostable locally or on VPS/cloud platforms, supporting local model runtimes like Ollama and local storage via SQLite ([Source](https://github.com/NousResearch/Hermes-Bot-Mode)).

---

### 2. xAI Grok Bot (Launched August 2026)

*   **Model Selection Granularity:**
    *   **Managed & Automatic.** Unlike the xAI developer API, Grok Bot has no user-facing model selector or pinning. The platform's automated router directs requests under the hood based on task complexity, query type, and subscription level ([Source](https://x.ai)).
*   **Mid-Conversation Auto-Switching:**
    *   **Yes.** The system dynamically routes prompts to different model configurations (e.g., Fast vs. Expert/Reasoning variants) based on the current step, agent role, and prompt characteristics ([Source](https://x.ai)).
*   **Quota & Rate-Limit State Awareness:**
    *   **Managed.** All rate limits and quotas are managed internally under SaaS tiers (such as SuperGrok Plus). While the infrastructure maintains service uptime via failovers, it does not expose or proactively schedule model routing around quota reset timings to the end user ([Source](https://x.ai)).
*   **Feedback Loop Modifying Model Choice:**
    *   **No.** Grok Bot does not have a performance feedback loop that evaluates historical outcomes to adapt future model routing rules ([Source 1](https://x.ai), [Source 2](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGOp4MdLpTD6BWInnsy1Y3yL_-ya_fvL17ETc1AOGPeffpCuosQ2yB1iO7eTPzceLboXiuFeeTMLIEboZUVhEeQtq7LBN4zmq6tc6efxWiJN37ow2l-TOcrdXLpXNSEN3tGBGqg31mWPv5yeA==)).
*   **Self-Hostability:**
    *   **No.** Grok Bot is a proprietary, closed-source cloud SaaS product that runs persistent agents on xAI's managed Linux VMs ([Source](https://x.ai)).

---

### 3. omp / 'oh my pi' (can1357/oh-my-pi)

*   **Model Selection Granularity:**
    *   **Pinned per role & overridden via frontmatter.** Models are mapped to specific functional roles in configuration files (e.g., `default`, `plan`, `slow`, `smol`, `advisor`, `commit` in `config.yml` or `models.yml`) ([Source 1](https://github.com/can1357/oh-my-pi), [Source 2](https://pi.dev)). Furthermore, individual subagents or task files can specify **frontmatter pins** that explicitly force the use of a specific model for that task, overriding global role settings.
*   **Mid-Conversation Auto-Switching:**
    *   **Yes.** OMP automatically switches models mid-conversation based on the role/intent of the turn (e.g., routing architectural design to a `plan` model, complex reasoning to a `slow` model, and simple formatting to a `smol` model) ([Source](https://github.com/can1357/oh-my-pi)).
*   **Quota & Rate-Limit State Awareness:**
    *   **Reactive.** It supports round-robin credential rotation, automatic retries with triangular backoff, and fallback chains (switching to secondary models/providers on 429/quota exhaustion) ([Source 1](https://github.com/can1357/oh-my-pi), [Source 2](https://pi.dev)). However, it does not proactively schedule model choices around rate-limit reset windows.
*   **Feedback Loop Modifying Model Choice:**
    *   **No.** While it has compiler checks, DAP debugging loops, and hashline verification loops to correct bugs in generated code, the results of these verification tasks do not feed back to dynamically adjust future model configurations ([Source](https://github.com/can1357/oh-my-pi)).
*   **Self-Hostability:**
    *   **Yes.** OMP is open-source (MIT license), runs locally as a terminal CLI tool (packaged via Bun/Rust), and supports local models (e.g., via Ollama) ([Source](https://github.com/can1357/oh-my-pi)).

---

## Verdict: Per-Prompt, Evidence-Driven Model Casting

**No single system among the three implements 'per-prompt, evidence-driven model casting across provider quota, model strengths, and effort level'.**

*   **omp ('oh my pi')** comes the closest: It implements per-prompt/intent-based routing (switching models based on task type/strengths, such as planning vs. coding vs. debugging) and fallback routing across quotas. However, it is **not "evidence-driven"** (it doesn't optimize future model choices based on success/failure feedback loops) and does not proactively cast models across quota reset timings or dynamic effort levels beyond static definitions.
*   **Nous Research Hermes Desktop** has an evidence-driven learning loop (accumulating skill cards based on success), but this loop does **not** dynamically change model configurations or switch models.
*   **xAI Grok Bot** is fully managed, routing prompts automatically behind the scenes based on complexity, but it is proprietary, lacks user-facing configurability, and does not perform evidence-driven self-optimization of model casting.

---

## What Could Not Be Verified

1.  **Grok Bot's Internal Routing Heuristics:** Because xAI's routing engine is proprietary and closed-source, the exact logic for how it determines prompt complexity or handles internal rate limits/reset timing cannot be audited or verified.
2.  **Custom Routing/Quota Plugins:** Whether OMP or Hermes Desktop has undocumented community-made plugins that track quota reset timings to perform proactive routing cannot be verified.
