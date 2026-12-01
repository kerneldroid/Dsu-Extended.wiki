## 1. Install the app

Download the latest APK from [Dsu Extended Releases](https://github.com/kerneldroid/Dsu-Extended/releases/latest) and install it on a device running Android 10 (API 29) or later.

## 2. Grant workspace folder access

On first launch, **Dsu Extended** asks you to select a writable directory via Android's Storage Access Framework (SAF). The app creates a `workspace_dsuextended` subfolder inside that directory to hold temporary unpacked or recompressed `.img.gz` files and generated ADB scripts.

- Avoid selecting the root of internal storage (`/storage/emulated/0`), which Android restricts on modern versions. Pick a dedicated folder such as `Downloads/DSU`.
- If you later delete that folder or restore the app from backup, re-grant storage access from the setup card on the Home screen.

## 3. Check privilege mode

Dsu Extended automatically detects the highest privilege level available:

- **Root:** Approve the superuser prompt from your root manager (Magisk, KernelSU, APatch).
- **Shizuku / Nightzuku:** Start your Shizuku-compatible service (see the [Nightzuku setup guide](https://github.com/kerneldroid/Nightzuku/wiki/Getting-Started)) and grant Dsu Extended permission.
- **Dhizuku:** Grant device-owner delegation if you use Dhizuku.
- **ADB:** No elevated app permission required; Dsu Extended prepares the image and generates a shell script (`install`) that you run via `adb shell`.

## 4. Verify device readiness

Before installing a GSI, verify:

1. **Dynamic partitions** are supported (`getprop ro.boot.dynamic_partitions` returns `true`).
2. **You are not already booted into a DSU** (`ro.gsid.image_running` is not `1`).
3. **No previous DSU slot is occupying space** — if one exists, discard it from the Home screen or Partitions tab before installing a new image.
4. **Sufficient free storage** is available on `/data` (GSI uncompressed size + chosen userdata size + safety margin).
