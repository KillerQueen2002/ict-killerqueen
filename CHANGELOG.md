# Changelog

Version numbers are the script version on TradingView, not the Pine language version.

## 10.0 — 2026-11-28

First version in git. What was already in place by then:

- Arrays: BSL/SSL, daily and weekly highs and lows, ATH, FVG, IFVG, NDOG, NWOG, order blocks,
  CISD, MSS, SMT
- Time levels: midnight open, opening range gap, four killzones, 18:00 ET day and week boundary
- 2022 Model signal path with a configurable checklist, 2R target and break even at 1R
- FVG bookkeeping reworked — dropped the dead `fvg_in_cl` state and replaced the `fvg_scan_from`
  watermark with an `fvg_open` array holding the indices of live FVGs
- Premium/Discount filter removed after it measured flat

Known issue: with `auto_ext` on, an FVG that price never trades back into stays alive forever and
keeps its box slot. Past `max_boxes_count = 500` Pine drops the oldest box with no warning.
