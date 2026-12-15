# Window Runner

**A puzzle game where the level is your desktop.** Every platform is its own real window on your screen. The little wizard walks on his own, and your job is to drag the windows around so he can cross from one to the next and reach the goal.

<!-- Gameplay GIF goes here: ![Window Runner gameplay](docs/gameplay.gif) -->

Built in C++ with [raylib](https://www.raylib.com/). Started as a project for NYU Tandon's CS 3113 game programming course.

## How to play

- The wizard starts in the **start** window and keeps walking in the direction he's facing.
- When he reaches the edge of a window, he steps into the next one, but only if a window is lined up there. If not, he waits at the edge.
- Drag the **bridge** windows by their blue bar to build him a path. Grey bars are locked in place.
- Bridges must be crossed **in order**. The **goal** window stays grey until the order is right, then shakes once to show it's unlocked.
- There's a short countdown at the start of each level so you can plan.

### Controls

| Input | Action |
|---|---|
| Left-click + drag a blue bar | Move a window |
| `Enter` | Start the game / retry after losing |
| `R` | Restart the level |
| `Esc` | Quit (closes every window) |

## Mechanics

The 10 levels introduce one idea at a time, then combine them in the final level.

- **Bridges:** movable windows you line up to make a path.
- **Wind plants:** flip zones that turn the wizard around.
- **Holes:** gaps in the floor. The wizard falls between windows until he lands inside one, so you can catch him with a window positioned below. If he falls off the bottom of the screen, you lose.
- **Slimes:** enemies that patrol a window. If one catches the wizard, the window shakes and you lose.

Each group of levels has its own music track.

## How it works

Each window is a separate copy of the game running as its own process (`raylib_app.exe goal`, `raylib_app.exe bridge0`, and so on). The windows don't share memory. They stay in sync through small text files:

- `window_<name>.txt`: where each window currently sits on the desktop
- `player.txt`: which window holds the wizard, plus his position, velocity, and direction
- `scene.txt`: which level everyone should be on
- `quit.txt`: tells every window to close

When the wizard walks off the edge of one window, that window converts his position to desktop coordinates and writes it to `player.txt`. The window he lands in reads it and takes over. The game uses a fixed 60 Hz timestep so movement stays consistent across windows.

## Building and running

**Windows only.** The menu opens the extra windows using the Windows `start` command.

1. Install [raylib](https://github.com/raysan5/raylib/wiki/Working-on-Windows) to `C:/raylib`.
2. From a MinGW / MSYS2 shell in this folder, run:

   ```sh
   make
   ```

3. Run `raylib_app.exe` from this folder (the game loads `assets/` and `shaders/` from the working directory), then press `Enter` on the menu.

## Project structure

```
main.cpp            Game loop, window dragging, scene switching, launching the other windows
CS3113/WindowLevel  Shared level logic: window syncing, wizard hand-off, falling, flip zones, slimes
CS3113/LevelA-J     The 10 level layouts
CS3113/Menu, WinScene, LoseScene
shaders/            Shader for greying out the locked goal window
assets/             Sprites and audio
```

## Credits

- **Art:** the wizard, slimes, plants, and mossy tileset are from [Mossy Cavern](https://maaot.itch.io/mossy-cavern) by **Maaot**.
- **Music and sound effects:** generated with code with help from Claude (Anthropic's AI assistant).

Code, level design, and game design by Jay Goyal.
