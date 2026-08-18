# Contributing to Loru

Thank you for your interest in contributing to **Loru**! This guide covers setup, testing, PR checklist, and the MergeOS bounty claim flow.

---

## Quick Setup

```bash
# 1. Fork & clone
https://github.com/mergeos-bounties/Loru
cd Loru

# 2. Create virtual environment (Python 3.11+)
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 3. Install in editable mode with dev dependencies
pip install -e ".[dev]"

# 4. (Optional) Install GUI dependencies
pip install -e ".[gui]"

# 5. (Optional) Install all extras
pip install -e ".[dev,gui,torch,api,voice]"
```

---

## Running Tests

```bash
# Run all tests with coverage
pytest --cov=loru --cov-report=term --cov-fail-under=75

# Run tests only (no coverage)
pytest

# Run a specific test file
pytest tests/test_cli.py

# Run with verbose output
pytest -v
```

---

## Code Quality Checks

```bash
# Format check (run before committing)
ruff format --check .

# Auto-format
ruff format .

# Lint check
ruff check .

# Auto-fix lint issues
ruff check --fix .
```

---

## PR Checklist

Before opening a PR, ensure:

- [ ] **Tests pass**: `pytest --cov=loru --cov-fail-under=75`
- [ ] **Format check passes**: `ruff format --check .`
- [ ] **Lint passes**: `ruff check .`
- [ ] **Type hints** added for new public functions (where practical)
- [ ] **Docstrings** for new modules/classes/functions (Google style)
- [ ] **README updated** if CLI flags, commands, or features change
- [ ] **CHANGELOG.md** updated (if exists) or version bump noted
- [ ] **Commit messages** follow conventional commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`) 
- [ ] **PR title** is descriptive and references the issue: `Fixes #<issue-number>`

---

## MergeOS Bounty Claim Flow

If you're working on a **MergeOS bounty issue**:

1. **Star the repos**
   - ⭐ https://github.com/mergeos-bounties/Loru
   - ⭐ https://github.com/mergeos-bounties/mergeos

2. **Claim the bounty**
   - Comment on the Loru issue: `I claim this bounty`
   - Comment on [MergeOS Claim Token #1](https://github.com/mergeos-bounties/mergeos/issues/1) with a link to the Loru issue

3. **Open a PR**
   - Push your changes to a branch on your fork
   - Open a PR to `mergeos-bounties/Loru:main`
   - Include `Fixes #<issue-number>` in the PR description

4. **Review & Merge**
   - Maintainer reviews → merges on Loru
   - MRG credit issued on MergeOS ledger to `github:<your-username>`

**Policy**: See [docs/BOUNTY.md](docs/BOUNTY.md)

---

## Project Structure

```
Loru/
├── src/loru/           # Main package
│   ├── cli.py          # Typer CLI entrypoint
│   ├── gui/            # PySide6 desktop app
│   ├── pipeline/       # Inference/training pipeline
│   └── utils/          # Shared utilities
├── tests/              # Pytest test suite
├── data/               # Sample gloss data (JSON)
├── pyproject.toml      # Project config (build, deps, tools)
├── README.md           # Project documentation
├── CONTRIBUTING.md     # This file
├── LICENSE             # MIT license
└── docs/               # Additional docs (BOUNTY.md, etc.)
```

---

## Development Tips

- **Run the CLI**: `loru --help` or `python -m loru.cli --help`
- **Run the GUI**: `loru-gui` or `python -m loru.gui.app`
- **Add test data**: Place JSON gloss files in `data/`
- **Pre-commit** (optional): Install `pre-commit` and run `pre-commit install` to auto-run checks on commit

---

## Questions?

- Open a [GitHub Discussion](https://github.com/mergeos-bounties/Loru/discussions)
- Check existing [Issues](https://github.com/mergeos-bounties/Loru/issues)
- Review [MergeOS Bounties](https://github.com/mergeos-bounties/mergeos/issues) for paid work

---

*Happy contributing! 🤟*