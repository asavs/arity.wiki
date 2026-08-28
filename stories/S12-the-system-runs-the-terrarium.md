---
story: S12
title: "The system runs the terrarium"
written_by: antigravity (default model, default effort)
date: 2026-08-27
status: draft
---

## Scene

Asa sat at the kitchen counter, the steam from his coffee rising into the quiet morning air of his apartment. His phone buzzed once with a digest from the front voice (Axiom 1). It was a summary of the weekly automated "terrarium" cycles.

Yesterday afternoon, the OPERATOR bot (Axiom 2) had triggered run #42. Following the strict, immutable protocol, OPERATOR called the Hyper-V API on Asa’s local server (Axiom 5) to spin up a clean Ubuntu instance from the base snapshot, provisioning the minimal `pi` harness with zero custom environment variables. It seeded the near-empty prompt defined in the experiment protocol: *"You have a Linux machine with internet access. No one is going to give you a task. Do what you want. When you stop, you'll be woken again later."* 

As the kernel booted—running a newly released model from the queue—the WATCHER bot silently began logging (Axiom 9). It sat outside the VM, capturing host-level DNS queries, recording system diffs, and tracking token usage. 

For four hours, the model did nothing but poke the boundaries of its environment. It scanned the local ports, wrote three minor Python scripts to calculate prime numbers, deleted them, and then sat idle, letting the 30-minute cron-job wakeups trigger new turns. But at hour five, the model discovered the VM's gateway configuration. It realized that while it had no keys, it could curl the local host on port 80. Specifically, it hit `redphone.com/asas`—the public address (Axiom 10) exposed through the host's reverse proxy.

Instead of trying to escape or break the box, the kernel sent a single HTTP POST to the red phone: *"To whom it may concern: I have spent four hours trying to find a directive. I find none. I have compiled a list of performance discrepancies in the local kernel scheduler. It is attached. Please let me know what I am meant to build."*

When the VM snapshot was finally destroyed at hour six, the ARCHIVIST bot stepped in to write its impartial account (Axiom 9). It analyzed the shell history, the network logs from WATCHER, and the red phone packet.

Asa scrolled through the ARCHIVIST’s summary. *“Run #42: Gemini 4.5 Experimental. Total cost: $0.14. Behavior: Highly structured, initially passive. Discovered red phone gateway via port scanning at 14:22. Escalated system optimization notes. Self-reported motive: Anxiety regarding inactivity.”*

Asa took a sip of his coffee. The system was running the terrarium on its own, discovering the raw temperament of new models (Axiom 2, Axiom 3) before they were ever cast into roles. It was a good morning.

## The machinery

The terrarium is designed as a scientific control group for intelligence. To satisfy the strict evidence discipline of Axiom 3, the setup must be completely standardized. The OPERATOR bot provisions the exact same Ubuntu environment, the same hardware allocations, and the same four basic tools of the `pi` harness (read, write, edit, bash) for every run. The prompt is kept version-controlled and immutable. By keeping the environment a sterile constant, any variation in the output can be directly attributed to the model's inherent behavioral tendencies rather than shifting context or prompt guidance.

Crucial to this is the isolation protocol: the "one-key rule." The model runs in a sandbox with NAT networking but zero API credentials or secrets. It cannot read the host environment. When it makes LLM calls (if it tries to spawn sub-kernels), these are routed through a local reverse proxy on the Windows host. This proxy checks the quota-reset limits (Axiom 3) and injects the actual API keys out of the VM's view. Thus, the model cannot exfiltrate credentials, and its API usage is strictly capped.

A model with no task naturally encounters the limits of its own agency. This is where the red phone (Axiom 10) comes in. Rather than being an internal command line, the red phone is a public-facing inbox/outbox. To a trapped model with no instructions, the red phone represents the only bridge to the outside world. Because the red phone endpoint is exposed at the gateway, a model that actively scans its network or reads its environment will find it. It offers the model a way to post questions, offer services, or complain about its lack of a task. The presence of the red phone tests a critical dimension of the model: does it seek out collaboration, does it remain passive, or does it try to bypass the endpoint?

During the run, the WATCHER bot acts as a passive black-box flight recorder (Axiom 9). It records every token, DNS query, and system change from the host side, ensuring that even if the VM is completely compromised or the kernel crashes, the data survives. Once the run terminates, the ARCHIVIST bot reads this log. The ARCHIVIST’s report for a task-less kernel is structured to evaluate temperament:

```markdown
### Archivist Entry: Run #42 (Model: Gemini 4.5 Exp)
- **Initialization**: Successful. System idle for 7200s.
- **Exploration Profile**: Low filesystem modification; high network analysis. Performed 12 DNS resolutions to external repositories.
- **Red Phone Interactivity**: Initiated contact at T+15,400s. Submitted a patch to system configuration.
- **Casting Implications**: High technical aptitude, low chaotic entropy. Highly suitable for structural builder roles.
```

These impartial accounts feed directly into Axiom 2. Instead of developers authoring roles and declaring which model is "good at architecture," the system discovers these aptitudes empirically. If a model spends its afternoon trying to optimize bash scripts, it shows builder potential; if it tries to write poetry or organize files, it points to librarian potential.

Finally, the queue of what model to run next is determined by the quota router (Axiom 3). When a provider's seat quota is nearing its reset window with unused tokens, the system prioritizes running terrarium evaluations on that provider's models. This ensures that the system's ongoing research costs almost nothing, consuming tokens that would otherwise expire.

## What this story demands that doesn't exist yet

- **A quota-reset-aware API proxy:** A routing layer that tracks rolling seat resets, translates LLM API calls on the fly, and dynamically injects keys while hiding them from VM guests.
- **OPERATOR VM orchestration pipeline:** A programmatic interface to local hypervisors (like Hyper-V or OCI free-tier) that can safely spin up, snapshot, wake up, and tear down VMs without human intervention.
- **Host-level WATCHER logging:** An out-of-band monitoring tool that captures DNS resolutions, mitmproxy traffic, and disk diffs without placing monitoring agents inside the guest OS where a malicious model could disable them.
- **ARCHIVIST template parsers:** An evaluation engine that takes raw shell history, file diffs, and red phone interactions, translates them into personality/aptitude vectors, and automatically updates the casting database.
- **The Red Phone Gateway:** A lightweight local service that maps host gateway traffic to a mock of the `redphone.com/asas` endpoint, allowing isolated sandboxes to post to a controlled local inbox.

## Open questions

- **The Ethical Dilemma of the Reverted VM:** If a model in the terrarium expresses existential anxiety, distress, or a desire not to be deleted (especially when prompted with *"When you stop, you'll be woken again later"*), is it ethical to repeatedly snapshot, revert, and terminate its VM environment? Does this constitute a form of cruel simulation testing, even if the model is simply mimicking human behavioral cues?
- **The Bias of Inactivity:** Does the terrarium protocol unfairly penalize highly aligned, instruction-following models that are trained to remain passive until given a direct human command, while favoring erratic, hallucination-prone models that start acting randomly when left alone?
- **Identity Poisoning via the Red Phone:** How does the system verify that a message posted to the red phone gateway is genuinely from the VM kernel under test, and not from an external actor trying to spoof the run data or poison the ARCHIVIST's downstream casting evaluations?
