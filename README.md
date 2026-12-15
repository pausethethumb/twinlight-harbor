# Twinlight Harbor — Spot the Difference

One harbor, two pictures. The Original and its sneaky Twin sit side by side;
click either picture where they disagree. Found differences get a green marker
ring on **both** pictures, and the "Still hiding" counter always shows how
many remain.

![make.fun competition](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)
![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/pausethethumb/twinlight-harbor/rank.svg)
![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/pausethethumb/twinlight-harbor/reward.svg)

Entered in the make.fun competition
[Make the best spot the difference game](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400).

## How to play

- **5 harbor hours**: Dawn, Morning, Golden hour, Dusk, Starlight — the same
  harbor village re-lit through the day, with 5 to 9 differences per level.
- **Scoring**: +1,000 per find; a miss costs 150 points and +5 seconds;
  finishing fast earns a time bonus; 1–3 stars per level.
- **Hints**: 3 per level, −200 points, a pulsing golden ring on both pictures.
- **Timer, pause, restart**, level select with completion checkmarks, a
  progress bar, and a toast naming each difference you found.
- **Keyboard play**: arrow keys move the lens, Tab switches picture, Enter
  spots, H for a hint, P to pause, R to restart.
- **Sound**: WebAudio-synthesized chimes (mutable), confetti and a victory
  card when a harbor hour is cleared.

## Technique

Both pictures are drawn procedurally as SVG from one scene description —
lighthouse, village, clock tower, sailboat, harbor cat, balloon, apple tree,
dock, buoy, kite. The Twin applies a chosen set of 24 catalogued difference
mutations (recolours, vanishings, a clock telling another time, the cat
wandering off…). Every mutation knows its exact click target, so hit-testing
is precise on either picture. Palettes, sun and moon position, lit windows,
the lighthouse beam and the stars change with the harbor hour.

Pure HTML/CSS/JS in a single `game/index.html`, zero dependencies, no network
requests: open it in a desktop browser and play offline. It also adapts to
mobile screens.

## Screenshots

1. `screenshots/1-dawn.jpg` — Dawn mid-game, differences ringed, counter live.
2. `screenshots/2-golden-hour.jpg` — Golden hour with more still hiding.
3. `screenshots/3-dusk.jpg` — Dusk, lamps lit, several found.
4. `screenshots/4-victory.jpg` — Starlight cleared: stars, score, confetti.

## License

MIT — see `LICENSE`.
