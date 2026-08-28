# Staff conventions

How the one voice calls each staff member non-interactively. Keep this current; a wrong flag
wastes a run.

| Staff | Call | Notes |
|---|---|---|
| **Codex** (`codex` 0.149.1) | `codex exec --skip-git-repo-check "<brief>"` | Defaults to `gpt-5.6-sol` at **low** effort. Web search works. Emits harmless `rmcp` noise about an unreachable MCP at `127.0.0.1:8080`. ~2 min for a sourced survey. |
| **Antigravity** (`agy` 1.1.5) | `agy --print-timeout 8m --output-format json --print "<brief>"` | `--print` takes the prompt as its value — **brief must be last**. Writes its report to `~/.gemini/antigravity-cli/brain/<id>/*.md`; copy it out. Cites bare domain roots, not deep links — treat sourcing as weak. Does not report which model it used. **Headless, it auto-denies its own `read_file` tool** — `--add-dir` doesn't help; inline any file it needs into the prompt. Never reach for `--dangerously-skip-permissions` to get around this. |
| **omp** (`omp` v17) | not yet used as staff | Roles/agents in `~/.omp/agent/`. |

## Briefing rules that have held

- One question per staffer. Ask for a source URL per claim and an explicit "could not verify" section.
- Run from a scratch directory, never a repo.
- Save the raw report under `research/` with the date and the staffer's name in the filename.
- Note the staffer's default model and effort in the relay so the reader can weigh it.
