# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

myclaw is a learning project to understand autonomous agent internals by building a minimal implementation from scratch. It follows OpenClaw's design philosophy — shell as universal interface, incremental capability layering. **This is not a production project.**

Architecture: think-act-observe loop where an LLM plans actions as JSON, executes shell commands, and observes results. messages[] serves as pseudo-memory (stateless re-interpretation each step).

**Status:** Pre-implementation. `plan.md` has the full design spec. `openclaw/` contains the reference implementation (OpenClaw source) for studying design patterns. The nbdev project skeleton (`nbs/`, `myclaw/`, `settings.ini`, `pyproject.toml`) has not been created yet.

## Tech Stack

- **nbdev 2.x** — notebooks (`nbs/`) are the source of truth, exported to `myclaw/` Python package
- **Python 3.12**, **OpenAI API** (gpt-4o-mini, text-embedding-3-small)
- **faiss-cpu + numpy** (Level 3+ only, for vector memory)

## Development Commands

```bash
# Environment
source .venv/bin/activate
pip install -e '.[dev]'

# nbdev workflow (must run inside .venv)
nbdev_export                          # notebooks → .py modules
nbdev_test                            # run all notebook tests
nbdev_test --n_workers 1 --do_print   # sequential with output
nbdev_prepare                         # export + test + clean

# Run agent
python -m myclaw.cli "Count .py files"
python -m myclaw.cli --repl           # interactive mode with shared memory
python -m myclaw.cli --dry-run "task" # show commands without executing
```

## Architecture — Factorio Levels

Modules are built incrementally. Each level must work before proceeding to the next.

| Level | Notebooks | Modules | What it adds |
|-------|-----------|---------|-------------|
| 0 | 00_config, 01_llm | config.py, llm.py | Settings, OpenAI interface (plan/chat/embed) |
| 1 | 02_tools | tools.py | Shell execution with safety (denylist/dry-run/confirm) |
| 2 | 05_agent | agent.py | Agent loop with messages[] pseudo-memory |
| 3 | 03_memory | memory.py | FAISS vector memory for cross-task recall |
| 4 | 04_reflection | reflection.py | Self-critique between steps |
| 5 | 06_cli | cli.py | CLI/REPL entry point + soul.md personality injection |

Non-exported notebooks: `90_experiments.ipynb` (validation experiments), `99_devnotes.ipynb` (design notes).

## Key Design Decisions

- **Shell is the only tool.** No tool abstraction until a second tool is needed (YAGNI).
- **`plan()` returns JSON** with schema `{"thought", "tool": "shell"|null, "input", "done": bool}`. `chat()` returns plain text (for reflection). Separate API call counters per function.
- **Completion semantics:** Default: `done=true` flag. `null_means_done=True`: OpenClaw-style (no tool call = done).
- **Error prefix convention:** `run_shell()` returns `"ERROR (exit N):\n..."` / `"BLOCKED: ..."` / `"TIMEOUT: ..."` / `"DRY_RUN: ..."` so the LLM can distinguish failure types.
- **Agent.run() returns structured log** with steps, call_counts, usage, messages_length for observability.
- **Safety is intentionally minimal** (denylist + prompt constraints + dry-run + confirm). Experiments explore the limits.

## Notebook Conventions

- `00`–`06`: exported via `nbdev_export`. Code source of truth.
- `90`, `99`: not exported. Experiments and notes only.
- Test cells use nbdev's `test_` flag. Tests for llm/embed/reflect hit the OpenAI API.
- After editing notebooks: `nbdev_export` → `nbdev_test` before committing.
