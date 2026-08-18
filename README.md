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

Modern PySide6 interface with:
- Live webcam landmark preview
- Sign → text / voice inference
- Training dashboard
- Settings persistence

---

## Screenshots

*(Add screenshots here)*

---

## Quick start

```bash
# Install
pip install -e ".[dev]"

# Run demo (offline, no GPU)
loru demo

# Train a tiny model
loru train --epochs 3

# Run inference
loru infer --input data/samples/hello.json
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

- **Input**: Landmark JSON (MediaPipe Holistic format)
- **Pipeline**: Normalize → Augment → Encode → Model → Decode
- **Output**: Gloss sequence / text / WAV audio

See `data/` for sample landmark sequences.

---

## Diagrams

```mermaid
flowchart LR
    A[Landmarks JSON] --> B[Normalize]
    B --> C[Augment]
    C --> D[Encoder]
    D --> E[Model]
    E --> F[Decoder]
    F --> G[Gloss / Text / WAV]
```

---

## Repository layout

```
loru/
├── src/loru/          # Main package
│   ├── cli.py         # Typer CLI
│   ├── gui/           # PySide6 GUI
│   ├── pipeline/      # Data processing
│   ├── models/        # Model definitions
│   └── voice/         # TTS / WAV export
├── tests/             # Pytest suite
├── data/              # Sample landmark data
├── docs/              # Documentation
├── pyproject.toml     # Project config
├── CONTRIBUTING.md    # Contribution guide
└── README.md          # This file
```

---

## Development

See **[CONTRIBUTING.md](CONTRIBUTING.md)** for:
- Setup & installation
- Running tests & linting
- PR checklist
- MergeOS bounty claim flow
- Good first issues

---

## MergeOS bounties

Loru is part of the **MergeOS** bounty program. Contributors earn **MRG tokens** for merged PRs.

| Bounty | Reward | Status |
| --- | --- | --- |
| [#19 CONTRIBUTING.md](https://github.com/mergeos-bounties/Loru/issues/19) | 25 MRG | Open |
| [#20 CLI polish](https://github.com/mergeos-bounties/Loru/issues/20) | 50 MRG | Open |
| [#21 GUI landing page](https://github.com/mergeos-bounties/Loru/issues/21) | 100 MRG | Open |

**Claim flow:**
1. Star [Loru](https://github.com/mergeos-bounties/Loru) & [MergeOS](https://github.com/mergeos-bounties/mergeos)
2. Comment `I claim this bounty` on the issue
3. Comment on [MergeOS Claim Token #1](https://github.com/mergeos-bounties/mergeos/issues/1) with issue link
4. Open PR with `Fixes #<issue>`

Full policy: [docs/BOUNTY.md](docs/BOUNTY.md)

---

## License

MIT License — see [LICENSE](LICENSE) for details.
