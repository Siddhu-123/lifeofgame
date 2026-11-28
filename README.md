<a id="readme-top"></a>

<div align="center">

<h1>Game of Life</h1>

<p><b>Conway's Game of Life in the browser, drawn with p5.js, where you paint live cells with the mouse.</b><br/>
A 48 × 24 wrapping grid runs the standard rules on a 1152 × 576 canvas.</p>

<p>
  <a href="https://siddhu-123.github.io/lifeofgame/gameoflife.html"><b>Live demo</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a>
</p>

<p>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/p5.js-ED225D?logo=p5.js&logoColor=white" alt="p5.js" />
  <img src="https://img.shields.io/badge/status-complete-brightgreen" alt="Status: complete" />
</p>

</div>

<p align="center"><img src="docs/screenshots/game-of-life.png" alt="Conway's Game of Life running on the wrapped grid" width="900" /></p>

## Highlights

- **Wrapping grid.** `countNeighbors()` uses modulo arithmetic on both axes, so gliders re-enter on the opposite edge.
- **Direct painting.** Mouse move and click handlers map `mouseX`/`mouseY` to a cell and set it to live or dead.
- **Standard rules in one step function.** `still()` builds the next generation from the current grid, then swaps it in.
- **No build step.** A single HTML file loads p5.js and the sketch from a CDN; open it directly in a browser.
- **Fixed cadence.** p5.js `draw()` renders the grid each frame and advances the simulation only while it is running (toggled with start/stop).

## Features

- **Grid and canvas.** 48 × 24 grid of 24 px cells on a 1152 × 576 canvas.
- **Start/stop.** The button toggles the simulation on and off.
- **Random and clear.** Reseed the grid with random cells, or empty it.
- **Add and remove.** Buttons switch mouse painting between setting and clearing cells.
- **Mouse painting.** Move or click over the canvas to paint cells.
- **Edge wrapping.** Neighbours wrap around the edges, so gliders re-enter on the opposite side.
- **Conway rules.** A dead cell with exactly 3 neighbours is born; a live cell with fewer than 2 or more than 3 neighbours dies.

## How it works

```mermaid
flowchart LR
  A["HTML buttons"] --> B["p5.js setup and draw"]
  B --> C["Grid of 48 by 24 cells"]
  A --> D["Mouse paint sets cell state"]
  C --> E["countNeighbors wraps edges"]
  E --> F["still applies Conway rules"]
  F --> C
```

`setup()` creates the canvas, seeds every cell with `floor(random(2))` and attaches mouse handlers. `draw()` paints live cells and, while the start/stop toggle is on, calls `still()` to compute the next generation. `countNeighbors()` wraps coordinates with modulo so patterns crossing an edge keep their neighbours. The random and clear buttons reseed or zero the grid directly.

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

<details>
<summary><b>Project structure</b></summary>

```
lifeofgame/
├── gameoflife.html   # page, buttons, CDN script tags
├── sketch.js         # grid, painting, Game of Life step
├── style.css         # layout, buttons, responsive tweaks
└── README.md
```

</details>

## Tech stack

| Layer | Technology |
|---|---|
| Simulation | JavaScript with p5.js 0.7.3 (canvas drawing, `mouseX`/`mouseY`, `floor(random(2))`) |
| Styling | Plain CSS with flexbox centring and media queries for short/narrow screens |
| Typography | Google Fonts (Roboto Mono) |

<p align="right"><a href="#readme-top">Back to top ↑</a></p>
