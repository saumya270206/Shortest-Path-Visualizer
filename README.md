# Pathfinding Visualizer

An interactive, browser-based tool for visualizing classic pathfinding algorithms on a grid. Draw walls, drag start/end points, generate mazes, and watch algorithms explore the grid in real time.

## Demo

Open `index.html` directly in any modern browser — no build step, no dependencies.

## Features

- **5 pathfinding algorithms** — BFS, DFS, Dijkstra's, Greedy Best-First Search, A*
- **Interactive grid** — click or drag to draw/erase walls; drag the source and target nodes anywhere on the board
- **Maze generation** — recursive division algorithm that builds a solvable maze instantly
- **Animated visualization** — visited cells and the final path are highlighted with a stepped animation
- **Configurable speed** — slow / normal / fast animation modes
- **Configurable cell size** — 14 px to 26 px grid resolution
- **Clear controls** — clear just the path, or reset the entire board

## Getting Started

```bash
git clone https://github.com/<your-username>/Path-Visualizer.git
cd Path-Visualizer
# Open in browser
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

No npm install, no bundler. The project is plain HTML + CSS + vanilla JS (ES modules).

## Usage

| Action | How |
|---|---|
| Draw walls | Click or click-drag on empty cells |
| Erase a wall | Click on a wall cell |
| Move source / target | Drag the colored nodes |
| Run algorithm | Click **Visualize** (top bar) |
| Change algorithm | Algorithms menu → pick one |
| Generate maze | Click **generate maze** |
| Clear path only | Click **clear path** |
| Reset board | Click **clear board** |
| Change cell size | Pixel menu → pick size |
| Change speed | Speed menu → slow / normal / fast |

## Algorithms

| Algorithm | Guarantees shortest path | Strategy |
|---|---|---|
| BFS | Yes (unweighted) | Explores level by level |
| Dijkstra's | Yes (weighted) | Priority queue on cumulative cost |
| A* | Yes | Dijkstra's + Manhattan distance heuristic |
| Greedy Best-First | No | Heuristic only — fast but not optimal |
| DFS | No | Recursive depth-first exploration |

All edges have uniform weight (1), so BFS and Dijkstra's produce the same shortest path on this grid.

## Project Structure

```
Path-Visualizer/
├── index.html          # App shell and nav markup
├── app.js              # All logic: board, interaction, algorithms, animation
├── css/
│   ├── main.css        # Layout and component styles
│   └── utility.css     # Utility / helper classes
└── assets/
    ├── icon/           # SVG icons (source, target, flask, etc.)
    └── tutorial/       # Tutorial images and GIFs
```

## Browser Support

Works in any browser that supports ES Modules and the Pointer Events API (all modern browsers).

## License

MIT
