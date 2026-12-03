# PeakScan

**Scientific tool** · started 11 November 2026 · Python

### From a printed spectrum to labelled peaks.

Reads a printed IR or UV-Vis spectrum from a scan, calibrates the axes, digitises the curve and labels the peaks, with accuracy measured on a sealed test set.

## The problem

Labs have decades of spectra on paper and in PDFs. Reading peak positions off them by hand is slow, and easy to get wrong.

## Screenshots

![The PeakScan window: an infrared spectrum with labelled peaks such as 1725 and 1280 wavenumbers, a calibration panel, and a table of peak positions and transmittance on the right.](screenshots/01-peaks-and-table.webp)
*Peaks found and listed with their wavenumbers*

![The PeakScan window with an amber warning box saying two peaks are saturated, and the peak table below it; the spectrum on the left has a pink threshold line at 50.](screenshots/02-saturated-peak-warning.webp)
*PeakScan flags a peak whose tip is cut off flat*

![A slightly skewed grey scan of a printed infrared spectrum with a blue frame fitted to its axes and green boxes marking the tick labels that agree; the side panel reports 13 of 13 labels agree.](screenshots/03-automatic-calibration.webp)
*Automatic axis calibration on a noisy scan*

![A faint scanned infrared spectrum with a blue frame, orange tick marks, green boxes around the axis labels and a legend at the bottom left explaining the colours.](screenshots/04-calibration-overlay.webp)
*Calibration overlay used to check the fit*

## What it does

- **Reads the scan.** Finds the plot frame and reads the axis labels from a photo, scan or PDF page, or loads JCAMP-DX and CSV directly.
- **Calibrates, and checks itself.** Calibrates both axes and draws the fit over the scan. If an axis can't be read, it says so and asks, instead of guessing.
- **Finds and labels peaks.** Set a threshold, get a table of peaks. Add a missed one with a click that snaps to the curve, or delete one.
- **Accuracy you can quote.** Scored on a sealed test set the builder agents never see, over tens of thousands of generated sheets.

## How it works

**Scan** (photo, PDF or file) → **Calibrate** (both axes, checked) → **Trace** (the curve) → **Label** (peaks and table)

## Under the hood

PeakScan is a desktop tool for the chemistry lab. You give it a photo or scan of a printed spectrum; it finds the plot frame, reads the axis labels, calibrates both axes, traces the curve and finds and labels the peaks. It also reads JCAMP-DX and CSV files directly, and parses all 2,086 Chemotion JCAMP files.

The interesting part is the measurement. Accuracy is scored on a training set and on a sealed held-out set that the builder agents never see, across tens of thousands of generated sheets. Every result carries its calibration and its warnings, and the tool refuses to guess when an axis can't be read.

## By the numbers

| | |
|---|---|
| **~83k** | lines of Python, incl. tests |
| **824** | commits |
| **2,086** | public JCAMP files parsed |
| **39,177** | sheets in the last full run |

## What's next

IR functional-group assignment, UV-Vis calculations, then NMR.

## About this repository

This is a public showcase. The source code lives in a private repository; this repo shows what the project delivers: screenshots, sample outputs and release notes.

More on the project: [https://portfolio.mat2s.com/projects/peakscan/](https://portfolio.mat2s.com/projects/peakscan/)

Built by Mat ([GitHub](https://github.com/mat-1-0)). All rights reserved unless a LICENSE file says otherwise.
