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
```

## Running Tests

```bash
# Run all tests with coverage
pytest --cov=loru --cov-report=term --cov-report=xml

# Run tests only (no coverage)
pytest

# Run specific test file
pytest tests/test_cli.py

# Run with verbose output
pytest -v
```

## Code Quality

```bash
# Check formatting
ruff format --check .

# Auto-format code
ruff format .

# Lint code
ruff check .

# Auto-fix lint issues
ruff check --fix .
```

## PR Checklist

Before submitting a PR, ensure:

- [ ] Tests pass locally (`pytest`)
- [ ] Code is formatted (`ruff format --check .`)
- [ ] No lint errors (`ruff check .`)
- [ ] New code has tests (if applicable)
- [ ] Documentation updated (if applicable)
- [ ] Commit messages are clear and descriptive
- [ ] PR description explains the changes and references related issues

## MergeOS Bounties & Claim Flow

Loru participates in the **MergeOS bounty program**. Contributors can claim MRG tokens for merged PRs.

### How to Claim a Bounty

1. **Star the repositories**:
   - [Loru](https://github.com/mergeos-bounties/Loru)
   - [MergeOS](https://github.com/mergeos-bounties/mergeos)

2. **Comment on the bounty issue**: `I claim this bounty`

3. **Comment on MergeOS [Claim Token #1](https://github.com/mergeos-bounties/mergeos/issues/1)** with a link to the bounty issue

4. **Open a PR** to Loru with `Fixes #<issue-number>` in the PR description

### Payout

- Maintainer reviews PR → merge on Loru
- **MRG credit** on MergeOS ledger to `github:<author>` (25/50/100/200 scale)
- See [BOUNTY.md](docs/BOUNTY.md) for full policy

## Development Workflow

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes
4. Run tests and linting
5. Commit with clear messages
6. Push to your fork
7. Open a PR against `main`

## Project Structure

```
src/loru/          # Main package
├── cli.py         # CLI entry point
├── gui/           # PySide6 GUI
├── core/          # Core logic
└── ...
tests/             # Test suite
data/              # Sample data
```

## Questions?

Open an issue or join the discussion on GitHub!
