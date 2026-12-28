# Oware Project

The Oware board game, playable in the terminal or the browser, against a friend or an AI (Easy, Medium, Hard).

Built with Python, FastAPI and React, using object-oriented programming throughout.

**New here? Read [CONTRIBUTING.md](CONTRIBUTING.md) before you write any code.**

## Setup

You need Git, Python 3.11 or newer, and Node.js (React team only).

```
git clone https://github.com/chinaz4/OwareProject.git
cd OwareProject
python -m venv .venv
```

Activate the virtual environment:

- Windows PowerShell: `.venv\Scripts\Activate.ps1`
- Mac/Linux: `source .venv/bin/activate`

Then install the packages:

```
pip install -r requirements.txt
```

## Running things

These work once the owner has written that part. Run them from the main `OwareProject` folder.

| What | Command |
|---|---|
| Tests | `python -m pytest` |
| Terminal game | `python -m oware.cli.game_cli` |
| API | `fastapi dev oware/api/main.py` |
| React app | `cd frontend`, `npm install`, then `npm run dev` |

## Folder structure

```
OwareProject/
├── oware/                  All Python code
│   ├── core/               The game rules, and the only place rules live
│   │   ├── board.py        Board         Kelvin
│   │   ├── player.py       Player        Kelvin
│   │   └── game.py         Game          Kelvin
│   ├── ai/
│   │   ├── ai_player.py    AIPlayer      Blessing
│   │   ├── easy_ai.py      EasyAI        Leji
│   │   ├── medium_ai.py    MediumAI      Leji
│   │   └── hard_ai.py      HardAI        Blessing, Ciici
│   ├── api/
│   │   ├── main.py         Endpoints     Daniel
│   │   └── schemas.py      JSON models   Franca
│   └── cli/
│       └── game_cli.py     GameCLI       Ciici
├── tests/
│   ├── test_board.py                     Paddy
│   ├── test_game.py                      Paddy
│   ├── test_ai.py                        Leji
│   └── test_api.py                       Franca
├── frontend/               React app     Nathaniel, Kingsley
└── docs/                   Research and design, one file per topic
```

`frontend/` does not exist yet. Nathaniel creates it with Vite in the first React pull request.

## How the parts connect

```
React  -->  API  -->  Game  <--  CLI
                       ^
                       |
                    AI levels
```

The CLI, API and AI all use a `Game` object. None of them contain rules of their own.
