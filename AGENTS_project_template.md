# AGENTS.md

<!--
Project file. Goes in the repository root.
Extends the global ~/.codex/AGENTS.md and overrides it on conflict.
Keep here only what's specific to THIS project: commands, stack, conventions.
Communication style and anti-over-engineering rules are already set globally — don't duplicate them.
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

Before finishing a task, run the lint listed above and fix failures, even if I didn't ask separately.

## Project style & conventions

- Formatter/linter: <e.g. ruff, line-length 100>
- Config: <e.g. YAML via Pydantic/OmegaConf; no hardcoded values>
- Logging: <e.g. standard logging, no print in prod>
- <other project rules>


## Git & PR

Commit format: Conventional Commits, English, no emojis.
Commit body: what changed and why. Do not list changed files — visible in diff.

## MR description template

- What changed
- Why
- How verified (paste actual `make check` output, not a summary)
- Risks
- What the human reviewer should double-check

Never touch files outside the plan agreed with the user without explicitly flagging it first.
After making changes, always run the checks from the Commands section and show real output.