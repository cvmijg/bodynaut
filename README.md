# Bodynaut

Fly a shrinking ship through a whole living human body, from the skin down to a single atom. It runs in the browser, with nothing to install.

**[Play Bodynaut](https://cvmijg.github.io/bodynaut/)**

[![Bodynaut](cover.jpg)](https://cvmijg.github.io/bodynaut/)

## What you can do

- Click anywhere on the body, and the ship goes in right there.
- Fly freely between the organs, or ride the blood from one organ to the next.
- Play 20 biology missions with stars: race to the egg, lock onto viruses, build insulin, restart a heart.
- Shrink from organs to cells, DNA, molecules and atoms.

## Controls

| Action | Keyboard and mouse | Gamepad |
|---|---|---|
| Fly | W A S D, E and Q for up and down | Left stick, triggers |
| Turn the ship | Drag, or arrow keys | Right stick |
| Faster | Shift | RB |
| Choose a place, or fire | Click, or Space in a mission | A in a mission |
| Go one step deeper | X (back: Z) | Y |
| Body map | 0 | View |
| Missions | 9 | |
| Ship size | [ and ] | D-pad left and right |
| Pause | Esc | Menu |

Touch works too: the left thumb flies, the right thumb turns. The **?** button in the game shows everything.

## Requirements

A recent browser with WebGL 2. The first start downloads about 25 MB.

## How it is made

Plain JavaScript and WebGL 2, without a game engine. This repository holds the finished build that GitHub Pages serves:

| File | Content |
|---|---|
| `index.html` | Page and interface |
| `game.js` | The game |
| `body-1.bin` to `body-3.bin` | The anatomy models, split into three parts |

To run a copy on your own computer, start any static web server in this folder, for example `npx serve`.

## Accuracy

This is a teaching model, not a scan and not medical advice. Numbers marked "(model)" in the game are simplified.

## Credits

- Human bodies: shaped from the [MakeHuman](https://github.com/makehumancommunity/makehuman) base mesh (CC0)
- Pepsin molecule: Protein Data Bank, entry [1PSO](https://www.rcsb.org/structure/1PSO)
- Made by [Shivam Singh](https://github.com/cvmijg) with Claude
