# Sunset Apex Karts

An original, complete kart racer that runs in any modern browser.
Every pixel and sound is generated in code — no network requests, no external assets, one ~50 KB HTML file.

**Play:** https://rakapangestu-ly.github.io/sunset-apex-karts/ *(live once GitHub Pages is enabled — see Deploy)*

You start 8th on the grid at golden hour. Hunt down 7 AI rivals over 3 laps,
grab item cubes, drift the hairpins for boost, and cross the finish first.

![Starting grid](screenshots/1-start.jpg)
![Mid-race](screenshots/2-play.jpg)
![Podium](screenshots/3-end.jpg)

## Controls

| Key | Action |
|---|---|
| ↑ / W | Accelerate |
| ↓ / S | Brake |
| ← → / A D | Steer |
| SHIFT (while steering) | Drift — release for a drift boost |
| SPACE / X | Use item |
| P / Esc | Pause |
| R | Restart race |
| M | Mute |
| 1 / 2 / 3 (title) | Pick track: Sunset Coast, Neon Dusk City, Palm Storm Ridge |
| D (title) | Difficulty: Chill / Pro / Apex |
| L (title) | Laps: 1 / 3 / 5 |
| Enter / click | Start, race again |

Touch buttons appear on coarse-pointer devices.

## Features

- Pseudo-3D road with curves, hills, fog, neon edge strips and a sunset sky
  (sun, sea sparkle, parallax ridges, palms, lamps, billboards, start gantry)
- 8 karts on a starting grid, countdown lights, live standings, minimap
- 7 AI opponents with racing lines, rubber-banding and boost behaviour
- Item cubes: Turbo, Rocket, Shield, Grip+; boost pads on the tarmac
- Drift charging with sparks and release boost; off-road slowdown; kart and
  scenery collisions; shield bumps spin rivals
- Lap counter, race timer, lap times, podium + full results table, confetti
- Generated WebAudio: engine, countdown, pickups, boosts, bumps, jingles
- 3 tracks (palette, curvature and hill profiles differ), 3 difficulties,
  selectable lap count

## Run locally

Open `index.html` in Chrome, or serve the folder: `python3 -m http.server`

## Made with AI

Built with an AI coding agent (Muse) directed by Raka Pangestu, December 2026.
All art, code and sound are original and generated in code. No third-party assets.

## License

MIT — see `LICENSE`.
