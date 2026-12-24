# Architecture

| Path | Responsibility |
| --- | --- |
| [`src/lib`](https://github.com/dawidolko/ReelCut-Platform/tree/main/src/lib) | Logic without a framework, with unit tests: project model, timeline edits, keyframes, sound curves, transcripts, noise reduction, loudness, highlights, captions, reframing |
| [`src/editor`](https://github.com/dawidolko/ReelCut-Platform/tree/main/src/editor) | The editor. `session.ts` holds the project, history, clock and autosave outside React |
| [`src/editor/engine`](https://github.com/dawidolko/ReelCut-Platform/tree/main/src/editor/engine) | Media loading, the WebGL grader, the compositor, playback, sound graph, file writers, IndexedDB |
| [`src/ui`](https://github.com/dawidolko/ReelCut-Platform/tree/main/src/ui) | The one set of controls and icons |
| `src/components`, `src/content` | Site pages and their texts in both languages |
| `scripts` | Sample footage, product pictures, share cards, the browser check |

One compositor draws the preview, the export, the GIF and stills. One sound graph runs live for the preview and offline for the export. What you see and hear is what you get.

## How export works

1. The sound is rendered offline: cuts, speed, gates, fades, ducking and music.
2. For each frame the needed videos are moved to the exact time, corrected on the graphics card and drawn on a canvas.
3. `VideoEncoder` compresses the frames and a muxer writes the file.
4. Without WebCodecs the picture is recorded in real time with `MediaRecorder`.

## Optional models

Writing down speech and cutting out a person need model files, which are not included. The interface is ready and described in [`docs/models.md`](https://github.com/dawidolko/ReelCut-Platform/blob/main/docs/models.md).
