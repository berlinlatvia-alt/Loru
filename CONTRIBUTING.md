# Contributing to Loru

Thank you for your interest in contributing to Loru! This guide will help you get started.

## Setup

### Prerequisites

- Python 3.11 or higher
- Git
- (Optional) PySide6 for GUI development

### Installation

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/your-username/Loru.git
   cd Loru
   ```

2. Create a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. Install development dependencies:
   ```bash
   pip install -e ".[dev]"
   ```

   For GUI development, also install:
   ```bash
   pip install -e ".[gui]"
   ```

## Test Commands

### Run all tests with coverage
```bash
pytest --cov=loru --cov-report=term --cov-fail-under=75
```

### Run tests only (no coverage)
```bash
pytest
```

### Run a specific test file
```bash
pytest tests/test_cli.py
```

### Run linting and format checks
```bash
# Check formatting
ruff format --check .

# Check linting
ruff check .
```

### Auto-fix formatting and linting issues
```bash
ruff format .
ruff check --fix .
```

### Run the CLI locally
```bash
loru --help
loru demo
```

### Run the GUI locally
```bash
loru-gui
```

## Pull Request Checklist

Before submitting a PR, please ensure:

- [ ] **Tests pass**: All existing tests pass (`pytest`)
- [ ] **Coverage maintained**: Coverage doesn't drop below 75%
- [ ] **Code formatted**: `ruff format --check .` passes
- [ ] **No lint errors**: `ruff check .` passes
- [ ] **Type hints**: New code includes type hints where appropriate
- [ ] **Documentation updated**: README or docstrings updated for new features
- [ ] **Commit messages**: Clear, descriptive commit messages
- [ ] **Single focus**: PR addresses one issue/feature
- [ ] **Linked issue**: PR description includes `Fixes #<issue-number>`

## MergeOS Bounty Claim Flow

If you're working on a MergeOS bounty:

1. **Star the repositories**:
   - [Loru](https://github.com/mergeos-bounties/Loru)
   - [MergeOS](https://github.com/mergeos-bounties/mergeos)

2. **Claim the bounty**: Comment `I claim this bounty` on the GitHub issue

3. **Register claim on MergeOS**: Comment on [MergeOS Claim Token #1](https://github.com/mergeos-bounties/mergeos/issues/1) with a link to the Loru issue

4. **Open a PR**: Submit a PR to Loru with `Fixes #<issue-number>` in the description

5. **Review & merge**: Maintainer reviews → merge → MRG credit on MergeOS ledger

See [BOUNTY.md](docs/BOUNTY.md) for full policy details.

## Code Style

- Follow [PEP 8](https://pep8.org/) with Ruff's default rules (line length: 100)
- Use type hints for function signatures
- Write docstrings for public functions/classes
- Keep functions small and focused

## Reporting Issues

- Search existing issues first
- Use the issue templates when available
- Provide minimal reproduction steps
- Include Python version, OS, and relevant logs

## Questions?

Open a [Discussion](https://github.com/mergeos-bounties/Loru/discussions) or ask in the issue tracker.
