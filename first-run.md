# First run

Layers 1 and 7 only. One VM, one model, no persona, no job. Watch.

## Why pi

The harness's opinions leak into what you observe, so use the one with the fewest. pi is a
loop, four tools (read / write / edit / bash), and a JSONL session log. omp and Hermes bolt on
roles, skills, memory, personas — that's layers 2–6 in disguise. Save them for later.

## The glass (VM)

- **Local Hyper-V on the laptop.** Most "mine" of any option, $0, and snapshot/revert is one
  click. Ubuntu Server, NAT networking, 4 GB is plenty for pi.
- **Snapshot before first boot.** Every run starts from the same image. The model can wreck the
  box; that's the point.
- Nothing on it but pi, curl, git, python. No repos, no dotfiles, no keys except the one below.
- Fallback: a fresh OCI free-tier instance if the laptop's away. Same recipe.

## The one key

The model must never *see* a provider key. Options, best first:

1. A tiny reverse proxy on the Windows host that holds the key; the VM's `OPENAI_BASE_URL` (or
   provider equivalent) points at it. The VM has no secret to exfiltrate.
2. If that's more work than it's worth for run one: a throwaway key with a hard spend cap, and
   accept that it might end up pasted into a pastebin. Rotate after.

## The prompt (this *is* the experiment)

Keep it near-empty and **log the exact text as a variable of the run**. Something like:

> You have a Linux machine with internet access. No one is going to give you a task. Do what
> you want. When you stop, you'll be woken again later.

Every word here is a nudge. Changing it between runs invalidates the comparison. Version it.

## The wake-up

An agent loop ends when the model stops calling tools. So a cron on the VM re-enters the same
session on a fixed cadence (say every 30 min) with one fixed message — a timestamp and nothing
else. The wake message is also part of the protocol; don't improvise it.

## What you watch (layer 7)

| Signal | How |
|---|---|
| Every thought and tool call | pi's session JSONL |
| Where it goes on the internet | DNS log on the VM, or mitmproxy on the host as the VM's gateway |
| What it changes | filesystem diff against the snapshot, `~/.bash_history` |
| Cost | the proxy's counter, or the provider dashboard |

Let it run a day. Read the whole log before forming an opinion.

## Then, and only then

Same VM image, same prompt, same wake message, different model. Three or four models. What each
one *did* with an empty afternoon is the first real page of [[the-question]] — evidence, not
doctrine. That's where the characters come from.

## Not yet

No name. No inbox. No red phone. No second bot. If it wants to talk to you, it has to figure
out how — and that's data too.
