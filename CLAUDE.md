# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No dependencies, no `package.json`, no build, lint, or test tooling. The README is in Spanish; UI strings (e.g. "PAUSA", "Reiniciar") are too.

## Running

Open `index.html` directly, or serve statically (e.g. `python -m http.server 8000`) and visit `http://localhost:8000`. There are no tests; verify changes by playing in the browser.

## Architecture

Three files: `index.html` (DOM + canvases), `style.css`, and `game.js` (all logic, a single global-scope script loaded with `'use strict'`).

- **Hard-coded DOM coupling**: `game.js` looks up elements by id at load (`board`, `next-canvas`, `score`, `lines`, `level`, `overlay`, `overlay-title`, `overlay-score`, `restart-btn`). Renaming ids in `index.html` breaks the game.
- **Canvas size is not derived from constants**: the `#board` canvas is `300×600` in `index.html` and must equal `COLS*BLOCK × ROWS*BLOCK` if those constants in `game.js` change. The next-piece canvas is `120×120` and `drawNext` assumes a 4×4 cell area at 30px.
- **State** lives in module-level `let` variables assigned in `init()` (which also serves as restart). The board is a `ROWS×COLS` matrix of `0` or a piece-type index 1–7; that index is shared by `PIECES` and `COLORS`, so adding/reordering a piece requires editing both arrays in the same order.
- **Game flow**: `loop` (requestAnimationFrame) accumulates `dropAccum` against `dropInterval`; gravity, `softDrop`, and `hardDrop` all end in `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. `spawn()` calls `endGame()` if the new piece collides immediately. Pause/game over cancel the animation frame; `togglePause` restarts `loop` manually.
- **Rotation** uses `rotateCW` plus horizontal-only kicks `[0,-1,1,-2,2]` (no SRS tables; O piece rotation is a harmless no-op).
- **Scoring/speed**: `LINE_SCORES[cleared] * level`; level = `floor(lines/10)+1`; `dropInterval = max(100, 1000 - (level-1)*90)`. Soft drop gives 1 pt/row, hard drop 2 pt/row.
- Piece selection is purely `Math.random()` (no 7-bag).
