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

Modern PySide6 desktop app with:
- Live webcam landmark overlay (MediaPipe)
- Record / replay landmark sequences
- Sign → text inference
- Sign → voice (WAV export)
- Model management

---

## Screenshots

| GUI Main | Recording | Inference |
| --- | --- | --- |
| ![main](docs/screenshots/gui-main.png) | ![record](docs/screenshots/gui-record.png) | ![infer](docs/screenshots/gui-infer.png) |

---

## Quick start

```bash
# Install
pip install -e ".[dev]"

# Run demo (offline, no GPU)
loru demo

# Train a tiny model on sample data
loru train --epochs 3

# Run inference
loru infer --input data/samples/hello.json

# Export sign → voice WAV
loru voice --input data/samples/hello.json --output hello.wav
```

---

## CLI reference

```bash
loru --help
loru demo --help
loru train --help
loru infer --help
loru voice --help
loru serve --help
```

---

## Data & pipeline

```
landmarks (JSON) → [preprocess] → sequences → [model] → gloss/text → [TTS] → WAV
```

- **Input**: MediaPipe holistic landmarks (543 points × 3D) per frame
- **Preprocessing**: Normalize, interpolate, augment
- **Model**: Tiny transformer (CPU-friendly)
- **Output**: Gloss IDs → text → optional voice synthesis

---

## Diagrams

```mermaid
flowchart LR
    A[Webcam / Video] --> B[MediaPipe Holistic]
    B --> C[Landmark JSON]
    C --> D[Preprocess]
    D --> E[Transformer Model]
    E --> F[Gloss / Text]
    F --> G[pyttsx3 TTS]
    G --> H[WAV Output]
```

---

## Repository layout

```
loru/
├── src/loru/           # Package source
│   ├── cli.py          # Typer CLI entrypoint
│   ├── gui/            # PySide6 GUI
│   ├── pipeline/       # Preprocess, model, inference
│   ├── data/           # Sample data, vocab
│   └── voice/          # TTS integration
├── tests/              # Pytest suite
├── data/               # Sample landmark JSON
├── docs/               # Documentation
├── pyproject.toml      # Project config
└── README.md           # This file
```

---

## Development

See **[CONTRIBUTING.md](CONTRIBUTING.md)** for:

- Development setup
- Running tests
- Code style (Ruff)
- Pull request checklist
- MergeOS bounty claim flow

---

## MergeOS bounties

Loru is part of the **MergeOS** bounty program. Contributors earn **MRG tokens** for merged PRs.

| Bounty | Reward | Status |
| --- | --- | --- |
| [#19 CONTRIBUTING.md](https://github.com/mergeos-bounties/Loru/issues/19) | 25 MRG | 🟢 Open |
| [#20 CLI polish](https://github.com/mergeos-bounties/Loru/issues/20) | 50 MRG | 🟢 Open |
| [#21 GUI features](https://github.com/mergeos-bounties/Loru/issues/21) | 100 MRG | 🟢 Open |
| [#22 Model improvements](https://github.com/mergeos-bounties/Loru/issues/22) | 200 MRG | 🟢 Open |

**Claim flow:** See [CONTRIBUTING.md#mergeos-bounty-claim-flow](CONTRIBUTING.md#mergeos-bounty-claim-flow)

**Policy:** [docs/BOUNTY.md](docs/BOUNTY.md)

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

*Built with ❤️ by [MergeOS](https://github.com/mergeos-bounties) contributors*