# Staff conventions

How the one voice calls each staff member non-interactively. Keep this current; a wrong flag
wastes a run.

| Staff | Call | Notes |
|---|---|---|
| **Codex** (`codex` 0.149.1) | `codex exec --skip-git-repo-check "<brief>"` | Defaults to `gpt-5.6-sol` at **low** effort. Web search works. Emits harmless `rmcp` noise about an unreachable MCP at `127.0.0.1:8080`. ~2 min for a sourced survey. |
| **Antigravity** (`agy` 1.1.5) | `agy --print-timeout 8m --output-format json --print "<brief>"` | `--print` takes the prompt as its value — **brief must be last**. Writes its report to `~/.gemini/antigravity-cli/brain/<id>/*.md`; copy it out. Cites bare domain roots, not deep links — treat sourcing as weak. Does not report which model it used. **Headless permissions (verified 2026-08-28, `impl/agy3/INVESTIGATION.md`):** read/write work only after project registration — run `--new-project --mode accept-edits` once from inside the directory. Shell (`command`) is denied unless the exact command prefix is in `permissions.allow` of the *global* `~/.gemini/antigravity-cli/settings.json` (the shared `config.json` allowlist is ignored); no project-scoped alternative exists. `-i` with piped stdin hangs. Never reach for `--dangerously-skip-permissions`; the vendor-intended unlock is the allow rule, and that's the user's call. |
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

## Relay rules (learned 2026-08-28, the A/B/C night)

- **The relay is glue, not a mind.** Copy files, run the CLI, save output, log. A model in the
  relay reached for the unsafe flag four times and tried to edit a global config once. Where a
  relay must be an agent (Antigravity needs hands), its rules say *transcribe verbatim, never
  fix* and it writes a `RELAY.md` with one row per round.
- **One clock.** Write `start.ts` before every CLI call and `end.ts` after, every attempt, in
  the house directory. `glean.py` reads them. A wall figure in prose is not a measurement.
- **Wait in the foreground.** A relay that ends its turn "waiting for the notification" has
  halted (norms finding #4). Poll with a bounded loop and re-issue; never stop without output.
- **Stdin for long briefs.** Windows argv caps near 32k chars. Codex and Claude read `-`;
  Antigravity does not, so chunk under 25k per turn with `--continue`.
- **Snapshot the ground truth.** Every brief carries the wiki hash it was written against; the
  judge reads that version.

## Briefing rules that have held

- One question per staffer. Ask for a source URL per claim and an explicit "could not verify" section.
- Run from a scratch directory, never a repo.
- Save the raw report under `research/` with the date and the staffer's name in the filename.
- Note the staffer's default model and effort in the relay so the reader can weigh it.
