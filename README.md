# Forecast Pulse

A browser-based Samsung HA dashboard for reviewing REF and WM forecast accuracy by working week and segment.

## Run

Open `index.html` in Chrome or Edge, then drag an Excel workbook into the upload window. An internet connection is required to load the Excel reader library.

## Expected workbook

The workbook should contain a sheet named `REF AR`, `WM AR`, or both. Each sheet should include:

- Year and working week
- Segment
- Actual
- Forecast made 4 weeks earlier
- Forecast made 8 weeks earlier
- Forecast made 12 weeks earlier

The included importer carries merged year/week values forward and converts WM segment `7KG+` to `7KG-`.

## Main calculation

`Accuracy Rate = Forecast ÷ Actual`

- Green: 93–100.99%
- Orange: 85–92.99% or 101–110%
- Red: outside those ranges

Values above 100% represent over-forecasting; values below 100% represent under-forecasting.

## Features

- Separate REF and WM views
- Custom start/end working-week range
- Segment, year, and forecast-horizon filters
- 4W, 8W, and 12W forecast comparison
- Exception, convergence, direction, heatmap, and momentum diagnostics
- Sortable weekly detail with multi-segment selection
- Filtered CSV export

Uploaded files are processed locally in the browser and are not sent to a server.
