# CLAUDE.md

Guidance for Claude Code when working in this repository. The README explains the menus, the
command-line arguments and the results files.

## What this is

XAI 8-Puzzle 1.0, an interactive eight-puzzle solver written for a CIS 579 assignment. It
solves the puzzle with BFS, DFS, IDS, UCS, greedy best-first search (GBS) and A*, using the
misplaced-tiles or the Manhattan heuristic. It needs only Python 3 and its standard library.

## Commands

```bash
cd Code
python3 eightpuzzle.py        # interactive menu
python3 eightpuzzle.py --search "BFS/DFS/IDS/UCS/GBS/A*" \
  --initial '[[-,2,3],[1,4,5],[8,7,6]]' --goal '[[1,2,3],[8,-,4],[7,6,5]]' \
  --heuristic "misplaced/manhattan"
```

There are no automated tests and no CI. To check a change, run the second command, which
runs all six searches with both heuristics, and read the printed summaries.

## Where things are

- `Code/eightpuzzle.py`: the entry point. `Code/puzzle.py`: the board and its legal moves.
- `Code/SearchAlgorithms/`: one class in one file for each algorithm.
- `Code/search.py`: the functions that run a search, save its report and print the summary.

## Things to know before changing code

- **Keep the UC Berkeley notice.** `eightpuzzle.py`, `puzzle.py`, `search.py` and `util.py`
  begin with the license and attribution notice of the UC Berkeley Pacman AI projects. Keep it.
- **`Code/results/` is generated.** Every run overwrites the report of the same search there.
  `Code/.gitignore` ignores the folder. Do not commit it.
- **Beam search and the `other` heuristic are not implemented.** The program accepts both
  names, says so and skips them. The parser also accepts en-dash flags such as `–search`.

## Writing style

The classes and functions added to the starter code have a comment block above them: a line
`# <DKA - October 9th 2026>` with the name, then `# Description:`, `# Input:` and `# Output:`
lines. Commit subjects are in the imperative and sentence case, for example "Keep project
limited to Code and README".
