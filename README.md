# TabuLab

An interactive board for exploring math olympiad configurations with colored pieces, cell annotations and undo.

## What works

Create a board with chosen rows and columns, drag across cells to form a piece, choose its color, and use Shift-click to type into a cell. Ctrl+Z removes the last piece. The interaction and piece state are implemented in [script.js](script.js), using ordinary DOM elements.

## Try locally

Open `index.html` in a browser. No install or build is required.

Reproduce: create a 6 × 6 board, drag a piece across three cells, add a letter with Shift-click, and undo the last piece. This is a manual exploration tool, not a solver or proof checker.

Saving boards, freehand drawing and automatic colorings are not implemented. There is no automated test suite.
