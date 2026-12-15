# Lantern Lane — Spot the Difference

[![make.fun competition](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![live rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/rezerezerezere/lantern-lane/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard)
[![live reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/rezerezerezere/lantern-lane/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)

A complete spot-the-difference game in one offline HTML file. Six lantern-lit
scenes, 39 sneaky changes, one timer ticking down. Every picture is drawn by
the game's own code from a fixed seed, so the two panels are identical except
for the differences that were designed in.

Entered in the make.fun spot-the-difference bounty
(best-spot-the-difference-game-20261215-0400).

## Scenes

1. Lantern Lane Market — 5 differences, 4:00
2. Rocket Workshop — 6 differences, 4:00
3. Harbor at Dawn — 6 differences, 3:30
4. Garden Fair — 7 differences, 3:30
5. Snow Village — 7 differences, 3:00
6. Desert Oasis — 8 differences, 3:00

Differences come in four kinds: an object vanishes, changes colour, moves, or
grows. They are spread across the width of the scene so no corner is safe.

## How to play

Open `game/index.html` in a desktop browser. No network, no assets, no build.

- Click a difference in either picture. A green ring marks it on both panels
  and the counter drops. Each find is worth 200 points.
- A wrong click costs 50 points and 5 seconds, and shakes the scene.
- You have 3 hints per scene. A hint rings one remaining difference for a
  moment and costs 100 points.
- Finish before the timer runs out for a time bonus of 5 points per second
  left. Run out of time and the lanterns dim — press R to retry.

## Controls

| Input | Action |
|---|---|
| Click | Mark a difference in either picture |
| Arrow keys | Move the crosshair |
| Tab | Move the crosshair to the other picture |
| Enter / Space | Mark at the crosshair |
| H | Hint |
| N | Next scene after winning |
| R | Restart scene |
| 1–6 | Jump to a scene |

Sound is procedural WebAudio: a two-note chime for a find, a low buzz for a
miss, a small fanfare for clearing a scene. No audio files.

## Screenshots

`screenshots/1-market.jpg` (market, 2 found, 3 left), `2-harbor.jpg` (harbor
at dawn mid-game), `3-snow.jpg` (snow village), `4-win.jpg` (level complete).
Demo scenes render from the real game code via `?demo=1&level=N&found=K`.

## Build / dossier

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) validates the game is offline,
copies `game/` and `screenshots/` to the output folder, and writes
`dossier.json` with the vendored make.fun library in `vendor/`.

## License

MIT. See `LICENSE`.
