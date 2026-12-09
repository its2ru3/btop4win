# btop4win CPU analysis

Repo: `D:\dev\Cloned\btop4win`. Machine: i5-11300H, 4 cores / 8 threads, Windows 11.
This file is in the git-ignored `x64/` folder, so it is not in history.

## 1. Status

| Item | Status | Where |
|---|---|---|
| Per-process CPU% scale and denominator | Done, committed `fe9b96f` (master) | `btop_collect.cpp:~2093` (denominator), `~2254` (formula) |
| Top-graph total: floor → nearest | Done, committed `3942a5e` | `btop_collect.cpp:1319` |
| Collapse/expand: no forced reading; rebuild from last tick | Done, committed `3942a5e` | see §5 |
| Process sum ≠ top graph | Analysed. Causes A–D below. Fixes 2, 3 proposed, not applied | §4 |
| Fix 4 (lost time of new/exited processes) | Not applied (small effect) | §4 |
| WMI lag | Kept on purpose | §4 A |

Branch: `bug-fix` = `master` = `3942a5e`. Nothing pushed.

## 2. How btop reads CPU

- **Top graph** (`Cpu::collect`, `btop_collect.cpp` ~1267–1330): `NtQuerySystemInformation(SystemProcessorPerformanceInformation)` per core (idle, kernel, user, DPC, interrupt). Core busy % = Δbusy / Δtotal. Total = mean of cores. Runs first in the runner (`btop.cpp:337`).
- **Per process** (`Proc::collect`, ~2080–2295):
  - Denominator: `GetSystemTimes` → `kernel + user` (kernel includes idle), i.e. total capacity of all cores.
  - Numerator: `OpenProcess(PROCESS_QUERY_INFORMATION)` + `GetProcessTimes` → kernel + user. If the open fails, WMI `Win32_Process` supplies the times (background thread, one cycle behind).
  - `cpu_p = 100 × Δprocess / Δcapacity` (× cores in per-core mode), rounded to 0.1.
- **Runner order** (`btop.cpp`): Cpu (337) → Mem (357) → Net (377) → Proc (397). Readings are taken at different moments.

## 3. Decisions and reasons

| Decision | Reason |
|---|---|
| Denominator = `kernel + user` (capacity), not `kernel − idle + user` (busy) | Busy-time denominator gave a share of busy time: ~10 at light load, ~1 at full load. Measured. |
| Compute in double, no `/10` | Integer division truncated, and `/10` shifted the decimal. |
| Round the top total to nearest | Floor reads up to 1 point low. Per-core values already round. |
| Keep WMI as fallback, lag included | Only source for processes btop can't open. The lag is a side effect, not a goal. |
| Collapse/expand: no full collection, rebuild from last tick | The forced collection used a window of a few ms; scheduler-tick counters then read 0 or a whole tick, causing spikes. |
| Store own values (`mem_own`, `cpu_p_own`, `cpu_c_own`) and rebuild totals from them | Lets totals be recomputed on any pass without double-adding. |
| Keep `filter_found++` on full passes only | Counter is reset only on full passes; incrementing on tree-only passes would overcount. |
| Don't apply fixes 2–4 yet | Waiting for your go-ahead (fix 2 and 3 are cheap; 4 is small). |

## 4. Process sum vs top graph

Your report: per-process sum ÷ 8 (per-core mode) differs from the top graph, sometimes higher, sometimes lower, by up to ~10 points. Single-core runs differ less, but not consistently. You also tried elevated PowerShell: same mismatch.

