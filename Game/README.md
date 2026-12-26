# Game directory guide

## Main game entry points

| File | Role |
| --- | --- |
| [Catch_Mole_P1.py](./Catch_Mole_P1.py) | Single-player variant |
| [Catch_Mole_P2.py](./Catch_Mole_P2.py) | Two-player competitive variant |
| [RoomManager.py](./RoomManager.py) | Tracks visible board cells and cursor changes |

Run the main scripts from the repository root as described in the [development guide](../docs/DEVELOPMENT_GUIDE.md). They currently load image files by relative paths, so running them with `Game/` as the working directory may not resolve the same assets.

## Prototypes and experiments

- `random_test.py`: console-based board/object experiment.
- `random_test_v2.py`: early Pygame board experiment.
- `random_test_v3.py`: cursor/board rendering experiment.
- `test_gui/`: GUI experiments and their supporting image copies; see [test_gui/Link.md](./test_gui/Link.md).

These scripts are preserved for historical reference. They may contain infinite loops, background threads, early APIs, or launch assumptions and should not be treated as production-ready test commands.

## Assets

The root directory, `Game/`, and `Game/test_gui/` contain image files with matching blob hashes. They were not removed in this cleanup because the scripts use relative asset paths from different working directories. Consolidate them only together with a tested asset-path migration.
