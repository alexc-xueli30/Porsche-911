# Porsche 911 — Scroll World Landing Page

A cinematic, scroll-driven landing page for the 2025 Porsche 911 Carrera. Scrolling scrubs through a pre-extracted frame sequence — rear → interior → front (day) → front (night/rain) — with animated copy overlays at each scene.

## Running locally

No build step. Serve the project root over HTTP (required for frame loading — `file://` will be blocked by CORS):

```bash
# Python
python3 -m http.server 8766

Vercel: https://porsche-911-beta.vercel.app/


# Node
npx serve . -p 8766
```

Then open **http://localhost:8766**

## Project structure

```
├── index.html              # Single-file app — all CSS and JS inline
└── assets/
    ├── frames/             # 240 JPEG frames (frame001.jpg – frame240.jpg)
    ├── vid/
    │   └── hero.mp4        # Source video (not used at runtime)
    └── poster.jpg          # First frame, used as loading placeholder
```

## How it works

- **Frame scrubbing**: All 240 frames are preloaded as `Image` objects. The scroll handler maps `scrollY` progress (0–1) to a frame index and draws it on a `<canvas>` element.
- **Canvas sizing**: DPR-aware — the canvas buffer matches physical pixels; CSS size matches logical pixels. Cover-fit drawing ensures the image always fills the viewport.
- **Sticky layout**: `#scroll-track` is `600vh` tall. `#sticky` inside it uses `position: sticky; top: 0` so the canvas stays pinned while the page scrolls. `overflow-x: clip` (not `hidden`) is used on `html`/`body` to avoid breaking sticky.
- **Copy sections**: Four overlay sections fade in/out based on scroll progress ranges (0–22%, 28–52%, 57–77%, 83–100%).

## Frame extraction

The 240 frames were extracted from the source video with watermark removal:

```bash
ffmpeg -i source.mp4 \
  -vf "fps=24,scale=1920:-1,delogo=x=1108:y=553:w=80:h=80" \
  -q:v 3 assets/frames/frame%03d.jpg
```

## Design system

| Token | Value |
|---|---|
| Accent | `#bf0015` (Porsche red) |
| Ink | `#ffffff` |
| Ink dim | `rgba(255,255,255,0.55)` |
| Background | `#000000` |
| Font | Helvetica Neue, weight 200 |

Hairline rules (`1px solid rgba(191,0,21,0.45)`) appear above every eyebrow label and between spec columns.
