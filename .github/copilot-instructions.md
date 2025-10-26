## Purpose
This file gives focused, actionable guidance for AI coding agents working in this repository so they can be productive immediately.

## Repo snapshot (what I found)
- Tiny personal project with a few top-level files: `learning.py`, `waiting.py`, `hello.md` and a `madmd/README.md` profile file.
- There are no CI configs, no packaging files (`requirements.txt`, `pyproject.toml`, etc.), and no existing agent/AI instruction files to merge.

## Languages & how to run code
- Primary language: Python (simple scripts). No explicit version file; use system `python3` on macOS.
- To run the visible script quickly:

  python3 learning.py

`learning.py` prints a short message and defines a simple function; `waiting.py` and `hello.md` are currently placeholders (empty).

## Key files to inspect for context
- `learning.py` — simple script showing how the repo uses Python scripts.
- `waiting.py` — empty file (placeholder). Treat as a small module that may be implemented in future changes.
- `madmd/README.md` — author's profile and intent (personal / learning-focused).

## Project-specific patterns and conventions
- Minimal repo: changes are small, often one-file updates. Prefer minimal, well-scoped edits (one small script or README change per PR).
- Keep outputs deterministic and side-effect free where possible. The repo currently uses print-based scripts for demonstration.
- Use repository root for any new artifacts: if adding dependencies, add a `requirements.txt` at repo root; if adding tests, add a `tests/` folder and a `pyproject.toml` or `requirements-dev.txt`.

## Useful examples for the agent
- Small change example (add function behavior): edit `learning.py` and add unit-test-style code under `if __name__ == "__main__":` to keep execution portable.

  Example pattern in this repo:

  - Edit `learning.py`
  - Keep top-level behavior in a guarded main block:

    if __name__ == "__main__":
        my_function()

- Placeholder handling: if a file is empty (like `waiting.py`), annotate it with a short docstring and leave a minimal, safe implementation rather than removing the file.

## Integration points & external dependencies
- None detected. No external services, APIs, or frameworks are referenced in the current files.

## When to create PRs and what to include
- Keep PRs tiny and focused (single logical change). Include: changed files, short description, and a one-line runtime verification (e.g., `python3 learning.py` produces X).

## Safety and scope notes for AI edits
- Do not invent new files at non-root locations without adding a short README entry or `requirements.txt` when dependencies are introduced.
- Avoid making sweeping architecture changes; repository appears to be a learning sandbox — prefer incremental improvements.

## If you need to extend this repository
- Add `requirements.txt` and `tests/` if you introduce dependencies or tests.
- If you add automation (CI), place workflow files under `.github/workflows/` and include minimal commands to run the tests with `python3 -m pytest` (after adding pytest to dev requirements).

---
If any section is unclear or you'd like me to include run outputs, test scaffolding, or a suggested `requirements.txt`, tell me which part to expand and I'll update this file.
