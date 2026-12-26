# Architecture overview

## Project shape

CatchMole is a Python project using Pygame for its desktop game interface. The code is separated into domain objects, application coordination, shared enums/state, and game presentation/entry points.

```text
Application/
├── GameManage/       # Player actors and one-board game coordination
├── KeyAction/        # Direction-key action objects
├── PlayerAcion/      # Cursor action objects (legacy package spelling)
└── StateFilter/      # Converts caught objects into player buffs/debuffs
Common/               # Object types, object states, and player states
Domain/
├── Entities/         # MoleBoard, cursor, score/player managers, object factory
├── Entities/RaiseObject/ # Mole, bomb, hacker, gold mole, red bomb
└── Interfaces/       # Board, observer, action, and raised-object contracts
Game/
├── Catch_Mole_P1.py # Single-player game entry point
├── Catch_Mole_P2.py # Two-player game entry point
├── RoomManager.py   # Pygame board/presentation state
└── test_gui/ and random_test*.py # GUI prototypes and experiments
Tests/                # unittest test modules
docs/                 # Design notes, meeting notes, and technical guides
```

## Runtime responsibilities

- `Domain/Entities/MoleBoard.py` owns the board and delegates cell objects to `RaiseHole`.
- `Domain/Entities/ObjFactory.py` creates the concrete raised objects for an `ObjectType`.
- `Application/GameManage/PlayerActor.py` manages a player's cursor and attacks the board.
- `Application/StateFilter/ObjectPlayerLinker.py` propagates caught-object effects to player state observers.
- `Game/RoomManager.py` tracks changed cells and cursor positions for rendering.
- `Game/Catch_Mole_P1.py` and `Game/Catch_Mole_P2.py` assemble the game loop, Pygame rendering, score rules, and timed object spawning.

## Known implementation caveats

These observations come from reading the current source; this documentation-only cleanup does not fix runtime behavior.

1. **Pygame initialization and asset paths:** both main game scripts load images using relative paths such as `mole.png`. The root-level image files therefore appear to be part of the current launch convention. Running from a different working directory may fail to find assets.
2. **Duplicate image assets:** several identical image blobs exist at the repository root, under `Game/`, and under `Game/test_gui/`. They were retained because current scripts use different relative paths and deleting a copy without changing all callers could break launch behavior.
3. **P1/P2 differences:** the two entry points contain separate board dimensions, score values, key bindings, and end conditions. Do not merge them without a behavior comparison and tests.
4. **Concurrent timers/spawning:** the game scripts start background threads for spawning and timing. The P1/P2 loops also start additional spawning threads in their outer loops. Thread lifecycle, duplicate spawners, and shutdown behavior deserve a dedicated code change with regression tests.
5. **Debuff timer overlap:** `ObjectPlayerLinker.run_timer` starts a new thread per timed state and unconditionally resets players to normal after the delay. Overlapping hacker effects can therefore reset state earlier than intended; the root README already records a related gameplay bug.
6. **Legacy naming:** `Application/PlayerAcion/` is misspelled but is imported by existing code. Renaming it requires updating every import and should be done as a separate, tested change.
7. **Test coverage and naming:** the `Tests/` tree mixes `test_*.py` and `Test*.py` names. Default unittest discovery patterns may not include every test module; see [the test guide](../Tests/README.md).

## Change boundaries

- Keep domain rules independent of Pygame rendering where practical.
- Keep the existing import paths stable unless a complete import migration is included.
- Treat `Catch_Mole_P1.py` and `Catch_Mole_P2.py` as separate runnable variants until shared behavior is covered by tests.
- Avoid moving image assets or experimental scripts until all working-directory assumptions and references have been verified.
