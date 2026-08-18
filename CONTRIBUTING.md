# Contributing to Loru

Thank you for your interest in contributing to Loru! This guide will help you get started.

## Table of Contents

- [Development Setup](#development-setup)
- [Running Tests](#running-tests)
- [Code Style](#code-style)
- [Pull Request Checklist](#pull-request-checklist)
- [MergeOS Bounty Claim Flow](#mergeos-bounty-claim-flow)

## Development Setup

### Prerequisites

- Python 3.11 or higher
- Git
- (Optional) PySide6 for GUI development

### Installation

```bash
# Clone the repository
git clone https://github.com/mergeos-bounties/Loru.git
cd Loru

# Create a virtual environment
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

### Pre-commit Hooks (Recommended)

```bash
pip install pre-commit
pre-commit install
```

## Running Tests

```bash
# Run all tests
pytest

# Run tests with coverage
pytest --cov=loru --cov-report=term-missing

# Run tests for a specific module
pytest tests/test_cli.py

# Run tests in parallel
pytest -n auto
```

## Code Style

This project uses **Ruff** for linting and formatting.

```bash
# Check formatting (runs in CI)
ruff format --check .

# Auto-format code
ruff format .

# Lint code
ruff check .

# Auto-fix linting issues
ruff check --fix .
```

### Code Standards

- Line length: 100 characters
- Target Python version: 3.11+
- Type hints encouraged for public APIs
- Follow existing patterns in the codebase

## Pull Request Checklist

Before submitting a PR, please ensure:

- [ ] **Tests pass**: `pytest` passes locally
- [ ] **Code formatted**: `ruff format --check .` passes
- [ ] **Linting clean**: `ruff check .` passes
- [ ] **Type hints**: New public functions have type hints
- [ ] **Documentation**: Updated relevant docs/README if needed
- [ ] **Commit messages**: Clear, descriptive commit messages
- [ ] **Single focus**: PR addresses one issue/feature
- [ ] **Linked issue**: PR description references the issue (e.g., `Fixes #123`)

### PR Title Format

Use conventional commits format:

- `feat: add new feature`
- `fix: resolve bug`
- `docs: update documentation`
- `refactor: code restructuring`
- `test: add tests`
- `chore: maintenance tasks`

## MergeOS Bounty Claim Flow

If you're working on a MergeOS bounty issue:

1. **Star the repositories**:
   - ⭐ [mergeos-bounties/Loru](https://github.com/mergeos-bounties/Loru)
   - ⭐ [mergeos-bounties/mergeos](https://github.com/mergeos-bounties/mergeos)

2. **Claim the bounty**: Comment on the GitHub issue: `I claim this bounty`

3. **Register claim on MergeOS**: Comment on [MergeOS Claim Token #1](https://github.com/mergeos-bounties/mergeos/issues/1) with a link to the Loru issue

4. **Open a PR**: Submit a PR to Loru with `Fixes #<issue-number>` in the description

5. **Review & Merge**: Maintainer reviews → merges on Loru → MRG credit issued on MergeOS ledger to `github:<author>`

### Bounty Policy

See [docs/BOUNTY.md](docs/BOUNTY.md) for full policy details including payout scale (25/50/100/200 MRG).

## Getting Help

- Open a [GitHub Discussion](https://github.com/mergeos-bounties/Loru/discussions) for questions
- Check existing [Issues](https://github.com/mergeos-bounties/Loru/issues)
- Review the [README](README.md) for project overview

---

*Thank you for contributing to Loru! 🤟*