# AGENTS.md

## Cursor Cloud specific instructions

This is the **deprecated** `google-generativeai` Python SDK (client library for Google's Gemini API). It is a single Python package — no Docker, databases, or background services needed.

### Quick reference

| Action | Command |
|---|---|
| Install (editable + dev) | `pip install -e ".[dev]" && pip install pytz` |
| Run tests | `python3 -m unittest` |
| Lint (format check) | `black . --check` |
| Type check | See `CONTRIBUTING.md` — requires `touch google/__init__.py` before running `pytype`, and removing it after |

### Non-obvious caveats

- **`pytz` is not listed in `setup.py` extras but is required by `tests/test_models.py`.** The update script installs it alongside the dev extras.
- **`python` is not on PATH in this environment; use `python3`.** Similarly, pip-installed scripts (e.g. `black`, `pytype`) land in `~/.local/bin`, which may not be on PATH by default. Prefix commands with `PATH="$HOME/.local/bin:$PATH"` or add it to your shell profile.
- **`black --check` reports 68 files needing reformatting.** This is pre-existing in the repo — not a sign of broken setup.
- **All unit tests use mock clients** — no `GOOGLE_API_KEY` is needed to run the test suite. An API key is only required to run scripts in `samples/`.
- **Deprecation warning on import is expected.** The SDK prints a `FutureWarning` recommending migration to `google.genai`.
