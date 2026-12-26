# Development guide

## Requirements

- Python 3.10 or newer is recommended because the source uses structural pattern matching (`match/case`).
- Pygame 2.5.2
- icecream 2.1.3

The pinned Python dependencies are listed in [requirements.txt](../requirements.txt).

## Setup

```bash
git clone https://github.com/TakSung/CatchMole.git
cd CatchMole
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Launch

Run the commands from the repository root. The game scripts load image assets by relative path, and the root directory currently contains the copies used by this launch convention.

```bash
# Player 1 version
python Game/Catch_Mole_P1.py

# Player 2 version
python Game/Catch_Mole_P2.py
```

The P1 version uses arrow keys to move and Space to attack. P2 uses WASD + Space for one player and the numeric keypad + Enter for the other. Refer to the root README for current scoring and gameplay notes.

## Tests

The project uses Python's `unittest` framework. From the repository root, run individual modules by their package paths, for example:

```bash
python -m unittest Tests.Domain.Entities.test_board
python -m unittest Tests.Domain.Entities.test_mole
python -m unittest Tests.Application.GameManage.test_player_cursor_control
python -m unittest Tests.Application.StateFilter.test_player_filter
python -m unittest Tests.Application.GameManage.test_game_manager_p2
python -m unittest Tests.Common.test_object_type
```

Some historical test files use capitalized names such as `TestBoard.py` and `TestMoleObserver.py`; invoke these explicitly if you want to include them. Default unittest discovery may not match every file because of the mixed naming convention.

## Development notes

- Keep test and GUI experiment scripts separate from the P1/P2 game entry points.
- Do not run GUI scripts in a headless environment unless a display backend is configured.
- The project currently has no `pyproject.toml`, lock file, linter configuration, or CI workflow in the repository tree. Do not assume pytest, Ruff, or automated CI is configured.
- Keep dependency changes synchronized with `requirements.txt`.
- Never commit local virtual environments, cache files, credentials, or personal configuration.

## Further reading

- [Architecture overview](./ARCHITECTURE.md)
- [Documentation index](./README.md)
- [Original game ideas](./idea.md)
- [Original meeting notes](./회의록/230921.md)
