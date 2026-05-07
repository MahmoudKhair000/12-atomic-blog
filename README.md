
# Atomic Blog — Memoization Practice

This project is my practice fork of Jonas Schmedtmann's "Atomic Blog" course project. I used the app to experiment with React performance optimizations, specifically `React.memo`, `useMemo`, and `useCallback`.

## Purpose

- Practice applying memoization techniques to a small React app.
- Understand when to use `useMemo` and `useCallback` and how `React.memo` helps prevent unnecessary re-renders.

## What I changed / practiced

- Implemented `React.memo` for components that benefit from shallow prop memoization.
- Used `useMemo` to memoize expensive calculations and derived data.
- Applied `useCallback` to stable callback references passed to child components.
- Explored trade-offs and identified cases where memoization is unnecessary.

## Getting started

Prerequisites

- Node.js 16+ (recommended 18+) and npm, or another package manager such as `yarn` or `pnpm`.

Install dependencies

Using npm:

```bash
npm install
```

Using yarn:

```bash
yarn install
```

Development

Start the development server:

```bash
npm start
# or
yarn start
```

By default the app opens at http://localhost:3000. To run on a different port, set the `PORT` environment variable:

Windows (PowerShell):

```powershell
$env:PORT=4000; npm start
```

macOS / Linux:

```bash
PORT=4000 npm start
```

Build for production

```bash
npm run build
# or
yarn build
```

Serve the production build locally (optional):

```bash
npx serve -s build -l 3000
```

Tests

Run the test runner in interactive watch mode:

```bash
npm test
# or
yarn test
```

Other scripts

- `npm run eject` — permanently ejects CRA configuration (use only if you know why).

Environment variables

- Create a `.env` file at the project root for custom values. Prefix variables with `REACT_APP_` to expose them to the app (e.g. `REACT_APP_API_URL=https://api.example.com`).

Troubleshooting

- If the port is already in use, set `PORT` or kill the occupying process.
- If you see dependency errors, try removing `node_modules` and reinstalling:

```bash
rm -rf node_modules package-lock.json && npm install
```

- If npm cache causes issues:

```bash
npm cache clean --force
```


## Notable files

- `src/App.js` — Main app entry (baseline implementation).
- `src/App-memo.js` — Version used to experiment with `React.memo`.
- `src/App-v1.js` — Early iteration used for comparisons.
- `src/Context/PostContext.js` — Context for posts and related logic.

## Notes and tips

- Memoization can reduce renders but adds complexity; always measure before optimizing.
- Prefer `React.memo` for pure functional components receiving props.
- Use `useCallback` when passing callbacks to memoized children, and `useMemo` for expensive derived values.

## Profiler & DevTools

- Used the React Profiler (React DevTools) to measure render times and identify unnecessary renders.
- Typical workflow: run the app, open React DevTools → Profiler, record an interaction, then analyze the flamegraph and ranked commit list.
- Look for components with frequent commits or long commit durations — these are good candidates for `React.memo` or memoization.
- Use the "Highlight updates" and "Wasted renders" views to spot components that re-render without visual changes.


## Credits

Original project and course by Jonas Schmedtmann. This repository contains my personal practice changes only.
