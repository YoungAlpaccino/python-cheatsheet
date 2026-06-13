# Python Cheatsheets — Backend · AI · Embedded

> Dense, copy-pasteable Python references for the three areas where people actually ship: **backend services**, **AI/ML**, and **embedded**. No fluff, no 40-page tutorials — just the patterns you reach for daily.

This is a working reference, not a beginner course. Every cheatsheet is built to be skimmed, copied, and adapted. If it saved you a Google search, it earned its place.

<p align="center">
  <a href="#-cheatsheets">Cheatsheets</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-who-this-is-for">Who it's for</a> •
  <a href="#-contributing">Contribute</a>
</p>

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)
![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)
![Last Commit](https://img.shields.io/github/last-commit/YoungAlpaccino/python-cheatsheet)
![Stars](https://img.shields.io/github/stars/YoungAlpaccino/python-cheatsheet?style=social)

---

## 📑 Cheatsheets

| Cheatsheet | What's inside |
|---|---|
| 🐍 [Python Core & Idioms](./cheatsheets/python-core.md) | The language essentials pros actually use: comprehensions, typing, dataclasses, context managers, the gotchas |
| ⚙️ [Backend & APIs](./cheatsheets/python-backend.md) | **The main event.** FastAPI, async, SQLAlchemy, auth, background jobs, Docker, project layout |
| 🤖 [AI & Machine Learning](./cheatsheets/ai-ml-python.md) | NumPy, pandas, scikit-learn, PyTorch, and calling LLM APIs from Python |
| 🧠 [LLM Apps in Python](./cheatsheets/llm-python.md) | The special one — building real LLM features: clients, streaming, tool use, RAG, the way we did it for [awesome-llm-engineering](https://github.com/YoungAlpaccino/awesome-llm-engineering) |
| 🔌 [Embedded Python](./cheatsheets/embedded-python.md) | MicroPython, Raspberry Pi GPIO, serial/I2C/SPI, and where Python fits in hardware |

---

## ⚡ Quick Start

```bash
# Modern Python project setup (uv — fast, recommended)
pip install uv
uv init myproject && cd myproject
uv add fastapi uvicorn

# ...or classic venv
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install fastapi uvicorn
```

Then jump into the cheatsheet that matches what you're building. Each one stands alone.

---

## 🎯 Who this is for

- **Backend devs** who want the FastAPI/async/SQLAlchemy patterns without re-reading the docs.
- **AI/ML practitioners** who need the pandas/PyTorch/LLM snippets at hand.
- **Embedded tinkerers** wiring up a Pi or a microcontroller with Python.
- Anyone who's tired of bookmarking 12 blog posts to remember one decorator.

---

## 🤝 Contributing

PRs welcome — corrections, new snippets, whole new cheatsheets. See [CONTRIBUTING.md](./CONTRIBUTING.md). The rule: **dense and correct beats long and vague.**

## License

Released under the [MIT License](./LICENSE) — free to use, modify, and distribute.

---

<p align="center"><i>If this saved you time, a ⭐ helps others find it.</i></p>
