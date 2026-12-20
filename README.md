# Botanical Point-Lines Studio

![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)
![Dependencies: none](https://img.shields.io/badge/dependencies-none-blue.svg)
![WebGL](https://img.shields.io/badge/WebGL-1.0-9b5de5.svg)

Seven botanical scenes grown from hundreds of thousands of points and hair-thin lines, rendered live in WebGL. Lilies, roses, spider lilies, sunflowers, lavender, hydrangea and a mixed bouquet drift in the wind, answer to your cursor and unfurl into bloom whenever you switch flowers.

One HTML file. No build step. No libraries. No assets to load.

![Mixed bouquet](assets/hero.jpg)

**Live demo:** https://YOUR-USERNAME.github.io/botanical-point-lines-studio/

![The six single-flower scenes](assets/gallery.jpg)

## Features

- **Seven procedurally generated scenes**: every petal, stamen, leaf and stem is built from math, not from images or 3D models.
- **Alive by default**: roots stay planted while heads and petals sway, a slow gust rolls through every few seconds, the whole bouquet breathes, and a few points sparkle at random.
- **Responds to you**: petals part softly around your cursor, and every click or tap sends a ripple across the flower.
- **Drifting pollen**: soft motes of light float up through the scene, tinted to match each flower, and hide behind the petals.
- **Bloom transitions**: switching flowers folds the current one in and spirals the next one open, with a colour glow that follows the flower.
- **Smooth switching**: the flowers are generated in a Web Worker, so the page never freezes while a new one grows.
- **Save PNG**: capture the current view on a pure black background.
- **Works on phones**: drag to rotate, pinch to zoom, tap for ripples.
- **Respects reduced motion**: if your system asks for less motion, the movement is toned right down.

## Controls

| Action | Mouse / keyboard | Touch |
| --- | --- | --- |
| Rotate | Drag | Drag |
| Zoom | Scroll | Pinch |
| Ripple | Click | Tap |
| Reset view | Double-click | |
| Next / previous flower | `→` `↓` / `←` `↑` | Flower pills |
| Jump to a flower | `1` to `7` | Flower pills |
| Pause | `Space` | |
| Save PNG | `S` | Save PNG button |

## Run it locally

Open `index.html` in any modern browser. That is all.

If you prefer a local server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy on GitHub Pages

1. Push this folder to a GitHub repository (the web uploader works fine).
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then save.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## How it works

- **Petals** are parametric surfaces: a curved spine (`petalSurface`) with a width profile, ruffles, a centre keel and a twist. Each surface is sampled into tens of thousands of coloured points, shaded by a baked directional light.
- **Detail** comes from short hair lines (cilia), stamen filaments, and faint connection lines strung between stems. This is the "point-lines" look.
- **Plants** are assembled from those parts: Fibonacci spirals for sunflower florets and rose petals, whorls for lavender, domed clusters for hydrangea.
- **Seeded randomness** means every flower looks the same on every visit.
- **A vertex shader** does the animation on the GPU: bloom unfurl, anchored wind, breathing, shimmer, pointer push and click ripples. The CPU only uploads geometry once per flower.
- **Pollen** is a second tiny shader that computes every mote's position from a random seed and the clock.
- **Generation runs in a Web Worker.** The generator code sits in the `<script id="gen" type="text/plain">` block of `index.html`, and is loaded into the worker from there (it falls back to the main thread if workers are unavailable). The last two flowers are cached, so flipping back is instant.

## Make it your own

Everything lives in `index.html`:

| To change | Edit |
| --- | --- |
| The arrangement of every flower | The seed in `generate()` (default `20261110`) |
| Camera framing, background glow, pollen colour | `FLOWER_META` |
| How strong the wind is | The `Living wind` block in the vertex shader (`VS`) |
| Number of pollen motes | `POLLEN_COUNT` |
| A new flower | Write a `buildYourFlowerScene()` function, register it in `BUILD` and `FLOWER_META`, and add a button to the `<nav>` (and widen the `1` to `7` key check) |

## Browser support

Any recent Chrome, Edge, Firefox or Safari with WebGL. The heaviest scenes draw around 700,000 points, so a phone or laptop from the last few years is plenty. If WebGL is unavailable the page says so instead of showing a blank screen.

## Project structure

```
.
├── index.html     the whole app: markup, styles, generators, shaders, render loop
├── assets/        preview images used by this README
├── LICENSE        MIT
└── README.md
```

## License

Released under the [MIT License](LICENSE). You are free to copy, use, modify and share it, including in your own projects. Just keep the copyright notice.

Created by Mariam Tsagareishvili, 2026.
