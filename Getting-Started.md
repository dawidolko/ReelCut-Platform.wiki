# Getting Started

You need Node.js 22.18 or newer, because the tests run TypeScript directly.

```bash
git clone https://github.com/dawidolko/ReelCut-Platform.git
cd ReelCut-Platform
npm install
npm run dev        # http://localhost:3000
```

## Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Static export into `out/` |
| `npm run serve` | Serves the export |
| `npm test` | Unit tests |
| `npm run verify` | Types, lint, tests and build, as in CI |

`scripts/check.mjs` walks through the main features in a headless browser, with real exports.

## First film

The quickest way in is the [tutorial](https://reelcut.dawidolko.pl/editor/?tour=1). It opens from the empty editor, the menu and the home page, and leads through seven steps on a real project.

On your own:

1. Open the editor and pick one of the three samples, or import your own file.
2. For a quick result press **Make a clip**.
3. To cut by words, open **Transcript** and paste the text, or open an SRT or VTT file.
4. Press **Export** and choose the format.

![The home page in the light theme](https://raw.githubusercontent.com/dawidolko/ReelCut-Platform/main/docs/screenshots/home.webp)
