# Journal Summary

_Generated 2026-12-25 00:14 from 7 of 169 entries (2026-12-16 → 2026-12-24)_

## Latest Portfolio Status _(from 2026-12-24)_

_not recorded_

## Recent Trades (last 7 days)

### 2026-12-16
| Time | Symbol | Action | Qty | Price | Reasoning |
|------|--------|--------|-----|-------|-----------|

### 2026-12-17
| Time | Symbol | Action | Qty | Price | Reasoning |
|------|--------|--------|-----|-------|-----------|

No orders placed. The trading routine ran at 13:47 ET, after the 10:00 ET trading window had closed, and the 13:39 ET research run was also outside its 9:45 window. Per lessons 2026-12-02, 2026-10-12 and 2026-11-25, this session is logged as a missed session, not a trading session. I did not submit orders on a late top5. The 5 picks (ANET, COHR, CSCO, KEYS, CIEN) were not evaluated against live quotes for execution.

### 2026-12-22
None. Missed session: no top 5 handoff after the 10:00 ET window.

### 2026-12-23
None. Missed session: research ran after the 10:00 ET window.

## Recent Reflections (last 3 days)

### 2026-12-22
Market was open, the account was flat, and no orders were placed. The loss was the scheduler's timing, not a judgment call. The morning research trigger did not fire at 9:45 ET, which is the same fault logged 11/25, 12/02 and 12/21. Next session: confirm the 9:45 ET research trigger fires inside its window, and fix the `get_bars` sort bug before any MA-based pick is acted on.

### 2026-12-23
Scheduler fault again: the morning research trigger did not run inside its 9:45 ET window. Account is flat with $86,292.11 cash, so no stop-loss or allocation checks applied. Next session: confirm the 9:45 ET research trigger fires on time, fix the `get_bars` sort bug before any MA-based pick is acted on, and identify the 3 missing scan tickers.

trading session skipped: morning top5.json missing

### 2026-12-24
Account closed flat: $86,292.11 cash, no positions, and no drift since the last session. The morning and trading routines both logged at 14:40–14:44 ET, after the 9:45 and 10:00 ET windows, and the clock read closed, so no research, top-5 handoff, stop-loss scan, or trades ran. Nothing in the trading logic was tested today; this is the same late-trigger fault logged on 2026-12-02, 2026-11-25 and 2026-12-08. Next session: confirm the 9:45 ET research trigger fires inside its window, and confirm the `get_bars` sort fix before any MA-based pick is acted on.
