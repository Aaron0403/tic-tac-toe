# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A standalone browser-based Tic Tac Toe game (`tictactoe.html`). No build system, dependencies, or package manager — everything is self-contained in a single HTML file with embedded CSS and JS.

## Running

Open `tictactoe.html` directly in a browser:

```
start tictactoe.html   # Windows
open tictactoe.html    # macOS
```

## Architecture

`tictactoe.html` is structured as:

- **CSS** (embedded `<style>`): Custom properties for the retro-futuristic neon theme, board/cell layout, SVG draw animations for X and O marks, win-pulse keyframes.
- **HTML**: Static shell — board cells are injected by JS on init.
- **JS** (embedded `<script>`): ~120 lines, no frameworks.
  - `init()` — resets state, re-renders board.
  - `handleClick()` — places mark, checks win/draw, updates turn.
  - `checkWin()` — compares board state against the 8 winning combos in `WINS`.
  - `makeMark(player)` — returns an SVG element with CSS-animated strokes.
  - Scores persist across rounds (stored in the `scores` object in memory).
