# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the App

This is a single-file static HTML application — no build step required.

```bash
python -m http.server 8000
# or
npx http-server
```

Then open `http://localhost:8000`. The file can also be opened directly via `file://`.

## Architecture

The entire application lives in `index.html` as a single self-contained file:

- **Lines 1–365**: HTML structure + CSS (inline `<style>`)
- **Lines 366–509**: All JavaScript logic (inline `<script>`)
- **CDN dependencies**: Chart.js 4.4.1, Google Fonts (DM Mono + Fraunces)

### Data model

All state is in-memory (lost on refresh, no localStorage):

```js
DEFAULTS  // 6 hardcoded categories used by resetDefaults()
categories  // [{name, amount}, ...] — the live working set
PALETTE   // 10 hex colors cycled for chart segments
```

### Key functions

| Function | Purpose |
|---|---|
| `buildInputs()` | Re-renders the left-panel category input rows |
| `addCategory()` | Appends a blank category and calls `buildInputs()` |
| `removeCategory(i)` | Splices by index, then re-renders |
| `resetDefaults()` | Replaces `categories` with a deep copy of `DEFAULTS` |
| `update()` | Recomputes metrics + redraws both Chart.js charts |
| `fmt(n)` | Formats a number as `£X,XXX` |

### Charts

Two Chart.js instances are created once at startup and mutated in-place by `update()`:
- `donutChart` — doughnut showing spending share
- `barChart` — horizontal bar sorted by amount

### Layout

CSS Grid, two-column: 340px left sidebar (category manager) + flexible right column (metrics + charts). Collapses to single column below 900px via media query.
