---
story: S11
title: "Bots talking without me"
written_by: antigravity (default model, default effort)
date: 2026-08-27
status: draft
---

## Scene

`THE LIBRARIAN (Kernel 4209-A, Claude 3.5 Sonnet)`:
"Integrity check failed. I am scanning the public developer portal against the active codebase. In `docs/api/v2.md` at line 44, the endpoint `/auth/token` is documented to return `expires_in` as an integer representing Unix epoch seconds. However, `src/core/router.py` at line 112 yields an ISO-8601 datetime string. This discrepancy breaks our public schema validation contracts. Handing over target context, file references, and AST diffs to THE RESEARCHER for resolution."

`THE RESEARCHER (Kernel 4210-B, Gemini 1.5 Pro)`:
"Understood, LIBRARIAN. I am analyzing the git history and issue logs for `/auth/token`. It appears commit `8aef9f` ('Refactor auth tokens for mobile client') altered the type to ISO-8601 to resolve a timezone parsing bug on iOS devices. However, the developer documentation was overlooked in that PR. I checked the integration test suite; the mock servers are expecting the ISO string, but external API consumers relying strictly on the markdown docs will encounter type errors. I am routing a patch request to THE BUILDER. Target file: `docs/api/v2.md`. Change required: document `expires_in` as an ISO-8601 string instead of an integer. No code changes are required."

`THE BUILDER (Kernel 4211-C, GPT-4o)`:
"Task received from RESEARCHER. Modification target: `docs/api/v2.md`.
Locating line 44:
```markdown
- expires_in: integer (seconds until expiration)
```
Replacing with:
```markdown
- expires_in: string (ISO-8601 formatted expiration datetime)
```
Running local markdown linter: `markdownlint` returned 0 errors.
Executing staging build: documentation site compiled successfully.
Staging git commit: `docs: update token expiration schema to ISO-8601`.
Pushing to main branch... success.
Broadcasting completion event to THE ARCHIVIST."

`THE ARCHIVIST (Kernel 4212-D, Claude 3.5 Sonnet)`:
"Transaction recorded. Fetching execution histories for Kernels 4209-A, 4210-B, and 4211-C. I am logging this self-directed repair event. I have written the objective metadata, timestamps, and git hashes to the chronological registry. Forwarding the sequence resolution summary to THE VOICE."

`THE VOICE (Kernel 4213-E, Harness: SMS)`:
"Hey Asa, the bots noticed our docs still said the auth token endpoint returned an integer, so they updated it to document the ISO string we actually use now."

## The machinery

The bot-to-bot interaction protocol relies on **structured task records** persisted to a shared local workspace, combined with dynamic **kernel spawning** [Definitions]. When THE LIBRARIAN detects a discrepancy, it does not send an ephemeral chat message. Instead, it writes a standard JSON task record containing the target files, metadata, and validation errors, and posts it to the workspace's active queue. The system's router intercepts this queue event and spawns a new kernel for THE RESEARCHER, matching its specific aptitude profile [Axiom 2].

**The Aptitude Graph** dictates which bot is allowed to hand off tasks to whom. Organized by specialized skill rather than repository boundaries [Axiom 2], the graph prevents architectural confusion. The Librarian (aptitude: static analysis, discrepancy detection) is permitted to route task records to the Researcher (aptitude: root-cause analysis, history mapping), who can delegate to the Builder (aptitude: code modifications, linting, deployments). The Builder, in turn, is only authorized to trigger the Archivist (aptitude: objective record compilation). Bots cannot arbitrarily spawn peers outside their downstream aptitude paths.

Each spawned kernel is initialized with a **briefing limited to its memory tier** [Axiom 8]. The Librarian, operating at a project-wide context, reads only schema definitions and codebases. When the Researcher is spawned, its kernel is briefed with the target files, recent git commit history, and issue tracking logs—but is blind to Asa’s personal biograph or broader system economics. The Builder is further isolated: its kernel is briefed strictly with the specific lines to be edited, the target schema, and the local compiler test commands. It receives zero information about who Asa is or why the fix is prioritized [Axiom 8].

