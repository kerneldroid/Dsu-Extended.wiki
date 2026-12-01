**Dsu Extended** is an Android app for installing, inspecting, and managing Generic System Images (GSIs) through Android's Dynamic System Updates (DSU) framework without wiping your host OS or user data.

## Requirements

- **Android 10 (API 29) or later**
- **Project Treble** enabled (`ro.treble.enabled=true`)
- **Dynamic partitions** enabled (`ro.boot.dynamic_partitions=true`)
- Sufficient free space on `/data` for the GSI system image, DSU userdata allocation, and Android's `gsid` free-space reserve
- **Unlocked bootloader** (strongly recommended; locked bootloaders generally reject unsigned or third-party GSIs under AVB/dm-verity)

## User guide

- [Getting started](Getting-Started) — Install the APK, grant workspace storage access, and verify device readiness.
- [Privilege modes](Privilege-Modes) — Compare Root, Shizuku / Nightzuku, Dhizuku, System App, and ADB script modes.
- [Installing a GSI](Installing-a-GSI) — Supported image containers, userdata sizing, preparation pipeline, and installation options.
- [Compatibility check & inspector](Compatibility-Check-and-Inspector) — Pre-install read-only compatibility checks and root-only mounted partition inspection.
- [Partition manager & boot safety](Partition-Manager-and-Boot-Safety) — Manage DSU backing images, use the home-screen widget, and understand one-shot vs sticky boot modes.
- [Logs & troubleshooting](Logs-and-Troubleshooting) — Capture GSI-only logs and resolve common `gsid`, SELinux, F2FS, and AVB errors.