| Cause | Evidence | Effect | Status |
|---|---|---|---|
| **A. WMI fallback** for processes btop can't open (`btop_collect.cpp:2125` open; `2127`, `2220`, `2247` WMI requests) | Unelevated: 135 of 191 processes denied `OpenProcess(QUERY_INFORMATION)`; 56 opened. Elevated: you saw the same mismatch, so some still fall back (protected processes stay closed even when elevated). | Those rows are one cycle behind the top graph. Direction depends on load change. | Kept on purpose (you asked). |
| **B. Sampling skew** | Denominator read at start of `Proc::collect`; each process read later in the loop. Full pass over 191 processes took ~52 ms (PowerShell). | Error ≈ load change × (skew ÷ tick). Several points during fast load changes. | Fix 2 proposed (read denominator again after the pass, average the two). |
| **C. DPC/interrupt counted differently** (see §6) | Exact: `GetSystemTimes` kernel = SPPI kernel − (DPC + interrupt), diff 1,406,250 = 156,250 + 1,250,000 (100 ns units, 2 s). Top graph adds DPC and interrupt on top (`btop_collect.cpp:1278–1319`). | ~1–2 points at this load; more under DPC-heavy load. | Fix 3 proposed (one definition for both sides). |
| **D. Time never attributed**: process exits mid-tick, new process's first slice lost (`cpu_t` set on first sight, `btop_collect.cpp:~2251`), `System` (pid 4) usually unreadable | Code reading. | Sum runs low, more with many short-lived processes. | Fix 4 not applied. |
| **E. Top total floored** | Code, was line 1319. | Up to 1 point low. | **Done** (`3942a5e`). |
| **F. Display only**: visible rows only, collapsed children hidden, rounding to 0.1 | Code. | Only matters when adding by hand. | Not a bug. |

### Proposed fixes (not applied)

- **Fix 2 (skew):** take `GetSystemTimes` before and after the process pass and use the mean as the denominator. Halves the skew. Full fix needs per-process timestamps.
- **Fix 3 (DPC/ISR):** use one definition on both sides. Simplest: take the top-graph total from SPPI `kernel + user` (kernel already contains DPC/ISR) and drop the separate DPC/ISR terms; the process denominator then uses the same SPPI figure.
- **Fix 4 (lost time):** on first sight of a process, use the previous tick's end as its start; keep an exited process's last value for one tick.
- **Future, to remove A:** read times from `NtQuerySystemInformation(SystemProcessInformation)` in one call. No handles needed, protected processes included. Not planned while WMI is kept.

## 5. Collapse/expand (done, `3942a5e`)

**Before:** `+`, `-`, `space` set `no_update = false` (`btop_input.cpp:379–381`), forcing a full `Proc::collect` immediately. Its window was the time since the last tick, often a few ms. Process and system CPU counters move in ~15 ms steps, so readings spiked (bump) and the next tick looked different again (drop). Aggregation was also skipped on `no_update` passes (`btop_collect.cpp:1947`).

**Now:**
1. `btop_input.cpp:381`: no `no_update = false` for `+`, `-`, `space`. The tree is rebuilt from the last tick.
2. `btop_collect.cpp:2386`: tree rebuild also runs when `collapse != -1 or expand != -1`.
3. `btop_collect.cpp:2289`: after each full collection, copy current values to `mem_own`, `cpu_p_own`, `cpu_c_own` (`btop_shared.hpp:261–262`).
4. `btop_collect.cpp:1938`: each pass starts a node from its own values before adding children, so repeated passes don't accumulate.
5. `btop_collect.cpp:1952`: aggregation runs on `no_update` passes too. `1958`: `filter_found` only on full passes.

**Tested:** scratch copy with tree view on, 14 real key presses (`+ - space` and arrows). No crash, no errors logged. **Not tested:** what the screen shows. Please check: collapse `wininit` with a 1 s tick; the parent should equal its own value plus its children's values from the previous tick.

## 6. DPC, interrupts and sampling skew (explained)

