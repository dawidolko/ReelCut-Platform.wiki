# Architecture

ReelCut is a client-only app. Next.js prerenders two routes (`/` and `/pl/`) into static files; all editing and rendering happens in the browser.

## Folder structure

```text
ReelCut-Platform/
├── .github/workflows/deploy.yml   # typecheck, build, export check, publish
├── docs/                          # README images and screenshots
├── public/                        # CNAME, icons, sw.js, pwa.js, a11y panel, sitemap, robots
└── src/
    ├── app/
    │   ├── (en)/                  # English at /
    │   ├── (pl)/pl/               # Polish at /pl/
    │   ├── csp.ts                 # Content Security Policy (meta tag)
    │   ├── fonts.ts
    │   ├── global-not-found.tsx
    │   └── globals.css            # design tokens, timeline slider skin
    └── components/
        ├── Editor.tsx             # session state, blob URL, transport, render lifecycle
        ├── Timeline.tsx           # zoomable timeline, pieces proportional to length
        ├── FormatPanel.tsx        # aspect ratio and resolution
        ├── AdjustPanel.tsx        # picture, sound and caption controls
        ├── render.ts              # canvas -> MediaRecorder pipeline, audio mixing, cancel
        ├── project.ts             # types and maths: splits, enabled pieces, crop rectangle
        ├── ThemeToggle.tsx        # theme switch, applied before first paint
        ├── content.ts             # all strings, EN and PL
        └── LandingPage.tsx, SiteHeader.tsx, SiteFooter.tsx, support/
```

## Main modules

- **Editor** owns the session: the blob URLs of loaded clips, timeline state, corrections and keyboard shortcuts.
- **project.ts** holds the pure logic (splitting, edited length, output size, centre crop) so the UI and the renderer use the same numbers.
- **render.ts** builds the output. A canvas is captured at 30 fps, the audio comes from the player's own stream (`captureStream()` in Chrome, `mozCaptureStream()` in Firefox), and with several clips the audio is mixed through one `AudioContext`, because a recorder takes its tracks once at the start.
- **content.ts** keeps every visible string in both languages.

## Render flow

```mermaid
flowchart LR
  F[Local video file] -->|URL.createObjectURL| V[video element]
  V --> T[Timeline: kept pieces]
  T -->|seek + play each piece| C[canvas with ctx.filter and centre crop]
  C -->|canvas.captureStream 30fps| R[MediaRecorder]
  V -->|captureStream audio| R
  R --> B[WebM Blob]
  B --> D[Download link]
```

Rendering runs in real time: a minute of footage takes about a minute, because every frame has to pass through the player. The README explains why ffmpeg.wasm was not used (its threaded build needs COOP/COEP headers that GitHub Pages cannot send). See the [README section](https://github.com/dawidolko/ReelCut-Platform/blob/main/README.md#-how-the-render-works).
