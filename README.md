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

**Several ice blocks:** a maze can contain ice blocks `A`, `B`, `C`… with goals `a`, `b`, `c`….
You slide one block at a time (tap, click or start a swipe on a block to choose it). Blocks stop
against rocks, edges and each other, and slide straight over goals. You win when every block rests
on its own goal. A `*` goal is unindexed: blocks without a lettered goal can finish on any `*` goal, in
any order (for example `A B C` with three `*` goals; lettered and `*` goals can be mixed). The solver searches all combinations of block positions, and the generator makes
these mazes when `blocks` is 2–4 (`anygoals = 1` for `*` goals). One-block mazes keep the original rules and file format.

**Push rule (optional):** with the *Push rule* toggle in the Player or Solver, or `pushrule = 1` in the
generator, a block can only be pushed in a direction if the cell behind it is blank or a goal (not a
rock, the edge or another block). Built-in mazes set the rule themselves, and generated mazes
remember it.

The original C sources and instructions are in `IceSlide/` (see `IceSlide/Manual.txt`).
