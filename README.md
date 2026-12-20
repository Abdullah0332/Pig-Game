# Pig-Game

A two-player dice game for the browser, written in plain HTML, CSS and JavaScript.

## Rules

- Players take turns. On a turn, a player rolls the die as often as they like, and each roll is added to the current score.
- Rolling a 1 loses the current score and ends the turn.
- Rolling two sixes in a row sets the player's total score to 0 and ends the turn.
- "Hold" adds the current score to the total and passes the turn.
- The first player to reach the final score wins. The final score can be typed into the "Final Score" field and is 10 if the field is empty.
- "New game" resets the scores.

## Project structure

- `index.html`: page markup
- `style.css`: styles
- `script.js`: game logic
- `dice-1.png` to `dice-6.png`: die faces
- `pig-game-flowchart.png`: flowchart of the basic game

## Getting started

Open `index.html` in a browser. There is nothing to install or build.

## Status and limitations

- Learning project from 2020.
- The flowchart shows a winning score of 100 and does not include the rule for two sixes. The code uses the rules above.
- Both players share one browser window.
