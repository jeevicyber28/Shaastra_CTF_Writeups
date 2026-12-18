# #03 [MISC] Maze_puzzle

- **Points:** 55 | **Solves:** 340
- **Target / Artifact:** `nc 34.100.195.217 5002`
- **Flag:** `Shaastra{y0u_3sc4p3d_th3_gl4d3_n0w_run_m4z3_runn3r}`

![Challenge Card](../../assets/03-maze-puzzle-card.png)

### 1. Understanding the Labyrinth Mechanics
Connecting to `nc 34.100.195.217 5002` drops into a dark grid without a binary or map. Each move (`w`, `s`, `a`, `d`) returns a step result, a blocked wall, or a fatal trap that disconnects immediately.

### 2. Automated Persistent DFS Solver
Because the maze layout stays fixed across reconnects, a Python DFS solver records `safe_cells`, `walls`, `traps`, and the current path from `(0, 0)`:
- Explore unvisited neighbors in a fixed order and record valid transitions.
- If a trap terminates the socket, mark that coordinate in `traps`, reconnect, replay the known safe path back to the frontier, and continue.
- Backtrack with inverse moves (`w <-> s`, `a <-> d`) when no unexplored safe neighbor remains.

### 3. Path Notes & Outcome
Heading east from start opens into a south corridor along `x = 2` and a west branch at `(2, 6)` while avoiding traps such as `(0, 2)`, `(0, 3)`, and `(4, 6)` until reaching the exit and printing the flag.

### Terminal Walkthrough Screenshot

![Terminal Walkthrough](../../assets/03-maze-puzzle-walkthrough-1.png)
