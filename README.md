# Formula 1 — 2026 Season Guide

Interactive browser guide to the 2026 Formula 1 regulations, cars, circuits, teams, and drivers, built as a single-page site with vanilla HTML, CSS, JavaScript, GSAP, Lenis, and Three.js.

## What Is Included

- **Active Aero Tester**: Switch between high-downforce `Z-Mode` (cornering) and low-drag `X-Mode` (straights) to inspect wing behavior and speed deltas.
- **Interactive 3D Car Teardown**: Three.js concept assembly with an explode slider, painted vs. ink linework modes, camera presets (`3/4 Hero`, `Top-Down (RWD)`, `Side Profile`, `Cockpit Paddles`, `Underfloor View`), live paddle shifting, heated brake discs, tire compounds, and clickable part callouts.
- **F1 Academy**: Plain-English breakdown across seven tabs covering race weekends, moving wings, hybrid power units, tire compounds and pit stops, flags and safety cars, rear-wheel-drive layout and steering wheel paddles, plus general car facts.
- **Technical Chronicle & Timekeeper**: Overview of the 2026 weight/size cuts, floor aero, Halo safety cell, and an analog dial paired with a working sector-split lap stopwatch.
- **12 Circuits & Filters**: Vector track maps with animated racing lines, straight-line overtaking zone markers (`X-Mode`, formerly DRS), and filters for high-speed, street, night, and classic venues.
- **2026 Teams & Drivers Grid**: All 11 constructors (including Cadillac and Audi works entries) with a modal comparing 2024/25 ground-effect cars against 2026 specs, plus all 22 driver profiles with arrow-key cycling.

## Tech Stack

- HTML5 / CSS3 / Vanilla JavaScript (`index.html`)
- GSAP 3.12.5 (ScrollTrigger + Flip)
- Lenis 1.1.20
- Three.js r147 (0.147.0) + OrbitControls
- Local images and audio assets in `image/` and `audio/`

## Running Locally

Because ES modules and local media require HTTP rather than `file://`, serve the folder with any static HTTP server:

```bash
python -m http.server 8126
```

Then open `http://localhost:8126` in your browser.

## License

Licensed under the [MIT License](./LICENSE). Formula 1, F1, team names, and driver likenesses remain trademarks/property of Formula One Licensing B.V. and their respective teams.
