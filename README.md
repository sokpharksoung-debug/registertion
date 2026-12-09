# Student Registration Form — React 19 + Vite (State vs Ref)

## Run
```
npm install && npm run dev
```
Tabs switch between **Part A (useState, controlled)** and **Part B (useRef, uncontrolled)**. Shared code: `src/utils/format.js`, `src/components/Summary.jsx`, `Field.jsx`, `data.js`.

## Part C — Comparison
> Fill the measured numbers yourself (open DevTools console, type 10 characters in khmerName).

1. **Renders for 10 chars:** A = ___ (expected 10: one per keystroke). B = ___ (expected 0 for plain fields; only the major list, photo preview and status cause renders).
2. **Easier in A:** live feedback (age, dependent select, disabling the major select). The UI is a function of state, so React re-renders it. In B you must patch the DOM (`textContent`, `key` remount) yourself.
3. **Easier in B:** reading values once at submit (`FormData`), and fast typing with no re-render. A file input can't be controlled because browsers forbid setting `value` of `type="file"` from JS (except to `""`); only the user can choose a file.
4. **Reuse:** `format*`, `calcAge`, `buildPayload` take plain values and return plain values; they don't import React, so both parts call them identically and they can be unit-tested alone.
5. **50 fields, no live feedback:** uncontrolled (`FormData`), because it avoids 50 state slots, one handler per field and a re-render on every keystroke.
6. **Mixing:** Part B mixes them where it makes sense: values stay in the DOM (ref) while the major list, preview URL and submit status are state because they must appear on screen. Part A uses refs only for focus and clearing the file input.
7. **Bugs:** (fill in your own). Gotchas handled: `reset()` doesn't touch React state (we clear state manually); the major `<select>` is remounted via `key` so the old major doesn't persist; `URL.revokeObjectURL` on each preview change; trailing space from latinName is trimmed in `buildPayload`.

| Point | A (State) | B (Ref) |
|---|---|---|
| Source of value | React state | DOM |
| Re-render on typing | ___ | ___ |
| Lines of code (approx.) | ___ | ___ |
| Live feedback | easy | manual DOM |
| Read at submit | from state | from ref/FormData |
