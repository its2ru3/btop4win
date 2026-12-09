# WMI, sampling skew and DPC/interrupts (btop4win)

Branch `wmi-process-refactor`, based on `bug-fix` (commit `3942a5e`). Test branch only, not for merge into `origin/master`.

## 1. Simple explanations

### What is WMI?
Windows Management Instrumentation is a built-in system information service. A helper process (`WmiPrvSE.exe`) keeps a live list of every process with its CPU time, memory and other values. Any program can ask for the list through a COM API.

- Asking is slow compared with reading one process directly: one query returns every process, and the helper builds that list each time.
- Results are a snapshot from the moment of the query, so they are always a little behind "now".

### What is sampling skew?
CPU% for a process is:

    process CPU time used in the window / total CPU capacity in the same window

Both numbers have to be measured over the same window. If the denominator (total capacity) is read at one moment and the process times are read one by one over the next few tens of milliseconds, the two describe slightly different windows. When load changes during that gap, processes read late get a share that is too high or too low. The error changes from tick to tick and goes both ways, which is why the list sum and the top graph disagreed by up to ~10 points.

**Fix (skew):** sample the total capacity before and after the process pass and use the average. That centres the denominator on the middle of the pass.

### What are DPC and interrupts?
- **Interrupt (ISR):** when a device (network card, disk, USB) needs the CPU, Windows runs a short handler, the Interrupt Service Routine.
- **DPC (Deferred Procedure Call):** the ISR hands bulk work to a DPC, which runs at lower priority.
- Both count as **kernel time**, but not against any process. On this machine they were about 0.9% of total capacity over a 2-second sample.
- If the top graph and the process denominator count this time differently, the two percentages drift apart, more so under heavy DPC load.

`GetSystemTimes` kernel time already includes DPC and interrupt time. The top graph added DPC and interrupt on top, which counted it twice on one side. This was not changed in this branch (see section 4).

### Why was CPU% in the list different from the top graph?
Causes, most to least important (from `x64` analysis notes, now in this file):

| Cause | Effect | Status here |
|---|---|---|
| A. WMI fallback for processes btop could not open | those rows one cycle behind | **Changed**: WMI is now the source for all processes |
| B. Sampling skew | errors of several points during load changes | **Fixed** by averaging the capacity sample |
| C. DPC/interrupt counted differently | 1–2 points, more under DPC load | Not changed |
| D. Time never attributed (exits, new processes) | sum runs low | Not changed |
| E. Top total floored | up to 1 point low | Fixed earlier (`3942a5e`) |

## 2. Questions and answers

**Does WMI take longer to report CPU usage?**
Yes. Process CPU% and memory now come from the WMI snapshot taken at the end of the previous tick, so they are one refresh interval behind the top graph, plus the query time. Before this change only the processes btop could not open were behind. To remove the lag, the query would have to run synchronously inside `Proc::collect`, which blocks the UI for the query duration on every tick. Not done.

**Will btop be more resource-heavy?**
Probably yes, mostly in `WmiPrvSE.exe`. Each cycle now reads properties for every process (~187 on the test machine) instead of only those that needed them. One full `Get-CimInstance Win32_Process` query timed at 71–190 ms, average 96 ms, on the test machine. That includes PowerShell overhead, so the native COM path in btop should be cheaper. This was not measured. Removing the per-process handle calls offsets some of the cost. To measure, read the `*WMI` row in the debug box (see section 5).

**Now btop does not need to open processes by itself?**
For CPU times, memory and start time, correct. For new processes, btop still opens each one once to read the owner name (`OpenProcessToken`). WMI's `Win32_Process` has no owner property. Getting it needs a per-process `GetOwner` method call. Not changed; a decision for later.

## 3. What changed

Base: `bug-fix` at `3942a5e`. Only `src/btop_collect.cpp` changed. Line numbers refer to the file after this commit.

### 3.1 Skew fix (WMI capacity sample)
- `src/btop_collect.cpp:719–733`: new `Proc::WMIcputimes` (capacity stored with the snapshot) and helper `get_cpu_capacity()` (`GetSystemTimes` kernel + user).
- `src/btop_collect.cpp:750`: `cap_start` sampled before the process query in `WMICollect`.
- `src/btop_collect.cpp:840` and `:844`: `cap_end` sampled after the query, then `WMIcputimes = (cap_start + cap_end) / 2` stored with the same lock and swap as `WMIList`.

How to apply it by hand: sample capacity before and after the expensive read, store the average beside the data it describes, and use that stored value as the denominator.

### 3.2 Read process CPU and memory from WMI only
- `src/btop_collect.cpp:2110`: `Proc::collect` takes `cputimes = WMIcputimes` instead of calling `GetSystemTimes` itself. The existing `WMImutex` lock already covers the whole function, so no new lock was added.
- `src/btop_collect.cpp:2154`: `OpenProcess` moved into the cache block, so it runs only for new processes (owner name).
- `src/btop_collect.cpp:2216–2244`: memory (`PrivatePageCount`), start time and CPU times (`KernelModeTime + UserModeTime`) are read from `WMIList` only if the pid is in the snapshot. The `pHandle` checks and the old GetProcessMemoryInfo / GetProcessTimes calls were removed. The `cpu_t != 0` guard is kept (`:2242`).
- `src/btop_collect.cpp:2259`: every pid is pushed to `WMI_requests`, so the WMI thread refreshes all processes each cycle. The per-process `wmi_request` flag was removed.

### 3.3 Start-time timezone fix
- `src/btop_collect.cpp:2233–2234`: WMI `CreationDate` (`yyyymmddHHMMSS.mmmmmm+UUU`) is local time. The `+UUU` offset (minutes) is now subtracted to get UTC, matching `GetSystemTimeAsFileTime`. Without this, elapsed time and cumulative CPU (`cpu_c`) were off by the UTC offset.

### 3.4 Files
- `Notes/wmi-notes.md`: this file.
- `Notes/last_messages.md`: deleted (its content is in section 2 and above).

## 4. Not changed (still open)
- DPC/interrupt double count (cause C). Proposed: use one definition on both sides, taking the top-graph total from SPPI `kernel + user`.
- Lost time for new and exited processes (cause D).
- Owner name still needs a process handle for new processes.
- Lag of one refresh interval for all process rows.
- First two ticks show 0 memory and CPU% until WMI has data.

## 5. Debug mode

Run from the build folder:

    D:\dev\Cloned\btop4win\x64\Release\btop4win.exe --debug

- **Debug box:** a box titled "debug" in the top-left. It lists each box with **Collect us** (time to collect) and **Draw us** (time to draw) in microseconds. A `*WMI` row shows how long the last WMI process query took (`Proc::WMItimer`).
- **Log file:** `btop.log` next to `btop.conf` in the config folder. For the local build that is `x64\Release\btop.log`. In debug mode it logs at DEBUG level, starting with "Starting in DEBUG mode!".

## 6. Tests done
- Release x64 build, MSBuild v145: `Build succeeded`, 0 errors.
- Smoke run with `--debug` for 12 seconds: no errors or exceptions in `btop.log`.
- WMI query timing: see section 2.
- **Not done:** looking at the on-screen numbers, a long soak run, and a native timing of the WMI thread.
