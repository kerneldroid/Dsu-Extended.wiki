Dsu Extended supports five operation modes depending on what privileges are available on your device.

## Mode comparison

| Mode | Built-in installer (`IDynamicSystemService`) | System DSU app (`VerificationActivity`) | Partition Manager | Read-only GSI Inspector | One-tap Reboot / Discard |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Root** | Yes (optional) | Yes | Yes | Yes | Yes |
| **Shizuku (root)** | Yes | Yes | Yes | Yes | Yes |
| **Shizuku (ADB / shell)** | No | Yes | No | No | Limited |
| **Dhizuku** | No | Yes | No | No | Limited |
| **ADB (unprivileged)** | No | Via generated script | No | No | Via `adb shell gsi_tool` |

## Why Root unlocks extra features

Android's `IDynamicSystemService` and `IGsiService` (`gsid`) require `MANAGE_DYNAMIC_SYSTEM` (a `signature`-level permission) and direct access to `/data/gsi` and block devices.

- **Root (UID 0)** can call `IDynamicSystemService` directly, stream sparse/raw images via `SharedMemory` (`ashmem`) without recompressing `.img` to `.img.gz`, manage backing images in `/data/gsi`, and mount installed partitions read-only (`ro,nodev,noatime`) in the GSI Inspector.
- **Shizuku / Nightzuku running as ADB shell (UID 2000)** holds `INSTALL_DYNAMIC_SYSTEM`, which allows enabling the DSU feature flag and launching `com.android.dynsystem/.VerificationActivity` directly without a PC, while Android's built-in DSU service handles the actual write.
- **ADB mode** requires no privileged daemon on the phone. Dsu Extended prepares the image in your workspace folder and writes an `install` shell script to the app's external files directory. Run the shown `adb shell sh ...` command from a computer to launch the system DSU installer.

## Built-in installer vs. System DSU installer

When running with Root, you can toggle **Use built-in installer** in **Settings**:

- **Enabled (default for Root):** Streams `.img` or `.zip` directly into `IDynamicSystemService` via shared memory. Faster and avoids creating an extra `.img.gz` copy.
- **Disabled:** Delegates installation to Android's stock `com.android.dynsystem` service (the same pipeline used by Shizuku/ADB modes). Useful if a device's OEM ROM behaves better with the stock DSU service.
