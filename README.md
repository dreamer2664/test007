# test007 — Meridian

A single, self-contained HTML page: an editorial design study wrapped around a **live almanac** computed entirely in the browser — no frameworks, no build step, no trackers.

**Live figures, recomputed every second:**

- Local time with an SVG analog clock + digital readout
- ISO week and day-of-year progress
- Daylight arc over Naples (40.85° N) — sunrise, solar noon, sunset, day length
- Moon phase + illumination, drawn on a canvas

Plus a seeded canvas starfield with gentle pointer parallax, scroll-reveal sections, and full `prefers-reduced-motion` support.

## Run it

Open `index.html` in any browser. That's it.

## Preview locally

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

## Deploy to GitHub Pages

Repo **Settings → Pages → Source: `main` / root**. The page is then served at `https://dreamer2664.github.io/test007/`.

## Stack

One HTML file. System serif/sans/mono stacks. Vanilla JS. Sun model: NOAA low-precision solar equations. Moon model: Conway synodic approximation.

## License

MIT
