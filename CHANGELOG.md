# Changelog

Version numbers are the script version on TradingView, not the Pine language version.

## 12.0 — 2026-11-28

- Fix: the Asian high/low sweep could get stuck after a CME holiday. On Thanksgiving the
  Thursday session is merged into Friday's trade date, so there is no 18:00 ET day boundary,
  and the midnight boundary is skipped on purpose because the Asian session ends on that bar.
  The previous session's `asian_h_swept`/`asian_l_swept` flags then carried over and the new
  AL (26269 on 27 Nov) never showed `[sweep]`. A new Asian session now cleans up the previous
  one itself when nothing else did: unswept levels go back to normal liquidity, the old lines
  and labels are deleted, and both flags are reset. Normal days are unchanged.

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
