# CSV Data Profiler

Live: https://csv-data-profiler-triisshs-projects.vercel.app

An in-browser CSV profiler by **Triissh Bangera** ([github.com/TRIISSH](https://github.com/TRIISSH)) - drop in a CSV and instantly see shape, types, missing values, distributions, correlations and a data-quality score. 100% client-side; files never leave your browser.

## Features
- Drag-drop, file picker, paste CSV; robust parser (quotes, CRLF, BOM, delimiter auto-detect).
- Three realistic sample datasets generated in code: sales orders, students, weather.
- Overview with quality-score ring/grade, rows/columns, missing %, duplicate rows, dataset size.
- Preview table (sticky header, type badges), column cards with search/type filters, histograms and top values.
- Column detail drawer: distribution chart, full stats, IQR outliers listed.
- Correlation heatmap with strongest pairs; data-quality issues list with severity badges.
- Export JSON report or standalone HTML report. Dark/light themes, responsive.

## Tech
Single self-contained `index.html`, inline CSS/vanilla JS, hand-rolled canvas charts, no libraries/CDN.

## Run
Open `index.html`, or `python3 -m http.server` in this folder.
