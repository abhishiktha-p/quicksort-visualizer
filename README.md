# Quicksort, pivot by pivot

An interactive single-file Quicksort visualizer styled like a bold yellow poster, complete with pivot-selection strategies, step-by-step playback, timeline scrubbing, live tallies, and synchronized C code highlighting.

## Features

- **Pivot Strategies:** Switch between `Last`, `First`, `Median of three`, and `Random` pivot selection and immediately rebuild the execution trace.
- **Custom Inputs & Presets:** Enter up to 40 integers (`1–99`) with validation, adjust array size (`5–40`), or load `Random`, `Reversed`, `Nearly sorted`, and `Few values` presets.
- **Playback & Scrubbing:** Play, pause, step forward/backward, jump to start, adjust speed (`1–10`), or drag the timeline scrubber. Keyboard shortcuts: `Space` to play/pause, `ArrowLeft` / `ArrowRight` to step.
- **Live Visuals & Tallies:** Color-coded bars for pivots, compared elements (`j`), swaps, final placements, and out-of-range slices, alongside running counts for comparisons, swaps, and elements in place.
- **Synchronized C Reference:** Highlights the matching lines of a C `quicksort` / Lomuto `partition` implementation as each step executes.
- **Theme Support:** Adapts to light/dark system preferences via `prefers-color-scheme` and honors `prefers-reduced-motion`.

## Tech Stack

- **Markup & Styling:** HTML5, CSS3 (Flexbox, CSS Grid, custom properties, responsive breakpoints)
- **Logic:** Vanilla JavaScript (ES6+) step-recording simulator
- **Typography:** Google Fonts (`Archivo`, `JetBrains Mono`)

## Getting Started

Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari). No build step or backend is required.

## Project Structure

```text
quicksort-visualizer/
├── index.html    # Standalone app (markup, styles, step engine, and C reference)
└── README.md     # Project documentation
```

## Notes & Limitations

- The C snippet is displayed for reference and line-by-line synchronization; all sorting and step recording run client-side in JavaScript.
- External network access is only needed to load Google Fonts; system fallbacks are used offline.