# CSV Data Profiler

An in-browser CSV profiler by **Triissh Bangera** — drop in any CSV and instantly see its shape, column types, missing values, distributions, correlations, and an overall data-quality score.

**Live: https://csv-data-profiler-triisshs-projects.vercel.app**

## Features

- **Three ways in** — drag & drop a file, use the file picker, paste CSV text, or load the built-in ~60-row sample sales dataset (with a few missing values and a duplicate row, so every feature has something to show).
- **Robust CSV parsing** — quoted fields, commas and newlines inside quotes, `""` escapes, CRLF line endings, and BOM handling, all hand-written with no libraries.
- **Overview** — row/column counts, missing-cell percentage, duplicate rows, and a 0–100 data-quality score with a plain-English explanation of how it was calculated (missing values, duplicates, and type consistency).
- **Per-column profiling** — automatic type detection (numeric / date / categorical / boolean / text), missing count and %, unique count; numeric columns get mean, median, min, max, standard deviation and quartiles; categorical columns show their top 5 values; date columns show their range.
- **Charts** — a hand-rolled canvas histogram for any numeric column and a bar chart of top values for any categorical column, each with its own column selector.
- **Correlation matrix** — colour-coded Pearson correlation heatmap for every pair of numeric columns.
- **Data preview** — first 10 rows in a scrollable table, with missing cells highlighted.
- **Indian number formatting** — values use `en-IN` grouping (e.g. 1,00,000) with compact notation for large numbers.
- **Graceful edge cases** — empty input, header-only files, and single-column datasets all produce clear messages instead of breaking.
- Dark, modern, fully responsive design.

## Tech

- Pure HTML, CSS, and vanilla JavaScript in a **single self-contained `index.html`** file.
- No external libraries, no CDN, no build step, no frameworks.
- Charts are drawn by hand on `<canvas>`; the correlation heatmap is a styled table.
- Works offline once loaded.

## How to run

Open `index.html` in any modern browser — double-click it, or serve the folder:

```bash
cd csv-profiler
python3 -m http.server 8000
# then visit http://localhost:8000
```

Then drag in a CSV, paste one, or click **Load sample dataset** to explore.

## Privacy

Everything runs **100% client-side**. Your file is parsed locally in your browser using the File API — it is never uploaded, never sent to a server, and there is no tracking or analytics of any kind. Close the tab and the data is gone.
