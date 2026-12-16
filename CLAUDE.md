# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

This is a single-file browser tactics game: **`index.html`** — no build step, no dependencies, no package manager.

## Running the Game

Open `index.html` directly in a browser. For local development with hot-reload, a simple file server avoids any CORS edge-cases:

```powershell
# Python (if installed)
python -m http.server 8080

# Node (if installed)
npx serve .
```

Then navigate to `http://localhost:8080`.

## Architecture

Everything lives in one `index.html`. The `<script>` block is divided into 15 labelled sections (comments mark each boundary):

| Section | Responsibility |
|---|---|
| 1 Constants & Config | Tile types, vision range, AP costs, canvas dimensions |
| 2 Weapon & Unit Definitions | Stat tables for all weapons and unit templates |
| 3 Mission Definitions | Map string arrays and unit placement for missions 1–2 |
| 4 Game State | Single `game` object holding all mutable state |
| 5 Map Utilities | Tile lookup, door toggle, cover bonus |
| 6 LOS & FOW | `hasLOS()` (Bresenham), `recomputeFOW()` |
| 7 Pathfinding | BFS move-range (`getReachable`), A\* for AI (`astarPath`) |
| 8 Combat & Morale | `resolveShot()`, `killUnit()`, morale modifiers |
| 9 AI System | `aiDoTurn()` state machine: PATROL → ALERT → COMBAT |
| 10 Animation | Queue-based: MOVE_UNIT, MUZZLE_FLASH, EXPLOSION, ALERT_FLASH |
| 11 Rendering | Full canvas render pipeline called every frame |
| 12 Equipment Screen | Pre-mission shop; click regions stored in `equipButtons[]` |
| 13 Input Handlers | `onCanvasClick`, `onRightClick`, `onMouseMove` |
| 14 Turn Management | `endPlayerTurn()`, `endEnemyTurn()`, `checkWinLose()` |
| 15 Game Loop & Init | `requestAnimationFrame` loop, `init()` entry point |

## Key Design Constraints

- **Canvas is 1200×700 px.** Map area starts at `MAP_OFFSET_X=200, MAP_OFFSET_Y=40`; tiles are 32×32 px; map is 24×18 tiles.
- **Fog of war** (`fow[y][x]` ∈ 0/1/2) is recomputed every time a player unit moves and at turn start. Do not skip this or enemies become visible through walls.
- **Animation queue gates AI.** The enemy phase only advances one step per frame *when `animations.length === 0`*. Never call AI logic while animations are running.
- **No globals beyond `game` and canvas context.** All state threads through the `game` object.
- Maps are encoded as 24-character string arrays (one string per row). Character legend: `.`=floor `W`=wall `C`=low cover `H`=high cover `D`=door `O`=objective `T`=terminal.