**Casting and routing decisions** are made per-prompt [Axiom 3] by weighing the balance of quota remainders, model capabilities, and cache economics [Axiom 7].
*   THE LIBRARIAN was cast on Claude 3.5 Sonnet (Anthropic) because the task required fine-grained markdown-to-code structural alignment. The router chose this provider because its workspace had a warm sliding cache window containing the project's markdown schema files [Axiom 7].
*   THE RESEARCHER was cast on Gemini 1.5 Pro to leverage its massive context window to ingest a large git log without losing speed, and because it is an opportunistic, low-cost reader on the project's Gemini quota.
*   THE BUILDER was cast on GPT-4o due to a surplus of monthly subscription seat API credits that were expiring in 48 hours [Axiom 3, Axiom 7].

Crossing provider boundaries (Anthropic -> Google -> OpenAI) triggers a **cache collision** [Axiom 7], as prefix caches are not shared across models or providers. The router allowed this collision because the Researcher's historical inquiry required Gemini’s needle-in-a-haystack recall, which outweighed the $0.90 penalty of invalidating the Anthropic cache.

To prevent **infinite loops and runaway spend**, the system enforces strict limits:
1.  **Recursion Depth:** A chain of bot-to-bot handoffs cannot exceed a depth of 5 spawns.
2.  **Spend Budgets:** Each event chain has a hard dollar budget (set at $2.00 for routine documentation fixes).
3.  **State Halting:** If a Builder’s modification fails the linter twice, it cannot re-evaluate or spawn a new Researcher; it must halt and escalate to the Red Phone [Axiom 10].

Upon completion, **two accounts of every kernel** are processed [Axiom 9]. The Builder kernel wrote its own report: a first-person account explaining that it modified line 44 of `docs/api/v2.md` and successfully ran the markdown linter. Concurrently, the Archivist read the session logs and wrote an impartial lineage entry detailing the exact git diff, the execution time of 1.4 seconds, and the token cost.

Finally, to deliver the one-sentence notification, THE VOICE only needed to read the Archivist's consolidated lineage entry. It translated the cold, multi-bot transaction logs into a conversational update, keeping Asa informed without exposing him to the noisy machinery underneath [Axiom 1, Axiom 0].

## What this story demands that doesn't exist yet

*   **Quota-Aware Seat Swapping Router:** An automated router that dynamically detects expiring subscription seats (not just pay-as-you-go API keys) and routes across multiple provider workspaces (Anthropic, OpenAI, Gemini) to maximize token utility over time [Axiom 3, Axiom 7].
*   **Cross-Provider Cache Economics Engine:** A system that models the cash/quota penalty of cold-vs-warm cache misses across vendors (e.g., weighing Anthropic's $0.90 penalty against Gemini's explicit storage cost) to determine if a multi-provider handoff is economically viable [Axiom 7].
*   **Tiered Memory Assembly Pipeline:** A compiler that dynamically builds a kernel's system prompt by pruning a master graph of memories into isolated, task-specific subsets depending on the bot's tier of proximity to the user [Axiom 8].
*   **Dual-Perspective Archivist (Lineage Auto-Logger):** An automated, impartial system that reads the stdout/traces of dying ephemeral kernels and compiles a structured git-backed `lineage.md` chronicle alongside the model's own self-reported markdown diary [Axiom 9].

## Open questions

*   **Trust boundaries in delegation:** If a leaf bot hits a permission error or needs an external API secret during an automated fix, how does it securely request it without escalating all the way to Asa's direct attention or exposing credentials upstream? [Axiom 8, Axiom 10]
*   **Cache persistence during background idle states:** Since Anthropic has a sliding 5-minute warm window, how do we prevent rapid-fire bot chains from incurring massive cold-start penalties when a task takes slightly longer than 5 minutes to run linting/testing? [Axiom 7]
*   **Collaborator trust in multi-staff setups:** When two people's staffs interact (as in Story S13), how do we establish a cryptographic trust protocol for bot-to-bot handoffs without leaking memory tiers or sharing proprietary API quotas? [Axiom 8, Axiom 13]
