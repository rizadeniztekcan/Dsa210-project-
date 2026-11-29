# Daily Steps, Daily Patterns

**DSA 210 — Introduction to Data Science Course Project**

## Overview

This project explores how my recorded daily walking activity varies across weekdays, weekends, and longer periods. Using my personal Apple Health step-count history, I aim to understand whether differences between weekdays and weekends remain consistent over time, rather than simply reporting my average step count.

## Research questions

1. How do my recorded daily step counts differ between weekdays and weekends?
2. Is this difference consistent across months and years, or does it change over time?
3. How sensitive are the observed patterns to incomplete days, unusually high or low counts, and the choice of recording source?

The primary comparison will examine the difference in average daily steps between weekdays and weekends. No direction is assumed in advance. Any additional patterns discovered during exploration will be identified as exploratory findings.

## Data

The source is my personal Apple Health XML export. Preliminary extraction identified step-count records spanning **February 1, 2023 to November 26, 2026**, covering 1,395 calendar dates. This is the available export period, not yet the final analysis sample.

The export contains multiple recording sources. Their daily totals have been kept separate in an initial spreadsheet to avoid adding overlapping phone and watch measurements. Source ownership and suitability will be confirmed before inclusion in the analysis.

The planned analysis dataset will contain:

| Variable | Description |
| --- | --- |
| Date | Calendar date used to aggregate records |
| Recorded steps | Daily step count for the selected, documented source |
| Day of week | Monday through Sunday |
| Day type | Weekday or weekend |
| Month and year | Calendar grouping for comparisons over time |
| Record count | Number of underlying measurements for that day |
| Quality flag | Missing, partial, or otherwise questionable observations |

## Planned methods

1. **Prepare the data:** extract step-count records, verify source ownership, check duplicates and overlapping measurements, and document date and timezone handling. Records crossing midnight will receive explicit treatment.
2. **Assess data quality:** distinguish missing observations from recorded zeros, identify partial boundary days, and review unusual values without automatically deleting them.
3. **Explore patterns:** use summary statistics, time-series plots, distributions, and weekday/weekend comparisons within months and years.
4. **Evaluate the main comparison:** report the magnitude and uncertainty of the weekday/weekend difference. Daily records come from one person and may be serially dependent, so a standard independent-samples test will not be applied without checking its assumptions. A suitable method accounting for temporal dependence, such as resampling weekly blocks, will be considered.
5. **Check robustness:** compare results across suitable recording sources and alternative treatments of questionable days, then present the conclusions and limitations.

## Limitations

Recorded steps are not a complete measure of physical activity: a phone may not be carried throughout the day, and recording devices or habits may change. The observations are from one person and are not a random sample of a wider population. Any findings will describe my recorded activity, will not establish causation, and will not be presented as medical conclusions.

## Privacy and reproducibility

The full Apple Health export will remain private because it contains information unrelated to this project. Only verified personal step data needed for the analysis will be considered for publication, with personal device names and other identifiers removed. Exact timestamps and unrelated health records will not be published.

The final repository is planned to include data-preparation code, an analysis notebook, a data dictionary, dependency information, and figures with a concise report. Any shared dataset will be reviewed for privacy first, and any transformations affecting reproducibility will be documented.

## Current progress

- [x] Obtain the Apple Health export.
- [x] Extract step-count records into a preliminary spreadsheet, keeping sources separate.
- [x] Define the initial research questions.
- [ ] Verify recording sources and finalize data-cleaning decisions.
- [ ] Prepare the analysis dataset and reproducible processing code.
- [ ] Complete exploratory analysis and the primary comparison.
- [ ] Publish findings, limitations, and presentation materials.

**Status:** Initial project setup. Statistical analysis and final conclusions are not yet complete. This README will be updated as the project develops.
