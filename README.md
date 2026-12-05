Ice-Sliding-Puzzle
==================

An ice sliding puzzle generator, solver, and player. Originally made in C.

HTML5 port
----------
`index.html` is a self-contained port of all three programs to plain JavaScript (no WebAssembly,
no dependencies). Open it in any modern browser:

* **Player**: play the built-in test mazes, open or paste a maze `.txt`, or play generated mazes.
  Use WASD, the arrow keys or swipes. R resets, U undoes, H shows the node map.
* **Solver**: the node map, solution steps, trap detection and net-jump difficulty, with the same
  console output as `iceslidesolver`. It also shows the shortest solution.
* **Generator**: the `genconfig.txt` parameters, run in a background Web Worker. You can download
  each maze as a `.txt` file and load or save `genconfig.txt`. A seed reproduces a run.

The original C sources and instructions are in `IceSlide/` (see `IceSlide/Manual.txt`).
