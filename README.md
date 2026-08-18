# Experiment 1.4.2 — Optimizing Rendering & Testing an Interactive Calendar

A working React app implementing an interactive calendar, optimized with
`React.memo`, `useMemo`, and `useCallback`, and fully covered by unit and
component/interaction tests.

> **Note on tooling:** the experiment lists "Jest / React Testing Library."
> This project uses **Vitest** (Jest-compatible `describe/it/expect` API,
> same mental model) together with **React Testing Library**, because it
> integrates natively with Vite with zero extra config. Run `npm test` -
> the experience and assertions are identical to Jest.

## Project Structure

```
calendar-perf-testing/
├── index.html
├── package.json
├── vite.config.js               # includes Vitest test config
├── src/
│   ├── main.jsx                  # App entry point
│   ├── App.jsx                   # Composes Calendar + UnrelatedCounter
│   ├── index.css                 # Styling
│   ├── hooks/
│   │   └── useRenderCount.js      # Dev helper to display render counts
│   ├── utils/
│   │   ├── dateUtils.js          # Pure date logic (easy to unit test)
│   │   └── dateUtils.test.js     # ⭐ Unit tests for pure logic
│   ├── components/
│   │   ├── Calendar.jsx          # ⭐ Main component: useMemo + useCallback
│   │   ├── Calendar.test.jsx     # ⭐ Interaction tests (RTL)
│   │   ├── DayCell.jsx           # React.memo with custom comparator
│   │   └── UnrelatedCounter.jsx  # Demonstrates re-render isolation
│   └── test/
│       └── setup.js              # jest-dom matchers setup
```

## Setup & Run

```bash
npm install
npm run dev
```

Open the printed local URL (typically `http://localhost:5173`).

Build for production:

```bash
npm run build
npm run preview
```

## Running Tests

```bash
npm test          # run once (CI mode)
npm run test:watch  # watch mode
```

22 tests are included:
- **`dateUtils.test.js`** (12 tests) — unit tests for the pure calendar-math
  functions (`toDateKey`, `isSameDay`, `buildMonthMatrix`, `addMonths`).
- **`Calendar.test.jsx`** (10 tests) — component/interaction tests: renders
  the correct month, navigates prev/next/today, selects a day, adds/removes
  events, and shows the event indicator dot.

## What to Observe (performance)

1. Run the app and open the browser DevTools.
2. Each day cell and panel shows a small render-count badge.
3. Click **Next month several times, then a day, then add an event.**
   Only the cells whose props actually changed increment their counters.
4. Click **"Increment (unrelated state)"** in the yellow panel.
   - The `Calendar` component and every `DayCell` badge stay exactly the
     same — proving `React.memo` + `useCallback` + `useMemo` successfully
     isolate unrelated re-renders.
5. Try temporarily removing `React.memo` from `DayCell.jsx` (or the
   `useCallback` wrapping `selectDay`/`onSelect` in `Calendar.jsx`) and
   repeat step 4 — you'll see all 42 cells re-render on every unrelated
   state change, illustrating exactly why the optimization matters.

## Key Concepts Demonstrated

| Concept | Where |
|---|---|
| `React.memo` on interactive UI components | `DayCell.jsx` (with a custom comparator), `Calendar.jsx`'s children, `UnrelatedCounter.jsx` |
| `useMemo` for an expensive computation | `buildMonthMatrix(year, month)` in `Calendar.jsx` |
| `useCallback` for stable function references | `goToPrevMonth`, `goToNextMonth`, `goToToday`, `selectDay`, `addEvent`, `removeEvent` in `Calendar.jsx` |
| Efficient/immutable state updates | `setEvents` uses spread + functional update so unrelated days keep the same array reference (`EMPTY_EVENTS` constant reused too) |
| Unit testing pure logic | `dateUtils.test.js` |
| Testing user interactions (click, type, submit) | `Calendar.test.jsx` using `@testing-library/user-event` |
| Isolation of unrelated re-renders | `UnrelatedCounter.jsx` + render-count badges |
