# Sky Rickshaw Run — Flight Game

Fly a winged rickshaw-plane over Dhaka at sunset. Collect coins and stars, build combos, grab a star for a shield, and dodge storm clouds and birds as speed and level rise.

Built for the make.fun bounty "Make the best flight game" (https://make.fun/bounty/best-flight-game-20261219-1200).

## Play
```sh
node serve.ts   # then open the printed address
```
Or open `game/index.html` in a browser. Static, no network requests, no build step; all art is drawn in code on canvas.

## Controls
- Arrow keys / WASD to steer, Space to boost
- Touch or mouse drag to fly
- Pause button, Start/Restart, persistent best score

## Features
- Coins with combo scoring, stars grant a shield (and bonus life every 10 coins)
- Storm clouds and birds cost a life; brief invulnerability after a hit
- Rising levels and speed, parallax skyline, clouds and trees
- HUD: score, coins, lives, level, best

## Layout
- `game/index.html` — complete game
- `main.ts` — entry program copying `game/` + `screenshots/` to `/output` and writing `dossier.json`
- `vendor/makefun-game.ts` — make.fun kit library, copied unchanged
- `screenshots/` — gameplay screenshots
- `serve.ts` — local static server

## Hand-in check
```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
