# Getting Started

## Prerequisites

- Node.js 20 or newer (the README states 20+, the deploy workflow uses Node 20)
- npm

## Clone and install

```bash
git clone https://github.com/dawidolko/ReelCut-Platform.git
cd ReelCut-Platform
npm install
```

## Commands

Taken from the `scripts` block of [package.json](https://github.com/dawidolko/ReelCut-Platform/blob/main/package.json).

```bash
npm run dev        # next dev, http://localhost:3000
npm run build      # next build, static export into out/
npm run serve      # npx --yes serve out (serves the built export)
npm run start      # next start
npm run typecheck  # tsc --noEmit
npm run verify     # typecheck + build, the same pair CI runs
```

There is no test suite in the repo. A `lint` script (`next lint`) exists, but see the [[FAQ]].

## No configuration needed

The app reads no environment variables. There is no `.env` file to create.
