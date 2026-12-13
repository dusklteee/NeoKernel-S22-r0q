# Changelog

All notable changes to NeoKernel for the Galaxy S22 (Snapdragon) are documented here.

## [1.0 Beta] — 2026-12-13

First public build. `uname` reports `5.10.248-NeoKernel-1.0-beta-SuSFS`.

Built on **ZeroX v1.1** with ZeroX's own config and compiler, so everything it
brought (BORE, BBRv3, multi-gen LRU, Boeffla wakelock blocker, ThinLTO) is kept.

### Root & hiding
- **KernelSU-Next `3.4.2`**, built into the kernel.
- **SuSFS `2.3.0`** as a loadable module built against this exact kernel,
  shipped in its own zip (`NeoKernel-S22-SuSFS-1.0-beta.zip`) and loaded at boot by
  a KernelSU module. It loads before other modules' scripts, so the SuSFS Manager
  WebUI finds it ready. A failed boot after loading it turns the loader off on the
  next boot instead of looping.
- **Baseband Guard** updated to the current upstream.

### Thermal
- **Fixed CPU throttling that never released.** The nine gold/prime sensors share
  one cooling device (`thermal-cluster-1-2`), and the stock step-wise governor
  derived each zone's next state from that shared device, so no zone could go
  below "the highest of the others minus one". After the first throttle, gold and
  prime stayed capped at 1324 / 1728 MHz with the CPU back at 50 °C. Each zone now
  steps down from its own state once it's below its trip.
- Throttling on the way up is unchanged (85 °C trip, stock emergency trips and LMH).

### Other
- Kernel-side **BTI is disabled**: the SuSFS module calls kernel functions that
  ThinLTO left without BTI landing pads, which crashed the phone on load.

### Managers
- KernelSU-Next Manager [`3.4.2`](https://github.com/KernelSU-Next/KernelSU-Next/releases/tag/v3.4.2)
- [SuSFS Manager (latest)](https://github.com/sidex15/susfs4ksu-module/releases/latest) — tested with `v1.5.2-R28`

### Notes
- Tested on SM-S901E running One UI 9 (Android 17). AOSP-based ROMs are untested.
