# Simon Game

A browser-based Simon memory game built with HTML, CSS, JavaScript, and jQuery.

## Overview

This project recreates the classic Simon game. The game plays a sequence of colored button flashes and sounds. The player must repeat the sequence in the same order to advance to the next level.

## Files

- `index.html` - game structure and layout
- `styles.css` - styling for the game board, buttons, and game state
- `game.js` - game logic, sequence generation, user input handling, and sound playback
- `sounds/` - audio files for each color button plus the wrong answer sound

## How to Play

1. Open `index.html` in a browser.
2. Press any key to start the game.
3. Watch the sequence of flashing buttons and listen to the sounds.
4. Click the buttons in the same order as the sequence.
5. If you match the sequence correctly, the game advances to the next level.
6. If you make a mistake, the game ends and you can press any key to restart.

## Features

- Randomized color sequence every level
- Button sound effects for each color
- Visual button animation when clicked
- Game over state with reset behavior

## Notes

- The game uses jQuery loaded from a CDN.
- For best results, run the game in a browser that supports HTML5 audio.

Enjoy playing the Simon Game!