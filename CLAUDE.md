# CLAUDE.md - Frenchdle

## Project Overview

Frenchdle is a French-language Wordle clone — a daily 5-letter word guessing game with French cultural theming (tricolor colors, AZERTY keyboard, French background music). Players get 6 attempts to guess the daily word.

## Tech Stack

- **Vanilla HTML/CSS/JavaScript** — no frameworks, no dependencies, no build tools
- Single-file application: `frenchdle_with_music.html` (all HTML, CSS, and JS in one file)
- Browser localStorage for persistence
- HTML5 Audio for background music

## Repository Structure

```
frenchdle/
├── frenchdle_with_music.html          # The entire application (HTML + CSS + JS)
├── Frances Most Stereotypical Music.mp3  # Background music audio file
└── frenchdle.zip                      # Distribution archive
```

## How to Run

Open `frenchdle_with_music.html` in a modern web browser. No server, build step, or install required. The MP3 file must be in the same directory for music to work.

## Build / Test / Lint

There are **no build, test, or lint commands**. This is a zero-config vanilla project with no `package.json` or tooling.

## Code Architecture

All code lives in a single `<script>` block inside `frenchdle_with_music.html`.

### Key Constants

- `WORDS` — Array of 64 French 5-letter words (the word list)
- `MAX_GUESSES = 6` — Attempts per day
- `WORD_LENGTH = 5` — Letters per word
- Daily word selection: `WORDS[daysSince2024Jan01 % WORDS.length]`

### Key Functions

| Function | Purpose |
|---|---|
| `getTodaysWord()` | Picks today's word based on date index |
| `initBoard()` / `initKeyboard()` | Creates 6x5 grid and AZERTY keyboard |
| `handleKey(key)` | Processes all keyboard input |
| `submitGuess()` | Validates guess, runs Wordle comparison algorithm, animates reveal |
| `saveGameState(won)` | Persists state to localStorage |
| `checkIfAlreadyPlayed()` | Restores game if already played today |
| `generateShareText()` | Creates emoji grid for sharing results |
| `shareResults()` | Shares via Web Share API with clipboard fallbacks |
| `updateStats(won)` | Updates lifetime statistics |
| `toggleMute()` | Mutes/unmutes background music |

### localStorage Keys

| Key | Value |
|---|---|
| `frenchdle_lastPlayed` | ISO date string (YYYY-MM-DD) |
| `frenchdle_stats` | JSON object: gamesPlayed, gamesWon, currentStreak, maxStreak |
| `frenchdle_todayState` | JSON object: currentRow, gameOver, won, guesses array |

## Code Conventions

- **camelCase** for variables and functions
- **UPPER_CASE** for constants
- Event-driven architecture with `addEventListener`
- Progressive enhancement for sharing (Web Share API -> Clipboard API -> execCommand fallback)
- French flag color theme: blue `#002654`, white, red `#ED2939`
- CSS animations for tile pop, flip reveal, and message fade-in

## Editing Guidelines

- All changes go in the single HTML file — there is no module system
- The word list (`WORDS` array) must contain only valid 5-letter French words
- The audio `src` attribute must match the MP3 filename exactly (including spaces)
- Test changes by opening the HTML file in a browser — there is no automated test suite
