# AGENTS.md

Instructions for AI coding agents working in this repository.

## Project Snapshot

- Language: Python 3.12+
- Packaging: `pyproject.toml`-based project (`dataton-2026`)
- Current state: early scaffold (`main.py` only, empty `src/` and `data/`)

## Source Of Truth

- Project metadata and Python requirement: `pyproject.toml`
- Entry point example: `main.py`

## Quick Start Commands

- Activate environment (if present): `source .venv/bin/activate`
- Run current app entrypoint: `python main.py`

## Working Conventions

- Keep implementation code under `src/` as the project grows.
- Treat `data/` as input/output data storage, not for executable code.
- Prefer small, focused changes; avoid broad refactors in this early-stage repo.
- If adding dependencies, update `pyproject.toml` in the same change.

## Validation Expectations

- There is no established test suite yet.
- For code changes, at minimum run relevant scripts directly (for now, `python main.py` where applicable).
- If you introduce tests, document how to run them in `README.md` and keep commands reproducible.

## Documentation Expectations

- Keep `README.md` updated when adding:
  - new commands,
  - project structure conventions,
  - required environment setup.