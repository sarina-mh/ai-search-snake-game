# AI Search Snake Game: Portals Edition

Uninformed and informed search algorithms (BFS, DFS, IDS, A*, Weighted A*) implemented from scratch to autonomously solve a grid-based Snake game with teleport portals, played out through a live browser GUI.

## Overview

This project models Snake, extended with wraparound movement and paired teleport portals, as a search problem over game states, then compares how five classic search strategies perform at finding a path that collects every apple on the board. It was built for an Artificial Intelligence course assignment on search algorithms.

Each state tracks the snake's body, the remaining apples, and the path taken to reach it. A move expands the state by simulating the next head position (including toroidal wraparound and portal teleportation) and checking for wall or self-collisions. On top of that graph, the project implements:

- **BFS** and **DFS** (iterative, with explicit frontier/explored sets)
- **IDS** (iterative deepening, built on a dedicated depth-limited search rather than reusing DFS, since DLS needs different pruning)
- **A\*** and **Weighted A\*** using three custom heuristics (`toroidal_mst`, `portal_mst`, `head_mst`) that combine toroidal distance to the nearest apple with a minimum-spanning-tree estimate (via Prim's algorithm) over the remaining apples, one of which also accounts for portal shortcuts

The write-up in the notebook also works through the state design rationale, admissibility vs. consistency for tree vs. graph search, and a comparison table of optimality/completeness/time/memory across all five algorithms.

## Demo

The solver's output plays back move-by-move in a browser UI (served locally over WebSockets), with a control panel to pick the map, algorithm, and heuristic.

<p align="center">
  <img src="assets/demo_gameplay.png" width="45%" alt="Snake game board with portals mid-run">
  <img src="assets/demo_ai_solver.png" width="45%" alt="AI solver control panel with algorithm and heuristic selection">
</p>

## Features

- 10 hand-designed maps of varying size and difficulty, some with portal pairs
- Toroidal (wraparound) movement plus teleport portals folded directly into state transitions and the heuristic
- Five interchangeable search strategies behind one solver interface
- Live visualization: watch each algorithm's solution play out on the board, with execution time and nodes-visited reported per run
- Runs directly inside Jupyter and opens the GUI in your browser via a local WebSocket server

## Tech Stack

- Python (search algorithms, game engine, WebSocket server)
- `websockets` for the Python ↔ browser bridge
- HTML/CSS/JS for the GUI (`index.html`)
- Jupyter Notebook

## Setup

```bash
git clone https://github.com/sarina-mh/ai-search-snake-game.git
cd ai-search-snake-game
pip install -r requirements.txt
```

## Usage

1. Launch Jupyter and open `snake_search_algorithms.ipynb`:
   ```bash
   jupyter notebook snake_search_algorithms.ipynb
   ```
2. Run all cells in order. The final cell starts a local WebSocket server and opens `index.html` in your browser.
3. In the browser UI, pick a map, an algorithm (BFS / DFS / IDS / A* / Weighted A*), and, for A* variants, a heuristic and weight.
4. Watch the snake execute the returned solution, and compare execution time / nodes visited across algorithms and maps.

## Project Structure

```
ai-search-snake-game/
├── README.md
├── LICENSE
├── requirements.txt
├── snake_search_algorithms.ipynb   # state design, algorithms, heuristics, write-up
├── game.py                         # Map/Snake/Game engine (parsing, moves, collisions)
├── index.html                      # browser GUI
├── fonts/                          # GUI typeface
├── maps/                           # map01.txt – map10.txt board layouts
└── assets/                         # README screenshots
```

## Results & Findings

- BFS and IDS are guaranteed optimal but expand far more nodes than A* on larger maps, since they ignore the remaining-apple distance entirely.
- DFS is fast but not optimal and can miss the goal entirely within the time limit on maps with large open regions.
- The toroidal MST heuristic is not admissible in general (finishing one apple can "pay off" the distance to another). In practice it sharply cuts nodes visited for A* at a small, bounded cost to optimality, a tradeoff made explicit by comparing plain A* against Weighted A* across maps.
- Portal-aware distance (checking whether routing through a portal pair shortens the estimate) mattered most on maps where portals sit between the snake and clustered apples.

## Author

Sarina Mahmoudi. [github.com/sarina-mh](https://github.com/sarina-mh)

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
