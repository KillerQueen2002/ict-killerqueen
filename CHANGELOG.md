# Changelog

Version numbers are the script version on TradingView, not the Pine language version.

## 39.0 — 2026-12-03

IOFED and Mohark boxes now use their colours from Settings. The background was only painted on the
last bar for FVGs still in `fvg_open`; an FVG that expired (after `ext` bars, auto extend off) left
that list but kept its box, so it stayed in the plain FVG colour (43/43 labelled boxes on 3/12).
The colour is now set when the IOFED/Mohark candle appears. Turning "Hiển thị IOFED"/"Hiển thị
Mohark" off resets every such box, expired ones included. 101 inputs matched by name.

## 38.0 — 2026-12-03

New PDA: Mohark, a sibling of IOFED.

- A live FVG gets a closed candle whose wick fills the whole gap (touching the far edge counts) or
  pierces through it, while the whole body stays outside on the near side. Bullish FVG:
  `low <= bot` and `min(open, close) > top`; bearish mirrored.
- Same lifecycle as IOFED: lost for good once any candle closes its body into the gap. An FVG
  already marked IOFED that later gets a Mohark candle turns into Mohark.
- IOFED now needs the wick strictly inside the gap (`low > bot`); touching the far edge is Mohark.
- Text `𝑴𝑶𝑯𝑨𝑹𝑲` in the box like IOFED. New inputs "Màu Mohark" (under "Màu 1st FVG") and
  "Hiển thị Mohark" (under "Hiển thị IOFED"); 101 inputs matched by name after deploy.
- Drawing only: checklist, alerts and the strategy are unchanged.
- Checked: bullish FVG 25870.5–25881.75 (25/11 13:36 ET), 13:39 candle low 25868.75, body above
  25898.5 ⇒ Mohark. The user's IOFED example (26326.75–26340.75, 27/11) is still IOFED.

## 37.0 — 2026-12-01

New alert: sweep of a session level or Daily/Weekly [old].

- When a bar closes after sweeping Asian, London, NY AM or NY Lunch H/L, or Daily/Weekly H/L [old],
  the dynamic `alert()` fires a message such as `🟡 SWEEP 𝑫𝒂𝒊𝒍𝒚 𝑯 [old] [sweep] | MNQ1! 1m`,
  then `Quét BSL → canh Short | Cực trị … | Close …`. It uses the same Discord JSON, tag and
  prefix settings as the model alerts.
- Not reported: levels that expired unswept and became normal BSL/SSL, ATH, plain swing BSL/SSL.
- New input "Báo sweep mức phiên/Daily/Weekly" (group Discord Alert, on by default, under
  "Tiền tố message"). It does not depend on "Nguồn alert" or "Báo LONG / SHORT"; "Bật alert()
  động" must be on. 99 inputs matched by name after deploy.
