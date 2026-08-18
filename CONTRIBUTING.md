# Contributing to Loru

Thank you for your interest in contributing to Loru! This guide will help you get started.

## Quick Setup

```bash
# Clone the repository
git clone https://github.com/mergeos-bounties/Loru.git
cd Loru

# Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install development dependencies
pip install -e ".[dev]"

# Optional: Install GUI dependencies
pip install -e ".[gui]"

# Optional: Install API dependencies
pip install -e ".[api]"
```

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

## Code Quality

```bash
# Check formatting (run before committing)
ruff format --check .

# Auto-format code
ruff format .

# Lint code
ruff check .

# Auto-fix lint issues
ruff check --fix .
```

## PR Checklist

Before submitting a pull request, ensure:

- [ ] **Tests pass**: `pytest --cov=loru --cov-fail-under=75` passes
- [ ] **Code formatted**: `ruff format --check .` passes
- [ ] **No lint errors**: `ruff check .` passes
- [ ] **Type hints**: New code includes type hints where appropriate
- [ ] **Documentation**: Updated docstrings and README if needed
- [ ] **Changelog**: Added entry to `CHANGELOG.md` (if applicable)
- [ ] **Commit messages**: Follow conventional commits (e.g., `feat:`, `fix:`, `docs:`, `refactor:`)
- [ ] **Linked issue**: PR description includes `Fixes #<issue-number>`

## Development Workflow

1. **Fork** the repository
2. **Create a branch**: `git checkout -b feat/my-feature` or `fix/my-fix`
3. **Make changes** with tests
4. **Run quality checks** (see above)
5. **Commit** with clear messages
6. **Push** and open a PR

## MergeOS Bounty Claim Flow

If you're working on a MergeOS bounty:

1. **Star** the repositories:
   - [Loru](https://github.com/mergeos-bounties/Loru)
   - [MergeOS](https://github.com/mergeos-bounties/mergeos)

2. **Claim the bounty** by commenting on the GitHub issue:
   ```
   I claim this bounty
   ```

3. **Register claim on MergeOS**: Comment on [MergeOS Claim Token #1](https://github.com/mergeos-bounties/mergeos/issues/1) with a link to the Loru issue

4. **Open a PR** to Loru with `Fixes #<issue-number>` in the description

5. **Maintainer reviews** → merge → MRG credit on MergeOS ledger

See [BOUNTY.md](docs/BOUNTY.md) for full policy.

## Project Structure

```
loru/
├── src/loru/          # Main package
│   ├── cli.py         # CLI entry point
│   ├── gui/           # PySide6 GUI
│   ├── pipeline/      # Data processing pipeline
│   └── ...
├── tests/             # Test suite
├── data/              # Sample data
├── docs/              # Documentation
└── pyproject.toml     # Project config
```

## Adding New Features

- **CLI commands**: Add to `src/loru/cli.py` using Typer
- **Pipeline stages**: Extend `src/loru/pipeline/` 
- **GUI features**: Work in `src/loru/gui/`
- **Tests**: Add corresponding tests in `tests/`

## Reporting Issues

- Use the [issue tracker](https://github.com/mergeos-bounties/Loru/issues)
- Include steps to reproduce, expected vs actual behavior
- Add relevant labels (bug, enhancement, good-first-issue, etc.)

## Good First Issues

Look for issues labeled [`good-first-issue`](https://github.com/mergeos-bounties/Loru/labels/good-first-issue) — these are beginner-friendly tasks.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).

---

**Questions?** Open a [discussion](https://github.com/mergeos-bounties/Loru/discussions) or ask in the issue tracker.
