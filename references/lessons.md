# Lessons (mistakes already made with this pipeline)

- **"Waiting for root component to load" on every render**, even for an empty scene: a stale webpack cache in the
  shared kit. `rm -rf ~/.shortcast/kit/node_modules/.cache` (setup.sh doctor does it).
- **Cameras placed by eye were inside masts or a metre from a face.** A 9:16 frame is narrow; use `shot(at, h, ...)`,
  never raw camera coordinates.
- **The drift used the absolute time**, so late shots slid metres forward. Drift is now per shot (World `t0`).
- **A raised deck in front of the camera filled the bottom third.** Keep tall set pieces out of the camera's way, or
  move the action.
- **Sprites and cut-out people drew rectangles of ink** (their quads wrote depth). People and clouds live on
  `CHAR_LAYER`, and ink is found on a world-only depth pass.
- **Ink vanished on blurred things** when blur ran first. Ink and grade run first, then the lens blur.
- **Too saturated** at sat 1.22 with a saturated base colour: keep base colours a little muted and sat near 1.1.
- **Toon (stepped) shading looked like a cheap game**; soft standard shading with painted textures and the ink pass
  reads as premium.
- `timeout` does not exist on macOS by default; do not use it in scripts.
- Render the whole short at `0.5` first (about a minute) to check motion before the full-size render.
