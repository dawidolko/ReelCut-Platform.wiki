# ReelCut

A video editor that works in the browser and starts from what is said: delete a word in the transcript and the picture and sound go with it. One press turns a raw recording into a vertical clip with captions, and a full timeline is there when you need it.

**Live site:** https://reelcut.dawidolko.pl · **Editor:** https://reelcut.dawidolko.pl/editor/

There is no backend, no account and no upload. Decoding, editing and encoding happen on your device.

![The editor with a film on several tracks](https://raw.githubusercontent.com/dawidolko/ReelCut-Platform/main/docs/screenshots/editor.webp)

## Features

- **Edit by text:** search, correct, delete and bring back words; hesitations, repeats and pauses are marked in Polish and English
- **Make a clip:** tidy the speech, reduce noise, level to -14 LUFS, frame for a phone, add captions, all undoable
- **Clips from a long recording,** each with the reasons it was picked
- **Timeline** with video, overlay, text, voice and music tracks, keyframes, transitions and speed ramps
- **Picture:** colour wheels, eleven looks, green screen, automatic reframing
- **Captions:** eighteen styles, SRT and WebVTT in and out
- **Recording** of voice, camera and screen
- **Export** to MP4, WebM, GIF, PNG, M4A and WAV, in a queue
- Seventeen guides in English and Polish, light and dark themes, works offline after a visit

## Tech stack

Next.js 16 (static export), React 19, TypeScript 5, WebGL, WebCodecs, Web Audio, IndexedDB, mp4-muxer, webm-muxer and gifenc.

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture|Architecture]]
- [[Deployment|Deployment]]
- [[FAQ|FAQ]]
- [[Support|Support]]

Licence: [MIT](https://github.com/dawidolko/ReelCut-Platform/blob/main/LICENSE)
