# VideoSplitJoiner — Feature Guide

A Windows desktop app for cutting video **without re-encoding**. Everything it does is a
**stream copy** (`-c copy`) snapped to keyframes, so output is bit-identical in quality to the
source and completes in seconds instead of minutes.

## The three tabs

### ✂ Split — cut one video into parts
Load a video, place cut points, export the parts you want.

- **In-app preview player** — plays what the app can cut (decodes via FFmpeg, so HEVC / MKV / 4K work).
- **Place cuts visually** — scrub to a frame and *Add cut at playhead*, or click the timeline.
  Jog buttons (±1s / 5s / 10s / 20s / 1m / 5m / 10m / 20m) freeze on the exact frame.
- **Audio waveform** above the timeline — see speech vs silence to find the right cut.
- **Hover thumbnails** on the scrub bar — preview the frame at any time before committing.
- **Keyframe snapping** — cuts land on the nearest keyframe, which is what makes lossless copying possible.
- **Selectable parts** — export only the segments you want; the rest are never written.

### 🔗 Join — concatenate clips into one
Add clips, order them, join them into a single file.

- **Drag to reorder**, drag-and-drop to add.
- **Compatibility pre-flight** — the app checks the clips actually *can* be concatenated losslessly
  (codec / resolution / pixel format / audio) and refuses up front with a clear reason rather than
  producing a corrupt file.

### 🎞 Bulk Cut — trim many videos at once
The batch tool: strip the intro (and optionally the outro) from a whole folder of videos, keeping the middle.

- **Per-row handles** — set intro-end and an optional outro-start on each video, with frame thumbnails
  showing exactly where each cut lands.
- **Cut profiles** — save a reusable intro/outro setting (with an optional thumbnail image so it's
  recognisable), then apply it to one row or to every row at once.
- **Failure-isolated batch** — one bad file fails its own row; the rest of the batch still completes.

## Across the app

- **Lossless, always** — stream copy only. No quality loss, no re-encode wait.
- **Progress you can trust** — staged status synced to the real work, ETA, per-part progress, and
  Windows taskbar-button progress.
- **Cancel-safe** — cancelling never leaves half-written output in place.
- **Layout modes** — a horizontal (wide-monitor) and vertical (portrait-monitor) arrangement.
- **Themed shell** — a dark + gold custom window frame and consistent design system.

## Requirements

Windows 10/11, 64-bit. Nothing else — the .NET runtime and FFmpeg are bundled.

## Licensing

The app's own code is **MIT** (see `LICENSE`). The bundled FFmpeg binaries carry their own
LGPL/GPL terms — see `THIRD-PARTY-NOTICES.md` inside the download.
