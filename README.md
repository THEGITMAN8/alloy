# Alloy

A small menu-bar hardware monitor for Apple Silicon Macs.

I built Alloy because Activity Monitor felt thin on my Mac mini. On my Windows PC I leaned on HWiNFO and NZXT CAM, and on the Mac I liked Stats by exelban. I wanted something in between: quick numbers in the menu bar, and a proper dashboard when I want to dig in.

![Overview](docs/overview.png)

## What it does

- **Menu-bar readouts.** CPU, memory and GPU live in the menu bar. Pick what shows and in what order.
- **Quick popover.** Click the menu-bar item for CPU, memory and GPU dials with temperatures.
- **Overview dashboard.** One window with CPU, memory, GPU, disk and network at a glance.
- **CPU, memory and GPU detail.** Live charts from 1 minute to 24 hours, with min, average and max.
- **Temperatures and fans.** CPU, GPU and SoC sensors, plus fan speed on Macs that have a fan.
- **Disk and network.** Disk usage and live download and upload speeds.
- **Per-app usage.** See which apps are using CPU and memory, with helpers grouped under their app.
- **Stored history.** Readings are saved locally, so the 24 hour view is there when you come back.
- **Themes.** Six built-in themes (Native, Telemetry, Calm, Midnight, Ember, Mono), accent colors, light, dark or auto, and your own custom themes.
- **Alerts.** Optional notifications when CPU, memory, GPU or temperature stays high.
- **CSV export.** Export your stored history as a CSV file.

<p>
  <img src="docs/popover.png" alt="Menu-bar popover" width="340">
  <img src="docs/alerts.png" alt="Alerts settings" width="340">
</p>

![Toolbar](docs/toolbar.png)

## Requirements

- macOS 14 Sonoma or later
- A Mac with Apple Silicon (arm64)

## Install

1. Download `Alloy-3.7.dmg` from the [latest release](../../releases/latest).
2. Open the DMG and drag Alloy into Applications.
3. Open Alloy from Applications.

Alloy is signed with a Developer ID and notarized by Apple, so it opens without security warnings.

## Version

3.7 (build 370) is the final release.
