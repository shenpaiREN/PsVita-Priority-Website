# Play Order Guide

A single-file, no-build web app for tracking what order to play games in across franchises — which platform to play each game on, whether it's a main entry or a re-release, and how far you've gotten.

Everything lives in one file: **`index.html`**. Open it in a browser, or host it as a static page (e.g. GitHub Pages) — there's nothing to install or compile.

## Features

- **Platform priority per game** — each entry recommends the best legitimate way to play it (native over emulation, with a strict fallback order per platform), based on a configurable priority ladder.
- **Franchise-grouped play order** — Main and Side games are numbered in release order (not story order). Ports, remasters, and remakes are shown as sub-rows nested under the original they come from.
- **Search with field filters** — free text plus scoped queries like `plat:vita`, `type:remake`, or `genre:jrpg`, combinable in one search box.
- **Filter panel** — narrow by platform, type, access (native/emulated), language (Japan-only/fan translation), and play progress.
- **Progress tracking** — mark games as played with a per-entry toggle; progress is saved automatically in the browser (`localStorage`).
- **Export / Import progress** — back up your played-progress as a JSON file, or restore it (replace or merge) on another device or after clearing your browser data.
- **Stats dashboard** — overall completion, per-type and per-platform breakdowns, and a sortable "trophy case" by franchise.
- **Charts** — a platform-distribution donut chart and a release-timeline chart (switchable between platform, type, and backlog views).
- **Franchise index** — a quick-jump overlay to navigate directly to any franchise.
- **Built-in data validator** — on load, the app runs a large set of consistency checks against the embedded game data (in the browser console) to catch issues like mismatched cross-listed entries, broken `contains` references, or re-releases dated before their original.

## Getting started

No build step, no dependencies, no server required.

1. Download `index.html`.
2. Open it directly in a modern browser (Chrome, Firefox, Safari, Edge).

To host it as a website (e.g. GitHub Pages), just make sure `index.html` sits at the root of the published branch/folder — GitHub Pages serves that filename automatically.

## Adding or editing games

All game data is embedded directly in the file as a JavaScript array (search for `const data = [`). Each entry typically includes:

- `title`, `f` (franchise), `type` (Main / Side / Port / Remaster / Remake / Collection), `date`
- `plat` (recommended platform) and `method` (how to access it — native, emulator, tool/source, exclusivity, etc.)
- `id` and `of` (links a re-release back to its original entry)
- optional fields like `alt` (alternate methods), `contains` (for Collections), and language/fan-translation flags

Franchise metadata (genre tags, etc.) and the platform/type vocabularies are defined nearby in the script (`FRANCHISE_META`, `PLAT_META`, `TYPE_META`, and related constants).

After editing the data, open the page and check your browser's developer console — the built-in validator will flag inconsistencies (duplicate IDs, unknown vocabulary values, mismatched cross-listed entries, and more) with descriptive warnings.

## Progress data

Your played/unplayed state is stored only in your browser's `localStorage` — it isn't sent anywhere. Use the **Export** button in the Platform Distribution panel to save a JSON backup, and **Import** to restore it (you'll be asked whether to replace or merge with your current progress).

## Tech

Plain HTML, CSS, and vanilla JavaScript — no frameworks, no build tools, no external runtime dependencies. Charts are drawn with the Canvas API.
