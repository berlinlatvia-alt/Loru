# Contributing to Loru

Thank you for your interest in contributing to Loru! This guide will help you get started.

## Setup

### Prerequisites

- Python 3.11+
- Git
- (Optional) PySide6 for GUI development

### Installation

```bash
# Clone the repository
git clone https://github.com/mergeos-bounties/Loru.git
cd Loru

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install in development mode with dev dependencies
pip install -e ".[dev]"

# For GUI development
pip install -e ".[gui]"

# For API development
pip install -e ".[api]"

# For voice/TTS features
pip install -e ".[voice]"

# Install all optional dependencies
pip install -e ".[dev,gui,api,voice,torch]"
```

## Development Workflow

### Code Style

We use **Ruff** for formatting and linting:

```bash
# Check formatting (runs in CI)
ruff format --check .

# Auto-format code
ruff format .

# Lint code
ruff check .

# Auto-fix lint issues
ruff check --fix .
```

### Running Tests

```bash# Run all tests with coverage
pytest --cov=loru --cov-report=term --cov-report=xml

# Run tests with verbose output
pytest -v

# Run specific test file
pytest tests/test_cli.py -v

# Run tests and fail if coverage < 75%
pytest --cov=loru --cov-fail-under=75
```

### Pre-commit Checks

Before committing, run:

```bash
ruff format --check . && ruff check . && pytest --cov=loru --cov-fail-under=75
```

## Pull Request Checklist

Before submitting a PR, ensure:

- [ ] **Tests pass**: `pytest --cov=loru --cov-fail-under=75`
- [ ] **Code formatted**: `ruff format --check .` passes
- [ ] **No lint errors**: `ruff check .` passes
- [ ] **Type hints** added for new functions (where practical)
- [ ] **Docstrings** for new public functions/classes
- [ ] **README updated** if CLI interface changes
- [ ] **CHANGELOG.md** updated (if exists) or version bump noted
- [ ] **Single logical change** per PR
- [ ] **Descriptive commit messages**
- [ ] **PR description** explains the change and references related issues

## MergeOS Bounty Claim Flow

If you're working on a MergeOS bounty:

1. **Star the repositories**:
   - [Loru](https://github.com/mergeos-bounties/Loru)
   - [MergeOS](https://github.com/mergeos-bounties/mergeos)

2. **Claim the bounty**: Comment `I claim this bounty` on the GitHub issue

3. **Register claim on MergeOS**: Comment on [MergeOS Claim Token #1](https://github.com/mergeos-bounties/mergeos/issues/1) with a link to the Loru issue

4. **Open a PR** to Loru with `Fixes #<issue-number>` in the PR description

5. **Maintainer reviews** → merges PR → MRG credit issued to `github:<author>` on MergeOS ledger

See [BOUNTY.md](docs/BOUNTY.md) for full policy.

## Project Structure

```
src/loru/           # Main package
├── cli.py          # Typer CLI entry point
├── gui/            # PySide6 GUI
├── pipeline/       # Sign language processing pipeline
├── data/           # Data loading utilities
└── voice/          # TTS/voice export

tests/              # Pytest test suite
data/               # Sample gloss data (JSON)
docs/               # Documentation
```

## Adding New Gloss Data

Gloss samples live in `data/` as JSON files. See existing files (e.g., `data/bounty-25.json`) for format.

## Questions?

- Open a [GitHub Discussion](https://github.com/mergeos-bounties/Loru/discussions)
- Check existing [issues](https://github.com/mergeos-bounties/Loru/issues)
- Review [MergeOS bounties](https://github.com/mergeos-bounties/Loru/labels/bounty)

---

*By contributing, you agree your contributions will be licensed under the MIT License.*
