# Tic Tac Toe Pro

## Overview
Vanilla JS single-page PWA. No frameworks, no build tools. Serve `index.html` with any static server.

## File structure
- `index.html` — app shell with inline SVG icons, modal, scoreboard
- `script.js` — all application logic (~780 lines)
- `style.css` — all styles, dark/light themes, responsive, confetti animation
- `sw.js` — service worker for offline support (cache-first shell, versioned cache name)
- `manifest.json` — PWA manifest
- `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — app icons

## Architecture
- **Pure functions** (`script.js:25-290`): game state logic, AI (minimax with alpha-beta pruning), preferences, board evaluation
- **TicTacToeController class** (`script.js:308-755`): DOM queries, event listeners, rendering, sound synthesis
- State is an immutable plain object passed between pure functions; the controller replaces `this.state` on each transition
- `playMove()` returns the same object reference on invalid moves; controller checks `nextState === previousState` to bail out
- `gameToken` (incremented on reset/mode switch) cancels stale AI `setTimeout` callbacks
- No comments in code

## Conventions
- `EMPTY_BOARD` / `WINNING_CONDITIONS` as `Object.freeze()` constants
- SVG markup in template literals assigned to `MARKUP` / `SOUND_ICONS` objects
- `localStorage` persistence via `loadPreferences` / `savePreferences`
- `render()` dispatches to all sub-renderers (`renderCells`, `renderStatus`, etc.) unconditionally
- Sound via Web Audio API oscillators (no audio files); AudioContext recreated if `closed`
- Theme defaults to system `prefers-color-scheme` on first visit
- Hint button uses amber (`--hint`), not green
- Reset scores requires `window.confirm()`
- SW cache name includes version number (`CACHE_VERSION`); increment on deploy

## Commands
- None (no build, test, or lint tooling)
