# AGENTS.md

<!--
Project file. Goes in the repository root.
Extends the global ~/.codex/AGENTS.md and overrides it on conflict.
Keep here only what's specific to THIS project: commands, stack, conventions.
Communication style, anti-over-engineering, scope, and verification rules are already set globally — don't duplicate them.
Fill in the <...> placeholders and delete irrelevant lines.
-->

## Project overview

- What it is: <one or two sentences — the project's purpose>
- Stack: <e.g. PySpark 3.5, Airflow 2.9, Greenplum, Python 3.12>
- Entry point / how it runs: <e.g. DAGs in dags/, pipelines in src/pipelines/>

## Structure

- `<dir>/` — <what it's responsible for>
- `<dir>/` — <what it's responsible for>

## Commands

```bash
# Set up environment
<command, e.g. uv sync  |  pip install -e ".[dev]">

# Run locally
<command>

# Lint & format
<command, e.g. ruff check . && ruff format .>

# Types
<command, e.g. mypy src/>
```

There are no automated tests in this project — only linters/type-checks above. Before finishing a task, run everything listed here and fix failures, even if I didn't ask separately.

## Project style & conventions

- Formatter/linter: <e.g. ruff, line-length 100>
- Config: <e.g. YAML via Pydantic/OmegaConf; no hardcoded values>
- Logging: <e.g. standard logging, no print in prod>
- <other project rules>

## Git & PR

- Commit format: Conventional Commits, English, no emojis.
- Commit body: what changed and why. Don't list changed files — visible in diff.
- MR description template:
  - What changed
  - Why
  - How verified (paste actual command output, not a summary)
  - Risks
  - What the human reviewer should double-check
- never edit old commits, just add new code in new commit

## Do not touch / handle with care

- <files, migrations, secrets, keys, prod configs the agent must not change>
- <dangerous commands that must not be run>

## Decision log (DECISIONS.md)

- Before proposing a plan for any non-trivial task, read `DECISIONS.md` in the repo root first — it holds prior architectural decisions and the reasons behind non-obvious code.
- If you land on a non-trivial architectural decision or workaround during a task (e.g. why a join strategy, partitioning choice, or schema workaround was picked), append a dated entry to `DECISIONS.md` before finishing. Keep it short: what was decided and why, not a full changelog.
- Don't put task-specific history (ticket numbers, one-off context) here or in AGENTS.md — that belongs in the ticket/MR description only. This file is for decisions that will matter to future tasks, not a log of what happened.
