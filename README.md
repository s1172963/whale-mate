# Whale Mate · Multi-Subject AI Learning & Quiz Platform

**A 100% Python (Tkinter/ttk) offline desktop quiz platform** — Duolingo-style daily practice, configurable question banks, a guided AI tutor (Big Whale AI), a gamified AI Battle mode, a mistake book and learning history with CSV/PDF export, and a full multi-role account/question-bank management system.

> **Core Developer: YUAN YINGCONG ([@s1172963](https://github.com/s1172963))**

## 🎁 Final Deliverable

- **Windows build (ready to run)**: [Releases · WhaleMate_v1.0_Windows.zip](https://github.com/s1172963/whale-mate/releases/tag/v1.0) — unzip, open the `WhaleMateEXE` folder and double-click `WhaleMate.exe` (no Python installation required).
- **Demo accounts**: admin `admin` / `whaleme123`; regular user `demo` / `demo1234` (or simply continue as a guest).
- **AI features**: the Big Whale AI tutor and AI Battle require your own LLM API key in the app's Settings (a DeepSeek-compatible endpoint is supported); without a key you can still practice, use the mistake book, learning history and question-bank management normally.

## 📸 Screenshots

| Home | Login |
| --- | --- |
| ![home](docs/screenshots/slide03.png) | ![login](docs/screenshots/slide05.png) |
| **Quiz & AI Tutor** | **Mistake Book** |
| ![quiz](docs/screenshots/slide08.png) | ![mistakes](docs/screenshots/slide10.png) |
| **Learning History** | **Question Bank** |
| ![history](docs/screenshots/slide12.png) | ![bank](docs/screenshots/slide14.png) |
| **AI Battle** | **User Management** |
| ![battle](docs/screenshots/slide16.png) | ![users](docs/screenshots/slide18.png) |

## ✨ Core Features

- **Fully configurable question banks**: 60 sample questions across English / Math / Science plus procedurally generated question art; supports personal and public banks, with JSON/CSV import and validation.
- **Daily practice (Duolingo-style)**: learning streaks, daily goal and quick start; a five-step quiz setup (bank / title / difficulty / time limit / question count).
- **Big Whale AI guided tutor**: on the first question it gives step-by-step hints instead of the full answer, and only reveals the complete solution on a follow-up; it responds with encouraging feedback whether you answer right or wrong.
- **AI Battle (signature feature)**: upgrades the AI from assistant to opponent — set the subject, AI difficulty, question count and starting HP; the AI shows its reasoning while playing alongside you, making practice more engaging through gamification.
- **Mistake book & export**: mistakes are collected automatically; redo all mistakes, review per-question explanations, or re-practice a single question; export to CSV / PDF.
- **Learning history & export**: overall statistics plus every study record; like entries, write study notes, and export the whole history in one click from the top of the page.
- **Question-bank management & roles**: stem / option CRUD, unique IDs, template and image import; three-tier roles (admin / user / guest) with PBKDF2 password hashing, and admins can manage users and public banks.
- **UI & localization**: light / dark themes, Chinese/English switching, and adjustable window size.

## 🏗 Architecture

- **100% Python standard library**: Tkinter/ttk desktop GUI + JSON persistence, no third-party runtime dependencies.
- **Layered design**: `models` (validation / scoring) · `storage` (atomic `JsonStore` writes) · `repositories` (question-bank / progress repositories) · `services` (selection / grading / mistakes / results) · `auth` (PBKDF2 accounts and RBAC) · `i18n` · GUI modules.
- **Account security**: PBKDF2-HMAC-SHA256 (600,000 iterations + random salt), with per-account UUID isolation of learning progress.
- **Testing & quality**: a `unittest` suite (business logic, storage, i18n and real Tk widget integration tests) + Ruff static checks.
- **Internationalization**: Chinese message keys + `locales/en.json` catalogs, with placeholder consistency covered by automated tests.

## 🚀 Run from Source

Requires Python 3.10+ (with Tcl/Tk). Tested on Windows / Python 3.13.9 / Tk 8.6 — no `pip install` needed:

```powershell
python main.py
# or
python -m learning_platform
```

## 🌿 Branches

| Branch | Description |
| --- | --- |
| `final-modified` (default / recommended) | **Final delivered version** source (delivered by core developer YUAN YINGCONG) |
| `main` | Team v1.2 base version (built by the other developer, Scott Wu) |

## 👥 Team & Contributions

- **Core Developer · Final Release Lead — YUAN YINGCONG (GitHub: [@s1172963](https://github.com/s1172963))**
  - Designed and delivered the `final-modified` final version (commit `9433c61`, authored by `s1172963`), the main implementer of the delivered build:
  - **UI/UX overhaul**: the interface motion system (`learning_platform/motion.py`), design tokens (`learning_platform/ui_tokens.py`) and a reusable widget library (`learning_platform/widgets.py`); refactored the main UI `gui.py`, completed the Chinese/English localization `i18n.py` / `locales/en.json`, and enhanced `services.py`.
  - **Question content & visual assets**: designed and procedurally generated 60 question illustrations plus three subject cover images (`scripts/generate_question_art.py`, `scripts/make_placeholders.py`), together with the matching `data/questions/*.json`.
  - **Design & development docs**: authored `DESIGN.md` and `docs/IMAGE_MATCHING.md`.
  - **Quality assurance & verification**: extended and maintained `tests/test_extensions.py`, `tests/test_gui.py`, `tests/test_roles_and_language.py`, and wrote end-to-end battle / multi-round playthrough scripts to compare and verify the original and modified versions.
- **Co-developer — Scott Wu (GitHub: s1176962)**: team base version v1.2 (the `main` branch).
- Note: this repository is derived from the original team collaboration repository and contains the final delivered `final-modified` branch.

## 📁 Project Structure (excerpt)

```text
main.py                       # application entry point
learning_platform/
  gui.py / motion.py / ui_tokens.py / widgets.py   # main UI, motion system, design tokens, widget library
  auth.py / storage.py / repositories.py / services.py  # accounts & roles, atomic storage, repositories, services
  ai_assistant.py / battle_ui.py / editor_ui.py / user_ui.py  # AI tutor, battle, question-bank editor, user management
  i18n.py / locales/          # Chinese/English localization
data/questions/*.json         # English / Math / Science question banks
assets/images/                # question art and subject cover images
scripts/                      # question-art and placeholder generation scripts
docs/                         # design docs, screenshots
tests/                        # unittest tests (business / storage / i18n / GUI integration)
```

## License & Usage

This repository is for portfolio and demonstration purposes. The AI persona (Big Whale AI) is intended for demonstration only, not for commercial use, and will be replaced if any rights are infringed.
