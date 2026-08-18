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
- Live webcam landmark preview (MediaPipe)
- Record / playback landmark sequences
- One-click infer → gloss → TTS WAV
- Dark/light theme, responsive layout

---

## Screenshots

*(Add screenshots here)*

---

## Quick start

```bash
# Clone & install
git clone https://github.com/mergeos-bounties/Loru.git
cd Loru
pip install -e ".[dev]"

# Run CLI demo
loru demo

# Train toy model
loru train --epochs 3

# Infer from landmarks JSON
loru infer data/hello.json
```

---

## CLI reference

```bash
loru --help              # Top-level help
loru demo --help         # Offline demo pipeline
loru train --help        # Toy training loop
loru infer --help        # Inference from landmarks
loru export --help       # Export model / ONNX
loru serve --help        # FastAPI server (optional)
loru data --help         # Data utilities
```

---

## Data & pipeline

- **Input**: MediaPipe holistic landmarks (JSON, 543 landmarks × 3 dims per frame)
- **Pipeline**: Normalize → Sequence model → Gloss logits → CTC decode → Text
- **Voice**: Text → `pyttsx3` → WAV export
- **Gloss vocab**: `data/*.json` (see [bounty-25.json](data/bounty-25.json) format)

---

## Diagrams

```mermaid
flowchart LR
    A[Webcam / Video] --> B[MediaPipe Holistic]
    B --> C[Landmark JSON]
    C --> D[Normalize + Augment]
    D --> E[Sequence Model]
    E --> F[CTC Decode]
    F --> G[Gloss / Text]
    G --> H[pyttsx3 TTS]
    H --> I[WAV Output]
```

---

## Repository layout

```
Loru/
├── src/loru/           # Main package
│   ├── cli.py          # Typer CLI
│   ├── gui/            # PySide6 GUI
│   ├── pipeline/       # Core ML pipeline
│   ├── data/           # Data loading
│   └── voice/          # TTS export
├── tests/              # Pytest suite
├── data/               # Sample gloss JSON
├── docs/               # Documentation
├── pyproject.toml      # Build config
├── CONTRIBUTING.md     # Contribution guide
└── README.md           # This file
```

---

## Development

See **[CONTRIBUTING.md](CONTRIBUTING.md)** for:
- Setup & installation
- Code style (Ruff)
- Running tests with coverage
- PR checklist
- MergeOS bounty claim flow

---

## MergeOS bounties

Loru is part of the **MergeOS** bounty program. Open bounties are labeled [`bounty`](https://github.com/mergeos-bounties/Loru/labels/bounty).

**Claim flow:**
1. Star [Loru](https://github.com/mergeos-bounties/Loru) & [MergeOS](https://github.com/mergeos-bounties/mergeos)
2. Comment `I claim this bounty` on the issue
3. Comment on [MergeOS Claim Token #1](https://github.com/mergeos-bounties/mergeos/issues/1) with issue link
4. Open PR with `Fixes #<issue>`

**Payout:** Maintainer merges → MRG credit on MergeOS ledger (25/50/100/200 scale).

See [BOUNTY.md](docs/BOUNTY.md) for policy.

---

## License

MIT License — see [LICENSE](LICENSE).

---

*Built with ❤️ by [MergeOS](https://github.com/mergeos-bounties) contributors.*
