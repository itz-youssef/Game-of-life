# Conway’s Game of Life | Cellular Automaton

A C++ implementation of Conway’s cellular automaton, illustrating how simple neighborhood rules generate evolving grid patterns.

## What it implements

- Represent the universe as a grid of live and dead cells.
- Seed or manually activate cells, display the universe and reset it.
- Count adjacent live cells and calculate subsequent generations using survival, birth and death rules.
- Step through successive generations interactively.

## Source layout

- [`game of life.cpp`](game%20of%20life.cpp) — Universe class, grid state, cell updates and console interaction.

## Getting started

Requires a C++17-compatible compiler. From the repository root:

```bash
g++ -std=c++17 "game of life.cpp" -o life
./life
```

## Scope and limitations

The simulation uses a finite bounded grid and terminal output. This is an algorithmic simulation, not a graphical game engine.