- **Interrupt (ISR):** when a device (network card, disk, USB) needs the CPU, it raises a hardware interrupt. Windows runs a short handler for it, the ISR. That time counts as kernel time but not as any process's time.
- **DPC (Deferred Procedure Call):** the ISR hands bulk work to a DPC, which runs at a lower priority and also counts as kernel time, again not against a process.
- So DPC and interrupt time is real CPU use that sits outside every process. Measured here: 0.9% of capacity (1.41 M of about 163 M units over 2 s).
- **Why it matters:** if the top graph and the process denominator count this time differently, the two percentages drift apart, more when DPC is high.
- **Sampling skew:** btop reads the denominator first, then each process's time one at a time. A pass over ~200 processes takes tens of milliseconds, so the last process is read tens of ms after the first. If the system's load changes in that window, that process's share comes out too high or too low. This is why the mismatch goes both ways and changes from tick to tick.

## 7. Original repo issues (aristocratos/btop4win)

Status from code reading. GPU issues excluded.

| # | Title | Status | Note |
|---|---|---|---|
| 22 | Per-process CPU too low | Fixed in part | Scale and denominator (`fe9b96f`). Skew, DPC and WMI remain (§4). |
| 54 | MemB rises for collapsed trees | Fixed (`2a79e78`) | Per-tick reset. Collapse path further fixed (`3942a5e`). Not runtime-tested on wininit. |
| 73 | Terminate dialog wrong name | Confirmed, open | `btop_menu.cpp:799–802`: PID uses `selected_pid == 0`, name uses `show_detailed`. Use one condition. |
| 62 | Clock wrong with parked cores | Confirmed, open | `get_cpuHz` reads only `ppinfo[0]`. Pick the first valid core. |
| 9 | Ctrl+[ should act as Esc | Confirmed, open | `btop_input.cpp`: char 0x1B dropped by `c > 32`. Map to `escape`. |
| 15 | README themes link | Confirmed, open | `README.md:140`. Point to this repo. |
| 31 | Drives mounted to folders not shown | Confirmed, open | `GetLogicalDrives` lists letters only. Use `FindFirstVolumeW` / `GetVolumePathNamesForVolumeNameW`. |
| 67 | WinGet config in Links folder | Likely | `btop.cpp:544`. Resolve with `fs::canonical` / `GetFinalPathNameByHandleW`. Needs WinGet install to check. |
| 29 | Tree wrong branch with one child | Likely | Descendants always draw `│` (`btop_collect.cpp:~1960`). Needs screenshot. |
| 48 | `Mem:: key not found` | Unconfirmed | Likely `.at()` on `io_graphs` (`btop_draw.cpp:~918`). |
| 13 | Mem headline duplicated | Unconfirmed | `btop_draw.cpp:834–844`. Needs screenshot. |
| 26 | Only C0 graph in multi-core | Unconfirmed | Needs screenshot or log. |
| 69 | Input not captured on Win10 | Unconfirmed | Needs `--debug` log. |
| 51, 18 | Crash at start | Unconfirmed | Old logs. |
| 71, 30, 28 | LHM issues | External | LibreHardwareMonitor side. |
| 40, 34 | Braille / display | Docs | Graph-symbol setting. |
| 63, 3, 32, 11, 6, 2, 1 | Old crashes and config | Closed | Maintainer closed. Not re-verified. |
| 46, 45, 49, 38, 56–59 | Questions, AV, packaging | Not code | — |

## 8. Tests

- Build: Release and Debug x64, v145, from `3942a5e` working tree. Clean.
- Smoke: Release runs with `--debug`, no errors.
- Key test: scratch copy (outside repo) with tree view, 14 key presses, no errors.
- Math: replica of btop's formulas on real busy loops (8 loops: sum ≈ 93 vs top 100; old formula sum ≈ 9).
- **Not run:** btop's own screen; the elevated run by me (you reported it); WinGet path; a long soak run.
- The repo has no test suite and no CI workflows.

## 9. Git

- `fe9b96f` Fix per-process CPU% scale and denominator (message amended to drop co-author line).
- `3942a5e` Round top CPU total and rebuild collapsed totals from last tick.
- `bug-fix` reset to `master`. Old `8a47d0a` was never pushed.
