# Changelog

Version numbers are the script version on TradingView, not the Pine language version.

## 13.0 — 2026-11-28

Three more day/week boundary fixes found while auditing holiday sessions:

- Fix ORG on early-close days. The RTH close used to be read only from the 16:14 ET bar, which
  does not exist when CME closes early (Thanksgiving 13:00, Black Friday 13:15). The next ORG
  then reused an old close: the 27 Nov ORG ran from Wednesday's close (26081.5) instead of
  Thursday's (26228.75). The close is now taken from the last bar inside 09:30–16:15 ET, caught
  on the first bar after it, or on the next 09:30 bar for RTH-only charts.
- Fix FVGs forming across a mid-week halt. The session-break guard only knew `is_new_day`, which
  never fires on a merged holiday session, so the 13:00→18:00 ET reopening gap on 26 Nov counted
  as two bullish FVGs. Any gap between bars of at least 5 bars and 30 minutes now also blocks it.
- Fix the week boundary requiring a Sunday. `is_new_week` now follows the weekly bar like the
  weekly highs and lows do, so a week that reopens on a Monday still gets its NWOG, clears the
  NDOGs and clears the old ORG.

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
