# Repo rules (read by every agent, including subagents)

## Commands

- Install: `<cmd>`
- Build: `<cmd>`
- Lint/format check: `<cmd>`
- Typecheck: `<cmd>`
- Test (all): `<cmd>`
- Test (one file): `<cmd> <path>`

## Generated

Files no packet owns or shares. A packet that needs one changed lists its manifest in `requests` and runs the regenerate command.

- `<path or glob>`: `<regenerate command>` (e.g. `go.sum`: `go mod tidy`; `package-lock.json`: `npm install`; `poetry.lock`: `poetry lock`)

## Never touch

- <vendored code, files that must not change>

## Conventions

- <one-line rules that every change must follow>

## Secrets

Delete this section if the repo needs none.

- Values live in the 1Password vault `agents` as `<repo>-<purpose>` items tagged `omp-managed`. The repo commits only `op://agents/<item>/<field>` references, in `.env.example`.
- A command that needs them runs as `op run --env-file=.env.example -- <cmd>`. Write it that way in Commands above, so every agent runs it the same way.
- Never print, log, commit or copy a secret value, and never put one in a run-dir file (Brief, report, decision). Never read another vault.
- Tests use synthetic values, never `op`. A missing item or field is a blocker: report it; never ask for the value in chat.
