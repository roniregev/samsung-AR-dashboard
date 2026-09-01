# Forecast Pulse

A browser-based Samsung HA dashboard for reviewing REF and WM forecast accuracy by working week and segment.

## Run

Open `index.html` in Chrome or Edge. The default import method does not require file access:

1. Choose MAX or Newpan.
2. In the worksheet tab named `REF AR` (not `REF data`), select the complete data area, copy it, and paste it into Step 1.
3. Continue and repeat with `WM AR` (not `WM data`) in Step 2.
4. Select **Build dashboard**. Either REF or WM may be left blank when it is not needed.

The workbook option remains available as a fallback. It requires browser file access and an internet connection to load the Excel reader library.

## Expected workbook

The workbook should contain a sheet named `REF AR`, `WM AR`, or both. Each sheet should include:

- Year and working week
- Segment
- Actual
- Forecast made 4 weeks earlier
- Forecast made 8 weeks earlier
- Forecast made 12 weeks earlier

The included importer carries merged year/week values forward and converts WM segment `7KG+` to `7KG-`.

The WM segment list is data-driven and supports `Combo`, `Dryer`, `11KG+`, `10KG`, `9KG`, `8KG`, and `7KG-`. A blank or `-` Actual is missing; numeric `0` is a genuine Actual of zero units. Missing records are excluded from calculations and shown as gaps in charts.

For pasted data, select MAX or Newpan in Step 1. For workbook import, the customer is detected from the filename.

## Main calculation

Supplied A/R percentages are used as entered. When A/R is absent, the dashboard normally calculates `Forecast ÷ Actual`. Under the zero-forecast business rule, a positive Actual with Forecast `0` uses an effective forecast of `1` (`Actual ÷ 1`), so Actual `4` produces `400%`.

- Green: 90–110%
- Orange: 70–89.99% or 110.01–130%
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

Pasted cells and opened workbooks are processed locally in the browser and are not sent to a server.
