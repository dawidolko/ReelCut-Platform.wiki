# ReelCut

ReelCut is a video editor that runs inside a browser tab. You load a clip from disk, split it on the timeline, switch off the parts you do not want, crop it to the shape a platform expects, correct picture and sound, and render a WebM file you can download straight away.

Nothing is uploaded and nothing is stored. The site is a static Next.js export served by GitHub Pages, and the footage reaches the player through a blob URL that exists only in your tab.

**Live site:** https://reelcut.dawidolko.pl

## Features

- Several clips on one timeline, rendered into a single file; each clip gets its own tint.
- Non-destructive cutting: a split stores numbers, a piece can be switched off and brought back, or deleted.
- Render in the browser: canvas frames go through `captureStream()` into `MediaRecorder` and come out as WebM (VP9 or VP8, whichever the browser can record), audio included.
- Crops for 9:16, 4:5, square or wide at 480p, 720p or 1080p, taken from the centre of the frame.
- Brightness, contrast, saturation, playback speed, volume and a caption in three styles, previewed live.
- Zoomable timeline, keyboard transport (space, arrows), light and dark themes.
- English at `/`, Polish at `/pl/`.
- Installable as a PWA (service worker in `public/sw.js`) and an accessibility panel on every page.

## Tech stack

| Package | Version (package.json) |
| --- | --- |
| Next.js | 16.4.2 (App Router, `output: 'export'`) |
| React / React DOM | 19.2.8 |
| TypeScript | ^5.7.2 |
| Tailwind CSS | ^4.3.3 (via `@tailwindcss/postcss`) |

There are no runtime dependencies beyond Next.js and React; video work uses browser APIs (`URL.createObjectURL`, `canvas.captureStream`, `HTMLVideoElement.captureStream`, `MediaRecorder`).

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: MIT, see [LICENSE](https://github.com/dawidolko/ReelCut-Platform/blob/main/LICENSE).
