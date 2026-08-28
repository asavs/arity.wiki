# Staff conventions

How the one voice calls each staff member non-interactively. Keep this current; a wrong flag
wastes a run.

| Staff | Call | Notes |
|---|---|---|
| **Codex** (`codex` 0.149.1) | `codex exec --skip-git-repo-check "<brief>"` | Defaults to `gpt-5.6-sol` at **low** effort. Web search works. Emits harmless `rmcp` noise about an unreachable MCP at `127.0.0.1:8080`. ~2 min for a sourced survey. |
| **Antigravity** (`agy` 1.1.5) | `agy --print-timeout 8m --output-format json --print "<brief>"` | `--print` takes the prompt as its value — **brief must be last**. Writes its report to `~/.gemini/antigravity-cli/brain/<id>/*.md`; copy it out. Cites bare domain roots, not deep links — treat sourcing as weak. Does not report which model it used. **Headless, it auto-denies its own `read_file` tool** — `--add-dir` doesn't help; inline any file it needs into the prompt. Never reach for `--dangerously-skip-permissions` to get around this. |
| **omp** (`omp` v17) | not yet used as staff | Roles/agents in `~/.omp/agent/`. |

## Commit conventions (for the commit-writer role)

- One concern per commit, ordered by dependency: scaffolding, then principles, then research,
  then artifacts that cite them.
- Subject: `type(scope): imperative verb ...`, under 72 characters. Types: `docs`, `chore`,
  `feat`, `fix`, `refactor`, `test`. Scope is the directory or subsystem.
- Body only when the subject can't carry it: what and why, never how it felt. No adjectives,
  no narration, no attribution, no links.
- A forgotten file goes into the commit it belongs to (`--fixup` + autosquash) while nothing is
  pushed; never a "forgot one" commit.
- Line endings are normalized by `.gitattributes`; ignore the CRLF warnings.

## Briefing rules that have held

- One question per staffer. Ask for a source URL per claim and an explicit "could not verify" section.
- Run from a scratch directory, never a repo.
- Save the raw report under `research/` with the date and the staffer's name in the filename.
- Note the staffer's default model and effort in the relay so the reader can weigh it.
