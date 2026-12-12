# toad.desert — Great Victoria Desert ASCII 3D Runner

Every visible pixel on the page is a printable 7-bit ASCII glyph rendered inside a single `<pre>` element — zero `<canvas>`, zero `<svg>`, zero WebGL, zero images, and zero external requests.

Built using the 3D Signed-Distance Field (SDF) raymarching ASCII engine architecture pioneered by [ChetasLua/pelican-ride](https://github.com/ChetasLua/pelican-ride), reimagined as an endless obstacle runner featuring **Toad** trekking across Australia's **Great Victoria Desert**.

## Controls

| Input | Action |
| --- | --- |
| **Drag** | Orbit camera (auto-returns after idle) |
| **Scroll** / **`ArrowUp`** / **`ArrowDown`** | Adjust running speed (`3 km/h` – `20 km/h`) |
| **`Shift` + Scroll** | Zoom camera |
| **`Space`** | Hop (and clear obstacle hit alerts) |

## Gameplay & Features

- **3D SDF Toad:** Articulated mushroom cap with red spots, cream face, blinking eyes, blue vest with gold trim, swinging arms, and running legs with brown mushroom shoes.
- **Great Victoria Desert World:** Flat continuous red-ochre desert sand trail (no holes or gutters), spinifex scrub, red sandstone mesas, outback signs, sunset rays, and cast shadows.
- **3D Obstacles (`3–5 s` random gaps):** Green Mario warp pipe, Australian thorny-devil desert lizard, red desert rocks, and outback cactus.
- **Hit-Stop & Alert Mechanic:** Colliding with any obstacle stops Toad immediately and displays a `PRESS [SPACE] TO HOP OVER` alert until you jump clear.

## Run Locally

Open `index.html` directly in any modern browser (`file://` or any static HTTP server).

## License

MIT License — engine architecture inspired by [ChetasLua/pelican-ride](https://github.com/ChetasLua/pelican-ride).
