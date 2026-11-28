# ICT all for one

A TradingView indicator that marks up the ICT price delivery arrays I trade from, and alerts when
a 2022 Model setup completes. Pine Script v6, one file.

## Install

Open the Pine Editor on TradingView, paste `src/ict_killerqueen.pine`, save it, add it to the chart.

The script sits close to the drawing limits (`max_boxes_count = 500`), so when a chart gets
unreadable, switch arrays off in the display filter group instead of shortening the lookback.

Dynamic `alert()` calls need a paid TradingView plan. Webhook URLs are not in the source — Pine
cannot make HTTP requests, so the URL belongs in the Notifications tab when you create the alert.

## What it draws

Liquidity — BSL/SSL, daily and weekly highs and lows, all time high.

Gaps — FVG, IFVG, new day opening gap, new week opening gap.

Structure — order blocks, CISD, MSS.

Correlation — SMT against a second symbol.

Time — midnight open, opening range gap, the four killzones.

Sweeps are watched on the Asian, London, NY AM and NY Lunch session extremes, plus daily, weekly,
ATH and ordinary BSL/SSL levels.

## 2022 Model

The signal path is sweep, then range and checklist, then an FVG with MSS confirmation, then entry
with stop, a 2R target and break even at 1R. Each leg of the checklist can be required or ignored
from the settings, so the model is configurable rather than fixed.

## Notes for editing

Pine numbers inputs by their position in the file (`in_0`, `in_1`, and so on). Inserting an input
in the middle shifts every id after it and silently resets saved settings on charts already
running the script, so new inputs go at the end of their group.

`archive/` holds older copies of the script and is not tracked.
