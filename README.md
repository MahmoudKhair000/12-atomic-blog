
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

Prerequisites: Node.js (16+) and npm.

Install dependencies:

```bash
npm install
```

Run the app in development mode:

```bash
npm start
```

The app will open at http://localhost:3000 by default.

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
