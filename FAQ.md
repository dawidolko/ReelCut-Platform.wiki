# FAQ

### Is my video uploaded anywhere?

No. The file is attached to the player with `URL.createObjectURL` and stays in the tab. There is no backend, and the CSP limits `connect-src` and `media-src` to `'self'` and `blob:`.

### Why does rendering take as long as the clip?

The render plays each kept piece through the player and records the canvas in real time, so one minute of footage takes about one minute. This is by design, see [[Architecture]].

### What format do I get?

WebM with VP9 or VP8, whichever the browser reports it can record. There is no MP4 output.

### Why not ffmpeg.wasm?

Its threaded build needs `Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy` headers for `SharedArrayBuffer`, and GitHub Pages cannot send them. The README explains the choice.

### Does audio work in every browser?

The audio track comes from `captureStream()` in Chrome and `mozCaptureStream()` in Firefox. Browsers without either of those may record without audio.

### `npm run lint` fails. Why?

The `lint` script calls `next lint`, but the project uses Next.js 16, which no longer ships that command, and the repo has no ESLint config. CI does not run lint; it runs `npm run typecheck` and `npm run build` (`npm run verify` does the same locally).

### Which Node version should I use?

Node 20 or newer. The deploy workflow builds on Node 20.

### Why does `npm run start` not serve the site?

`next start` expects a server build, but the project builds a static export (`output: 'export'`). Use `npm run serve` after `npm run build` to serve `out/`.
