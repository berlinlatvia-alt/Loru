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

Loru includes a modern **PySide6** desktop application.

```bash
pip install -e ".[gui]"
loru-gui
```

Features:
- Real-time webcam landmark capture (MediaPipe)
- Sign → text inference
- Sign → voice (WAV export via pyttsx3)
- Training visualization
- Settings persistence

---

## Screenshots

*(Add screenshots here)*

---

## Quick start

```bash
# Clone
https://github.com/mergeos-bounties/Loru.git
cd Loru

# Install
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"

# Run demo
loru demo

# Run tests
pytest
```

---

## CLI reference

```bash
loru --help
```

| Command | Description |
| --- | --- |
| `loru demo` | Run offline hello-world demo |
| `loru train` | Toy training loop |
| `loru infer` | Run inference on landmark JSON |
| `loru serve` | Start FastAPI server (optional) |
| `loru data` | Data utilities |
| `loru gui` | Launch desktop GUI |

---

## Data & pipeline

```
landmarks (JSON) → feature extractor → classifier → gloss/text → TTS → WAV
```

- **Input**: MediaPipe landmark sequences (JSON)
- **Features**: Distances, angles, velocities
- **Model**: Lightweight classifier (sklearn / tiny torch)
- **Output**: Gloss → sentence → voice

---

## Diagrams

```mermaid
flowchart LR
    A[Webcam / Video] --> B[MediaPipe Landmarks]
    B --> C[Feature Extraction]
    C --> D[Classifier]
    D --> E[Gloss / Text]
    E --> F[TTS]
    F --> G[WAV Audio]
```

---

## Repository layout

```
Loru/
├── src/loru/           # Main package
│   ├── cli.py          # Typer CLI
│   ├── core/           # Core logic
│   ├── gui/            # PySide6 GUI
│   └── api/            # FastAPI (optional)
├── tests/              # Pytest suite
├── data/               # Sample landmark data
├── docs/               # Documentation
├── pyproject.toml      # Project config
└── README.md
```

---

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md) for:
- Setup instructions
- Test commands
- PR checklist
- MergeOS bounty claim flow

---

## MergeOS bounties

Loru is part of the **MergeOS** bounty program. See open issues labeled `bounty`.

- [Bounty policy](docs/BOUNTY.md)
- [Claim Token #1](https://github.com/mergeos-bounties/mergeos/issues/1)
- [MergeOS org](https://github.com/mergeos-bounties)

---

## License

MIT — see [LICENSE](LICENSE).
