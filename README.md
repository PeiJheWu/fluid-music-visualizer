# Fluid · Music

A real-time **GPU fluid simulation that reacts to music**, in a single self-contained HTML file.
Inspired by the "Claude Fable 5 sets a fluid simulation to Beethoven" demo.

**▶ Live:** https://peijhewu.github.io/fluid-music-visualizer/

## Features

- **GPU Navier–Stokes fluid** (WebGL2): advection → curl/vorticity → divergence → Jacobi pressure → gradient subtract, with bloom, filmic tone-mapping and vignette.
- **Music in, any way you like:**
  - 🎹 **Built-in generative music** — one click, no upload, no permission.
  - Load a local audio file (or drag & drop).
  - Microphone.
  - Capture tab / system audio (play YouTube, Spotify, anything) via screen-share.
- **11 cohesive palettes** + an editable custom palette (3 colour pickers).
- **7 flow patterns:** sweep · burst · rain · vortex · spiral · wave · fountain.
- **Symmetry / kaleidoscope** (mirror · 4-way · 6-fold).
- **Auto VJ mode** — mixes palette + pattern + symmetry, reacting to the music's energy.
- Premium minimal UI with idle auto-hide; pointer/touch interaction.

## Run locally

Just open `index.html` in a modern browser (Chrome / Edge recommended for tab-audio capture),
or serve the folder:

```bash
npx serve .
```

## Tech

Single file, no build step. WebGL2 + Web Audio API. The fluid solver is adapted from the
classic real-time GPU fluid technique.

---
🤖 Built with [Claude Code](https://claude.com/claude-code)
