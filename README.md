# Loru

[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/downloads/)
[![Version](https://img.shields.io/badge/version-0.3.0-0E8A16.svg)](pyproject.toml)
[![Qt GUI](https://img.shields.io/badge/GUI-PySide6-41CD52.svg)](src/loru/gui/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![MergeOS](https://img.shields.io/badge/MergeOS-bounties-5319E7.svg)](https://github.com/mergeos-bounties)

**Loru** is an offline **sign language** toolkit: landmark sequences → gloss/text, and sign → **voice (WAV)** — demos and train loops without a GPU for the smoke path.

**Product:** [mergeos-bounties/Loru](https://github.com/mergeos-bounties/Loru)

---

## Table of contents

- [Highlights](#highlights)
- [Desktop GUI (Qt)](#desktop-gui-qt)
- [Screenshots](#screenshots)
- [Quick start](#quick-start)
- [CLI reference](#cli-reference)
- [Data & pipeline](#data--pipeline)
- [Diagrams](#diagrams)
- [Repository layout](#repository-layout)
- [Development](#development)
- [MergeOS bounties](#mergeos-bounties)
- [License](#license)

---

## Highlights

| Mode | Description |
| --- | --- |
| **Sign → text** | Landmark JSON sequences → gloss / sentence |
| **Sign → voice** | Recognition + TTS-style WAV export |
| **Offline demo** | Samples, toy train, infer `hello` end-to-end |
| **Desktop GUI** | Modern **PySide6** app (`loru-gui`) |
| **Gloss vocab** | Default gloss set for demos |
| **Serve** | Optional FastAPI for integration |

---

## Desktop GUI (Qt)

```bash
pip install -e ".[gui]"
loru-gui
```

Modern PySide6 app with:
- Live webcam landmark overlay (MediaPipe)
- Record / playback landmark JSON
- Inference → gloss → TTS (WAV)
- Theme switching, settings persistence

---

## Screenshots

*(Add screenshots here)*

---

## Quick start

```bash
# Install
pip install -e .

# Run demo (offline, no GPU)
loru demo

# Train toy model
loru train --epochs 3

# Infer from landmark JSON
loru infer data/hello.json
```

---

## CLI reference

```bash
loru --help
loru demo --help
loru train --help
loru infer --help
loru serve --help
```

---

## Data & pipeline

- **Landmark JSON** → `data/*.json` (MediaPipe holistic format)
- **Gloss vocab** → `loru/vocab/gloss.txt`
- **Model artifacts** → `models/` (gitignored)

---

## Diagrams

*(Architecture diagrams here)*

---

## Repository layout

```
loru/
├── src/loru/           # Package
│   ├── cli.py          # Typer CLI
│   ├── gui/            # PySide6 GUI
│   ├── core/           # Core pipeline
│   └── vocab/          # Gloss vocabulary
├── tests/              # Pytest suite
├── data/               # Sample landmark JSON
├── models/             # Trained models (gitignored)
├── pyproject.toml      # Build config
├── CONTRIBUTING.md     # Contribution guide
├── LICENSE             # MIT
└── README.md           # This file
```

---

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md) for:
- Setup instructions
- Test commands
- Code quality checks
- PR checklist
- MergeOS bounty claim flow

---

## MergeOS bounties

Loru is part of the **MergeOS** bounty program. Contributors earn **MRG tokens** for merged PRs.

| Bounty | Reward | Status |
| --- | --- | --- |
| [#19 CONTRIBUTING.md](https://github.com/mergeos-bounties/Loru/issues/19) | 25 MRG | ✅ Done |
| [#20 CI improvements](https://github.com/mergeos-bounties/Loru/issues/20) | 50 MRG | Open |
| [#21 GUI polish](https://github.com/mergeos-bounties/Loru/issues/21) | 100 MRG | Open |

**Claim flow:** Star repos → Comment `I claim this bounty` → Comment on [MergeOS Claim Token #1](https://github.com/mergeos-bounties/mergeos/issues/1) → Open PR with `Fixes #<issue>`

See [docs/BOUNTY.md](docs/BOUNTY.md) for full policy.

---

## License

MIT — see [LICENSE](LICENSE).
