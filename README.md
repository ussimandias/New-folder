# Performance Measurement Scoring System — DAX Measure Library

A DAX measure library for Power BI that implements a structured performance scoring engine. It evaluates organizational metrics against targets and assigns color-coded performance ratings and point scores.

---

## Overview

Metrics are configured as either **increasing** (higher value = better) or **decreasing** (lower value = better). Each metric is evaluated against a Min, Target, and Max threshold, producing a color-coded performance band and a point score interpolated within that band.

---

## Data Model

| Table            | Key Columns                                                                                                                                                                                                                     |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ut_metric`      | `[ut_metric]`, `[ut_isincreasing]`, `[ut_isdecreasing]`, `[ut_isannual]`, `[ut_ismonthly]`, `[ut_isaverage]`, `[ut_issum]`, `[ut_isfixed]`, `[Min]`, `[Target]`, `[Max]`, `[ut_inputunitofmeasure]`, `[ut_outputunitofmeasure]` |
| `ut_metricentry` | `[ut_metric]`, `[ut_fiscalmonth]`, `[Numerator]`, `[Denominator]`                                                                                                                                                               |
| `ut_metriclink`  | `[ut_metric]`, `[ut_scorecard]`, `[Points]`                                                                                                                                                                                     |
| `ut_month`       | `[Fiscal Month Number]`                                                                                                                                                                                                         |

### Unit of Measure Values

- `0` = Percent
- `1` = Integer
- `2` = Decimal
- `3` = Currency

---

## Scoring System

### Performance Color Bands

| Color         | Increasing Condition        | Decreasing Condition |
| ------------- | --------------------------- | -------------------- |
| Dark Red Zero | YTD < 0 or YTD < 50% of Min | YTD > 150% of Min    |
| Dark Red      | YTD < 80% of Min            | YTD > 120% of Min    |
| Light Red     | YTD < Min                   | YTD > Min            |
| Yellow        | YTD < Target                | YTD > Target         |
| Light Green   | YTD < Max                   | YTD > Max            |
| Dark Green    | YTD >= Max                  | YTD <= Max           |
| Clear Zero    | No data entered             | No data entered      |

### Base Point Scale

| Band          | Base Points                  |
| ------------- | ---------------------------- |
| Dark Red Zero | 0% of Total Potential Points |
| Dark Red      | 20%                          |
| Light Red     | 40%                          |
| Yellow        | 60%                          |
| Light Green   | 80%                          |
| Dark Green    | 100%                         |

### Additional Points

Within each band (except Dark Red Zero and Dark Green), an additional **20% of Total Potential Points** is available, interpolated based on how far the YTD value sits within that band's range.

---

## Measures

### Core Building Blocks

- `Total Potential Points` — `SUM('ut_metriclink'[Points])`
- `YTD Value` — Calculates YTD based on frequency, calculation type, input structure, and unit conversion
- `YTD Min / YTD Target / YTD Max` — Pro-rated annual thresholds based on current fiscal month
- `Half Min`, `Min 80`, `Min 120`, `Min 150` — Derived threshold values

### Scoring

- `Base Points` — Points earned for reaching a color band
- `Points Earned - Increasing/Decreasing [Color]` — Per-band interpolated calculations
- `Points Earned` — Final master calculation combining base and additional points

### Display

- `Performance Color` — Returns the color band name
- `Color Code` — Hex color for conditional formatting
- `YTD Value Display` — Formatted value based on output unit type
- `Performance Status` — Combined color and points summary

### Validation

- `Data Validation` — Checks for missing or invalid data
- `Debug Info` — Outputs all key values for troubleshooting

---

## Files

| File                        | Description                         |
| --------------------------- | ----------------------------------- |
| `dax_measure_library_2.dax` | Main DAX measure library            |
| `Calculations.txt`          | Source business logic documentation |
