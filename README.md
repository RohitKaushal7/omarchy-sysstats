# omarchy-sysstats

**Every chip, one glance.** CPU, GPU, NPU, memory and disk for the
[Omarchy](https://omarchy.org/) shell bar: two quiet meters up top, and the
whole machine one click away.

![The sysstats panel](preview.png)

Omarchy 4 ships no first-party system-stats widget. `omarchy.monitor` is
brightness and display controls, despite the name, so this fills the gap the
old Waybar `cpu` and `memory` modules used to, and goes past them: modern
laptops have a GPU and an NPU doing real work, and now you can see it.

- **GPU and NPU gauges.** Load on the outer arc, clock against the chip's
  maximum on the inner one. 30% busy at the floor clock is idling; 30% at full
  clock is not, and the gauge shows the difference.
- **One graph for every chip.** CPU as a filled area, GPU dashed and NPU
  dotted on top, in your theme's colours.
- **A bar icon that tells you when it matters.** CPU and memory meters, plus a
  thin line above them when the GPU or NPU gets busy or the disk runs low.
- **Cheap.** About 15 ms of CPU every two seconds, no root, no daemons, and
  nothing written to disk.

## On the bar

Two level meters, CPU on the left and memory on the right, and no text.
Numbers on a 26px bar compete with the clock and rarely match the size of
anything around them, so the figures live in the panel. Hover for a one-line
summary.

A 2px line appears over the meters while a chip is busy: cyan for the GPU,
magenta for the NPU, split one segment per meter when both are. Busy means
above a limit you set ([`gpuAlertAt`, `npuAlertAt`](#settings)). The NPU's
defaults to any activity at all, since nothing on a desktop uses it by
accident.

The same line carries a low-disk mark in the theme's urgent colour while free
space on the chosen mount is under the smaller of 10 GB and 5% of the disk: 10
GB on anything over 200 GB, 3.2 GB on a 64 GB eMMC. It stays until free space
is a tenth over that floor, so a disk on the edge does not blink, and the
tooltip names the mount while it shows. Marks share the line in the order GPU,
NPU, disk.

The line sits in the bar's spare height, so the meters never move when it
comes and goes.

If the figures stop arriving, the bar stops showing them rather than freezing
on the last ones. After three intervals with no fresh CPU and memory reading,
both meters empty to their bare tracks and the tooltip says *CPU and memory not
responding*; after three with no fresh GPU and NPU reading, their marks leave
the line.

The meters fill along a gamma curve rather than a straight line. Idle machines
sit in the bottom fifth of the scale, where a 13px track cannot separate 10%
from 25%; the curve spends more of the track on the range values actually
occupy and still tops out at 100%. It is a glanceable indicator, not a linear
readout. The panel carries exact numbers.

## In the panel

- **System**: CPU load and model, and a graph of the last 48 samples with the
  GPU and NPU traced over the CPU. A chip that has done nothing in that window
  draws no line.
- **Cores**: per-core activity with the CPU package temperature and the load
  average alongside. On hybrid Intel chips the cores are labelled `P0` and `E4`
  rather than by bare index. The grid wraps past eight and balances, so 12
  cores go 6+6 rather than 8+4. While the chip is slowing itself down for heat,
  the header adds *throttled N%*: the share of the last 30 seconds spent
  throttled, shown only from 1% so a lone burst does not flash it.
- **Accelerators**: a gauge per GPU and NPU, with the model, media-engine load
  and clock for the GPU, and clock and memory for the NPU. An NPU that has
  powered down dims and reads *asleep* rather than a misleading 0%. Machines
  without one simply leave the column out. On a hybrid laptop the GPUs are
  labelled *iGPU* and *dGPU*, the header says which one drives the screens,
  and the dGPU's *APPS* row names what is holding it open (see
  [Hybrid laptops](#hybrid-laptops)).
- **Capacity**: memory and the chosen mount side by side. The memory bar is
  split: solid for what apps hold, dim for cache the kernel will hand back on
  demand. The disk side leads with free space, as `df` reports it, so the
  figure already allows for space the filesystem holds back. Swap sits under
  memory; used of total, and read and write rates, sit under the disk. A mount
  that does not exist reads *unavailable*, and one that stops answering, such
  as a hung network share, reads *not responding*, rather than either keeping
  old figures.
- **Power draw**: on battery, the footer leads with what the whole laptop is
  drawing, such as *11 W on battery*. That is the battery's discharge rate,
  taken from UPower (the same source as Omarchy's power panel), so it costs
  nothing to read and updates as often as UPower does. On AC there is no figure: a plugged-in battery reports 0 W or
  its charge rate, neither of which is what the machine uses. Power for each
  chip is not shown for the CPU or iGPU: Intel's and AMD's energy counters are
  root-only. An awake NVIDIA GPU shows its own (see below).

The same goes for every figure that stops arriving: three intervals without a
fresh one and it reads as *not responding* or an em dash, never as the last
number it had. CPU, memory, load and disk rates go together, and GPU, NPU, CPU
temperature and throttling together. Free space keeps its own check: *not
responding* once `df` has had 3.5 seconds without answering. When readings
come back, the first one only sets the base the next is measured against, so
a stall never ends in a false spike, and the graph starts over rather than
joining the readings either side of the gap.

Press Enter, or click *Open btop* in the footer, for per-process detail.
Click *Disk usage* to open [disktree](https://github.com/tobi/disktree),
Omarchy's disk space treemap. It starts with its own defaults, on your home
directory, and any other mount can be picked from its window. Without
disktree, the chosen mount opens in a floating terminal instead (see below).

Click the bar widget to open the panel. It registers as a normal bar panel, so
`SUPER + CTRL + <n>` opens it by position and Tab moves between it and its
neighbours. Meters, graph, cores and bars tint together: base foreground below
`warnAt`, ramping to the theme's urgent colour by `criticalAt`, so a value
resting on a threshold does not strobe.

## GPU and NPU support

| Hardware | Driver | Shown |
|---|---|---|
| Intel Arc and Xe graphics, Lunar Lake and later | `xe` | Load, media load, clock. Tested on an Arc 140V |
| Older Intel integrated graphics | `i915` | Load and clock. Untested |
| AMD Radeon | `amdgpu` | Load only, no clock arc. Untested |
| NVIDIA | `nvidia` | Load, clock, power and temperature from `nvidia-smi`, only while the GPU is already awake. Asleep: *off*, and the share of the last minute it was awake |
| NVIDIA | `nouveau` | Awake or asleep, and the share of the last minute it was awake |
| Intel NPU, Meteor Lake and later | `intel_vpu` | Load, clock, memory. Tested on Lunar Lake |

**GPU load** is the share of time the graphics engine was awake rather than in
its sleep state. It tracks real load closely without the elevated permissions
the GPU's performance counters need, or the cost of walking every process's
GPU accounting.

**The bar's GPU limit uses work**, not load: load scaled by clock against the
chip's maximum. Desktop compositing keeps a GPU awake much of the time with
many tiny jobs at its floor clock; video, games and compute make its firmware
raise the clock. Work tells the two apart where load alone cannot. On a
120Hz HiDPI laptop panel, compositing alone can reach about half the GPU's
work, so raise `gpuAlertAt` there if the line shows too often.

A GPU that has been powered down is never read. On a discrete GPU, reading it
would wake it and cost more battery than the widget is worth.

### Hybrid laptops

A laptop with Intel or AMD graphics in the CPU and a discrete GPU beside it
gets a gauge for each. Each GPU is labelled *iGPU* or *dGPU* where the plugin can
tell: NVIDIA's are discrete, Intel's integrated GPU always sits at PCI address
`00:02.0`, and AMD's are labelled only as the other half of such a pair.
Otherwise they read *GPU0*, *GPU1*, by card number.

- **Which GPU shows the picture.** The section header reads *DISPLAY iGPU*,
  *DISPLAY dGPU* or *DISPLAY iGPU + dGPU*, from the outputs each GPU has
  lit. On many gaming laptops the HDMI port is wired to the dGPU, so plugging
  in a monitor wakes it for as long as the monitor is on. *DISPLAY dGPU* with
  only the built-in screen means the laptop's GPU switch (MUX) is in discrete
  mode.
- **NVIDIA load without waking it.** NVIDIA's driver publishes no load in
  sysfs, and `nvidia-smi`, the only way to ask, wakes a sleeping GPU and
  keeps an idle one awake. So it is asked only while the GPU is already
  awake, and its runtime power state is checked again right before. One
  that drives a screen can never sleep, and is asked every interval. One
  that drives none and reads 0% is left alone for 30 seconds, long enough
  for the driver to put it to sleep if nothing else wants it; if it is still
  awake after that, something else is keeping it so, and it is asked again.
  While asleep, or awake with no reading yet, it shows *on* or *off*: its
  arc and *AWAKE* figure are the share of the last minute it spent awake,
  and an *off* dGPU dims like a sleeping NPU. Without `nvidia-smi`
  (`nvidia-utils`), or with `nouveau`, that is all it shows.
- **What keeps the dGPU awake.** While the panel is open, the dGPU's cell
  swaps its second row for *APPS*: the first process holding it open and how
  many more, such as *cs2 +9*. Hover it for the full list, GPU clients first,
  then any process holding only its display node, such as the compositor,
  marked *display only*. A dGPU sleeps only
  once nothing holds it, so this is the list to check when the battery drains
  faster than it should. It covers your own processes only: other users',
  root's included, are not visible without privileges. A child process can
  inherit an open GPU file from its parent and hold the GPU without using it,
  so a shell or `git` can show up here.

## Install

```bash
omarchy plugin add https://github.com/RohitKaushal7/omarchy-sysstats.git --enable
```

Then place it wherever you like on the bar:

```bash
omarchy bar move dev.reuk.sysstats --section right --before omarchy.power
```

Plugins run as unsandboxed code inside `omarchy-shell`. Read `Panel.qml` before
enabling it. It is a single file with no build step.

## Remove

```bash
omarchy plugin remove dev.reuk.sysstats
```

That deletes `~/.config/omarchy/plugins/dev.reuk.sysstats/` and drops the widget
from the bar. Nothing else is left behind: the plugin writes no files, no state
and no configuration of its own, and it installs no services. The only package it
can install is `disktree-bin`, and only if you accept the offer described below. If
you added a layout entry by hand, remove it from `bar.layout` in
`~/.config/omarchy/shell.json`.

## Settings

Change them from the bar's widget settings, or with `omarchy bar set`:

```bash
omarchy bar set dev.reuk.sysstats gpuAlertAt 65 --json
omarchy bar set dev.reuk.sysstats mount /home
```

They live on the widget's entry in `~/.config/omarchy/shell.json`:

```json
{ "id": "dev.reuk.sysstats", "interval": 2, "mount": "/", "warnAt": 60, "criticalAt": 85, "gpuAlertAt": 50, "npuAlertAt": 0 }
```

| Key | Default | What it does |
|-----|---------|--------------|
| `interval` | `2` | Seconds between samples |
| `mount` | `"/"` | Mount point reported in the capacity row |
| `warnAt` | `60` | Percent at which meters start tinting |
| `criticalAt` | `85` | Percent at which meters reach the urgent colour |
| `gpuAlertAt` | `50` | Show the bar's GPU line while GPU work is above this percent |
| `npuAlertAt` | `0` | Show the bar's NPU line while NPU load is above this percent. `0` marks any activity |

## What it reads, and what it does not

No network, no services, and nothing is written anywhere. Nothing is installed
and no privileges are used unless you accept the `disktree-bin` offer below, which
runs `omarchy-pkg-add disktree-bin` (pacman, which asks for your password).

Every sample runs three short-lived `sh` processes, each on its own so that
one that hangs cannot hold back the others:

- The sampler reads `/proc/stat`, `/proc/meminfo`, `/proc/loadavg`,
  `/proc/cpuinfo` and `/proc/diskstats`: CPU, memory, load and disk rates.
- The device probe reads GPU, NPU and CPU sensor files from sysfs with the
  `read` builtin, so it starts nothing further. These go through drivers, and
  a driver read that stalls stops only these figures.
- The disk probe runs `df` for the chosen mount under a two-second `timeout`.
  A `df` stuck in uninterruptible I/O, as on a hung network mount, outlives
  even that, so each probe is its own process and holds up only its own mount:
  choosing another mount reads it straight away. A stuck mount is not asked
  again until its probe returns, and no more than four probes are ever
  waiting at once.

While a sampler or device probe is still running, the next one is skipped, and
three intervals without a fresh result mark its figures as not responding (see
[In the panel](#in-the-panel)). A result that arrives after that is thrown
away, since what it read may be long out of date.

The device probe reads:

- `xe`: `tile*/gt*/gtidle/idle_residency_ms` and `freq0/cur_freq`, `rp0_freq`
- `i915`: `gt/gt0/rc6_residency_ms`, `gt_cur_freq_mhz`, `gt_RP0_freq_mhz`
- `amdgpu`: `gpu_busy_percent`
- every GPU, asleep or not: `power/runtime_status`, `runtime_active_time` and
  `runtime_suspended_time`, which the kernel's power management keeps without
  touching the device, and the `status` and `enabled` of its DRM connectors,
  which DRM answers from cached state
- `intel_vpu`: `npu_busy_time_us`, `npu_current_frequency_mhz`,
  `npu_max_frequency_mhz`, `npu_memory_utilization`
- temperature: `temp1_input` of the `coretemp`, `k10temp` or `zenpower` hwmon
  device. ACPI, embedded-controller and NVMe sensors are left alone: each read
  costs milliseconds, and an NVMe read can wake the drive.
- throttling: `cpu0/thermal_throttle/package_throttle_total_time_ms`, Intel only

On a machine with an NVIDIA GPU, a fourth process asks `nvidia-smi` for
utilization, temperature, power draw and clock, under a 3-second timeout,
only for a GPU that is awake (see [Hybrid laptops](#hybrid-laptops)).

While the panel is open on a hybrid laptop, a fifth process runs each
interval: `find` over `/proc/*/fd` for links to `/dev/dri/*` and
`/dev/nvidia[0-9]*`, plus each match's `/proc/<pid>/comm`. It reads only the
links, never the devices, so a sleeping dGPU stays asleep. It costs about
15 ms and runs only while the panel is open.

Each sample uses only `coreutils`, `awk` and `grep`, all part of a base Arch
install, plus `findutils` for the app list. Devices are named once at startup
from `pci.ids` (`hwdata`, also part of base), looked up with the vendor and
device ids in sysfs. Not with `lspci`: it reads each device's PCI config
space, and the kernel wakes a device from its deepest sleep (D3cold, where a
laptop's NVIDIA GPU rests) to answer that.
`btop` is needed only if you open it. *Disk usage* opens `disktree`, which
current Omarchy installs. Without it, a floating terminal runs
[`dua`](https://github.com/Byron/dua-cli), `gdu` or `ncdu`, whichever you have,
and offers to install `disktree-bin` if none is.

A whole sample costs about 15 ms of CPU, the device probe about 2 ms of
that. `/proc` is read through a subprocess rather than a `FileView` because
procfs reports `st_size` 0, which size-based readers mishandle. Deltas are
computed in QML, so no sampling sleep is needed, and rates divide by the change
in `/proc/uptime` rather than the timer interval, so a late tick reports the
time that actually passed. Disk throughput sums whole block devices only, so
partitions are not counted twice.

Memory and storage are reported in GiB, labelled GB, the same convention
`free -h` and `btop` use. A 32 GB machine reads about 30.8.

## License

MIT, see [LICENSE](LICENSE).