- A TradingView alert pins the script version, so the alert has to be created again ("Any alert()
  function call") on 37.0 or later to receive these messages.

## 36.0 — 2026-12-01

The "2022 Model" row of the checklist no longer hangs on after the model's stop is hit. On 1/12
it kept showing "2022 Model (1m) (Short)" for hours after price had run from about 27140 to 27495,
because the name is only cleared by a new sweep plus a new CISD in the opposite direction, and that
rally had no sell-side sweep.

- The row is hidden once price trades past the model's stop: the swept high (Short) or low (Long)
  of its setup, the same level the alert and strategy use as SL. It shows again when a new 2022
  setup is recognised.
- Display only: `m22_ok`, alerts and the strategy are unchanged (clearing `m22_ok` itself would
  let it latch again on the next bar and fire a duplicate signal).
- Checked: today's stale Short row is gone; on 30/11 at 02:30 ET (live setup) the row still shows
  with Weekly H sweep, −MSS, −BB, −FVG. 98 inputs, 0 differences.

## 35.0 — 2026-12-01

Weekly and Daily labels no longer sit on top of each other. Since 31.0 both end at the same column,
so when a Weekly [current] level equals a Daily level the two texts overlapped (seen on 1/12: the
day's high 27495 was also the week's high).

- Daily labels keep their sides: [current] H below the line, L above; [old] H above, L below.
- Weekly [current] keeps its default side (H below, L above) and flips to the other side on the
  last bar only when it sits on the same price as a Daily label on that side. Checked on 1/12:
  Weekly H [current] 27495 now above / Daily H [current] below; Weekly L [current] 26768.25 above /
  Daily L [old] below.
- 34.0 was an intermediate save that flipped Weekly [current] for good; that created a new overlap
  with Daily L [old] and was replaced by the rule above. Drawing only; 98 inputs, 0 differences.

## 33.0 — 2026-12-01

Fix: SMT stopped appearing for days. Case found by the user on 1/12: bullish SMT 09:40 → 10:15 ET
(MNQ higher low 27140.5 → 27154.25, MES lower low 7369.25 → 7359.5) was never drawn.

- Cause. Two flags allowed only one +SMT and one −SMT at a time: after drawing one, no new SMT of
  that side could be drawn until the existing one was invalidated. An old +SMT at 26130.5 and an old
  −SMT at 27838 were never broken by price, so they blocked every new SMT.
- Fix. The flags are gone. A new SMT is drawn for every new diverging pivot pair; only the same
  pair is never drawn twice (the bar of the last drawn pivot is remembered). Invalidation still
  removes an SMT when price breaks its extreme, but no longer wipes the pivot memory, so it cannot
  erase an SMT that is forming at the same time.
- After deploy the chart shows the missing +SMT at 27140.5 plus two more that had been blocked
  (26568.75, 26964.75). Same change in the strategy (36.0 → 37.0); it only affects trades when
  "Cần SMT" is ticked. Inputs: 98 indicator and 90 strategy, 0 differences.

## 32.0 — 2026-12-01

Fix: runtime error RE10026 ("Bar index value of the x2 argument is too far from the current bar
index") at the IOFED code, which stopped the whole indicator on a chart with a long history.

- Cause. With auto-extend on, an FVG box's right edge is only moved on the last bar, so during the
  historical pass `box.get_right()` still holds the edge from the bar the gap formed. When an FVG
  gained or lost IOFED more than 10,000 bars later, its CE line was set to that old edge (bar 5140
  while on bar 15731). Present since 25.0; it only showed once the new chart instance loaded enough
  history.
- Fix. When auto-extend is on, the box edge is moved to `bar_index + fvg_ext` right before the CE
  line is set, in both places (IOFED gained, IOFED lost). With auto-extend off an FVG lives at most
  `ext` bars (≤ 500), so that path was already safe.
- All 98 inputs matched after deploy; the instance updated to 32.0 by itself.

## 31.0 — 2026-12-01

One right edge for lines and gaps. Every line, label and gap now ends at `bar_index + line_ext`
(`line_ext` = `cisd_ext` = 20 bars), the same column as normal BSL/SSL lines. Versions 28.0–30.0 were
intermediate saves (28.0 also stretched CISD/BB; the user asked to keep those as they were).

- Session levels (Asian, London, NY AM, NY Lunch) and Daily H/L used to stop at the current bar;
  they now run to the shared edge.
- Weekly H/L used to run 40 bars past the current bar so its label would not touch Daily's; it now
  uses the shared edge too (labels can overlap when Daily and Weekly sit on the same price).
- CISD and BB are unchanged: they keep a fixed end 20 bars after they formed.
- ATH, NDOG, NWOG, ORG and Midnight Open used the "Extend sang phải" input (50 bars); they now use
  the shared edge. That input only sets the FVG lifetime when auto-extend is off.
- FVG, IFVG and 1st FVG already ended there. MSS, SMT and the pts bracket still end where they
  formed. `line_ext` is not an input, so no `in_N` id moved.
- Deploy: the chart instance stopped following new saves (the editor offered "Add to chart"), so it
  was replaced with a fresh one (`91GsSz`) and all 98 inputs were restored by name (0 differences).

## 27.0 — 2026-12-01

New PDA: 1st FVG and 1st FVG Monday.

- Rule. The first FVG of the day (bullish or bearish, at least `min_gap` like a normal FVG) whose
  first candle opens at 09:30 ET or later and whose third candle opens before 16:00 ET, all on the
  same day. On Monday it is the "1st FVG Monday". Only on timeframes of 15 minutes or less.
- It gets its own box on top of the normal FVG, with its own colour. The box is never removed by a
  fill or an inversion and always extends to `bar_index + fvg_ext`. The normal FVG/IFVG underneath
  keeps its usual life cycle.
- 1st FVG is removed when a new trading day starts (18:00 ET); 1st FVG Monday stays all week and is
  removed when a new week starts.
- Look. Text `𝟏𝒔𝒕 𝑭𝑽𝑮` / `𝟏𝒔𝒕 𝑭𝑽𝑮 𝑴𝒐𝒏𝒅𝒂𝒚` inside the box, right-aligned, vertically centred,
  size small, black, as for IOFED.
- Settings: "Màu 1st FVG" (under "Màu IOFED", default #FFB300 at 70% transparency) and "Hiển thị
  1st FVG" (under "Hiển thị IOFED"). All 98 inputs matched the snapshot by name after deploy.
- Drawing only: no checklist, alert or strategy change.
- Checked on the chart: 30/11 bullish 09:34 27033.75–27070.75 (Monday), 1/12 bearish 09:32
  27209.5–27227.

## 26.0 — 2026-12-01

Fix: MSS was missed when price kept pushing a few bars past the sweep before turning. Case found by
the user on 30/11: Weekly H 27144 swept at 01:30 ET, real −MSS at 27129 (swing low 01:46, broken by
the 02:02 close) never drew.

- Before. The MSS target was chosen once, on the sweep bar, from the last short-term swing already
  confirmed before the sweep (here 27072.25, far below). It expired as soon as a close went past
  the high/low of the sweep bar alone (01:31 closed 0.25 above it), while the setup stayed alive.
- (1) While the setup is alive and has not fired an MSS yet, every short-term swing (`mss_lb` = 5)
  confirmed after the sweep bar replaces the target. Still only levels not yet taken by the close.
  One MSS per setup; hunting stops when the range closes, flips or a new sweep starts a new setup.
- (2) The expiry level and the MSS invalidation level follow the true extreme since the sweep bar
  (highest high after a BSL sweep, lowest low after an SSL sweep) instead of the sweep bar alone.
- Same change in the strategy (35.0 → 36.0). The STDV leg's fib 1 now sits on that true extreme.
  More MSS and more 2022 Model setups are expected, so backtest numbers change. No new inputs;
  96 indicator and 90 strategy inputs matched the snapshot after deploy.

## 25.0 — 2026-11-30

New PDA: IOFED (institutional order flow entry drill), a branch of FVG. Versions 17.0–24.0 were
intermediate saves while the rule and the look were settled with the user; 25.0 is the result.

- Rule. A live FVG (not yet an IFVG) gets IOFED when price comes back with a rejection candle: the
  wick goes into the gap but not past the far edge, and the whole body stays outside on the near
  side (bullish FVG: low within [bottom, top], open and close above the top; bearish mirrored).
  Only closed bars count, starting after the three candles that form the gap.
- IOFED only holds while no candle closes its body into the gap, before or after the rejection
  candle, including a close through it (which turns the FVG into an IFVG). Once a body gets in,
  that FVG loses IOFED for good: the text is cleared, the CE line runs full length again and the
  box goes back to the FVG colour.
- Look. The text `𝑰𝑶𝑭𝑬𝑫` is written inside the box, right-aligned, vertically centred, size
  small, black. The CE line stops `IOFED_CE_GAP` (8) bars before the right edge to leave room for
  the text; with auto-extend the text and CE follow the moving right edge. The box takes its own
  background colour.
- Settings: "Hiển thị IOFED" (under "Hiển thị IFVG") and "Màu IOFED" (under "Màu IFVG", default
  #808080 at 75% transparency). Turning IOFED off draws those FVGs as plain FVGs. Both FVG toggles
  and the display filter hide the text with the box.
- The two inputs sit in the middle of the list, which shifts the `in_N` ids of later inputs.
  TradingView 3.5.1 kept every value by name: all 96 inputs on the chart instance matched the
  snapshot taken before the move. Drawing only; strategy, alerts and checklist are unchanged.

## 16.0 — 2026-11-29

- With "Tự động extend đến khi bị fill" on, FVG and IFVG boxes (and their CE line) now end at
  `bar_index + cisd_ext` (20 bars), the same right edge as the regular BSL/SSL lines. Before they
  ran to `bar_index + ext` (the "Extend sang phải (gap)" input, 50 on the chart), 30 bars past
  the liquidity lines. NDOG, NWOG, ORG and Midnight Open still use `ext`. With auto-extend off,
  `ext` is still the FVG lifetime and nothing changes.
- Drawing only: fill, IFVG and checklist logic are untouched. Settings on the chart instance
  checked after deploy: 94 inputs, no difference.

## 15.0 — 2026-11-28

- Detection now waits for the bar to close. On a live bar the script ran on every tick, so FVGs
  showed up before the third candle closed (and could vanish if price filled the gap before the
  close), and sweep tags, MSS, CISD, BB and checklist ticks appeared on a wick touch mid-bar.
  All detection now reads `cf_open/cf_high/cf_low/cf_close`, which are `na` until
  `barstate.isconfirmed`. Pine rolls back everything done on an open bar, so the real
  calculation happens once, at the close. The chart and checklist now match the strategy and the
  alerts, which already ran on bar close.
- Real prices are kept where they have to be: ATH and SMT (`request.security`), the pts ruler
  that follows live price, the `MDL ENTRY` plot, the live display filters (`vf_near`,
  `vf_near_box`), `al_msg`, and the chain helpers `bull/bear/find_cisd_chain/find_bb_chain`.
  Those helpers read history inside a conditionally called function, where Pine does not keep a
  user variable's history. They only run from `handle_sweep`, which already waits for the close.
- History is unchanged: before and after on MNQ1! 1m both give 61 labels, 101 lines and 35 boxes,
  with no difference. Trade-off: running levels such as Daily H/L current trail by at most one
  bar.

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
