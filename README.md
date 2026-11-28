# Game of Life

> Conway's Game of Life in the browser, drawn with p5.js, where you paint live cells with the mouse.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![p5.js](https://img.shields.io/badge/p5.js-ED225D?logo=p5.js&logoColor=white)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

## At a glance
| | |
|---|---|
| **What** | Interactive Conway's Game of Life on a wrapping grid |
| **Stack** | p5.js 0.7.3, HTML, CSS |
| **Status** | Complete (small demo) |
| **Run it** | open `gameoflife.html` |

Live version: https://siddhu-123.github.io/lifeofgame/gameoflife.html

## Features
- 48 × 24 grid of 24 px cells on a 1152 × 576 canvas.
- Start/stop button toggles the simulation on and off.
- Random button reseeds the grid with random cells.
- Clear button empties the grid.
- Add and remove buttons switch mouse painting between setting and clearing cells.
- Mouse move and click paint cells onto the canvas.
- Neighbours wrap around the edges, so gliders re-enter on the opposite side.
- Standard rules: a dead cell with exactly 3 neighbours is born; a live cell with fewer than 2 or more than 3 neighbours dies.

## Progress
| Area / Feature | Status | Notes |
|---|---|---|
| Grid, rendering and rules | ✅ Done | `sketch.js` |
| Start/stop, random, clear controls | ✅ Done | `gameoflife.html` buttons |
| Mouse painting (add / remove) | ✅ Done | toggles between `l = 1` and `l = 0` |
| Speed / resolution controls | ⏳ Planned | `resolution` is a constant; no UI for it |

## Quick start
1. Open `gameoflife.html` in a browser — no build or install step.
2. Click **add**, then move the mouse over the grid to draw cells.
3. Click **start/stop** to run or pause the simulation.
4. Use **random** for a new seed, or **clear** to start empty.

p5.js and the Roboto Mono font load from CDNs, so the first load needs a network connection.

## Project structure
```
lifeofgame/
├── gameoflife.html   # page, buttons, CDN script tags
├── sketch.js         # grid, painting, Game of Life step
├── style.css         # layout, buttons, responsive tweaks
└── README.md
```

## Tech stack
- JavaScript with p5.js 0.7.3 (canvas drawing, `mouseX`/`mouseY`, `floor(random(2))`)
- Plain CSS with flexbox centring and media queries for short/narrow screens
- Google Fonts (Roboto Mono)
