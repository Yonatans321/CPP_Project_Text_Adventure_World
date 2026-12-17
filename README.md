# Text Adventure World (C++)

A two-player cooperative maze and puzzle game that runs in the Windows console, written in C++ as part of a C++ programming course.
Both players share one keyboard and have to work together to get through three rooms before the 6-minute timer runs out.

## Features

- **Cooperative play:** two players move at the same time, each with their own keys, and have to team up to push obstacles and open the way.
- **Three rooms loaded from files:** each room is a plain-text `.screen` file with a small metadata section (doors, keys, riddles, dark rooms), so new levels can be added without touching the code.
- **Puzzle elements:** keys and doors, pushable obstacles, bombs that destroy walls, switches that open temporary walls, dark rooms that need a torch or a light switch, and C++ riddles the players must answer to pass.
- **Save and load:** the game can be paused and saved, and a saved game can be loaded again from the main menu.
- **Record and replay:** in record mode every key press is written to a steps file together with a results log (riddles solved, rooms entered, game end). Load mode replays the steps file automatically.
- **Automated replay test:** silent load mode replays a recorded game with no output and compares the outcome with the expected results file, printing `TEST PASSED` or `TEST FAILED`.
- **Optional colors:** colors can be switched on or off from the main menu.

## Controls

| Player 1 | Player 2 | Action |
|---|---|---|
| `W` | `I` | Up |
| `X` | `M` | Down |
| `A` | `J` | Left |
| `D` | `L` | Right |
| `S` | `K` | Stay |
| `E` | `O` | Use / drop item |

`ESC` pauses the game. From the pause screen, `S` saves and `H` returns to the main menu.

## Map legend

| Symbol | Meaning |
|---|---|
| `K` | Key, opens doors |
| `*` | Obstacle, push it together |
| `@` | Bomb, destroys obstacles and walls nearby |
| `!` | Torch, lights up dark rooms |
| `?` | Riddle, answer it to continue |
| `A` | Light switch for dark rooms |
| `\` `/` | Switch (off / on) |
| `s` | Temporary wall controlled by a switch |

## Design

The code is split into small classes, each with one job:

- `Game` runs the main loop, the menus and level changes. `SaveGame` and `LoadGame` inherit from it and override the loop for recording and replaying.
- `Screen` and `RoomMeta` load and hold a room and its metadata.
- `Player`, `Point` and `Direction` handle movement and collisions.
- `Key`, `Door`, `Bomb`, `Obstacle`, `Switch`, `Torch` and `Riddle` / `RiddleBank` model the items in the world.
- `Steps` and `Results` record and compare game sessions. `GameStateManager` takes snapshots for save and load.

## How to run

1. Open `C++ Project.sln` in Visual Studio on Windows and build it.
2. Run the program from the `C++ Project` folder, so it can find the `.screen` files and `Riddles.txt`.

```
"C++ Project.exe"                 # normal game with the main menu
"C++ Project.exe" -save           # play and record the steps
"C++ Project.exe" -load           # replay the recorded game on screen
"C++ Project.exe" -load -silent   # replay with no output and check it against the expected results
```

Example recordings of a win and two losses are in `C++ Project/REPLAY EXAMPLES`.

## Tech

C++20, Windows console API, Visual Studio.
