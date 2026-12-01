## GSI-only logs

Unlike generic logcat dumps, Dsu Extended filters live installation logs and saved snapshots to lines relevant to DSU and GSI subsystems:

- **Always-kept tags:** `gsid`, `DynamicSystemService`, `DynamicSystemInstallationService`, `DynSystemInstallationService`, `gsi_tool`, `DsuExtended`, `LogcatDiagnostic`, `DSUInstaller`, `PrivilegedService`, and compatibility checker tags.
- **Keyword-filtered tags:** Lines from `init`, `vold`, `system_server`, and kernel logs mentioning `gsid`, `dsu`, `dm-verity`, `vbmeta`, `avb`, `super partition`, `loopback`, `/data/gsi`, `avc: denied`, `sepolicy`, `mount failed`, `ext4`, `f2fs`, `kernel panic`, or block I/O errors.

From the **Logs** tab you can:

- Capture a **GSI Snapshot** containing DSU system properties, filtered `logcat`, `/data/gsi` listing (root), filtered `dmesg` (root), `/proc/last_kmsg` (root), `/sys/fs/pstore` (root), and buffered app events.
- Rename, inspect, delete, or export a `.zip` diagnostic bundle (`filtered-logcat.txt`, `app-events.txt`, and `config-snapshot.txt`) for issue reports.

## Common errors and fixes

### `realpath failed: Permission denied` (SD card SELinux denial)
- **Cause:** SELinux blocks `gsid` from probing or allocating when an external SD card is mounted.
- **Fix:** Enable **Unmount SD card** in Settings and retry, or remove the SD card during installation.

### `is below the minimum threshold of ...`
- **Cause:** Free space on `/data` after DSU allocation would drop below Android's `gsid` minimum free-space threshold (typically 40% on older builds or device-configured `ro.gsid.min_alloc_fraction`).
- **Fix:** Free up internal storage or reduce the requested DSU **Userdata size**.

### `read failed: No such file or directory` mentioning `f2fs`
- **Cause:** Certain OEM kernels expose F2FS sysfs nodes under `f2fs_dev` instead of `f2fs`, which stock `gsid` does not expect.
- **Fix:** Use a custom `gsid` Magisk module with the `f2fs_dev` fallback patch, or a kernel that registers standard `f2fs` sysfs paths.

### `File is too fragmented` (512 extents limit on Android 10)
- **Cause:** Android 10's `gsid` enforces a strict 512-extent limit for backing files on fragmented `/data` partitions.
- **Fix:** Free up a larger contiguous block of space, reboot, and retry — or use a Magisk module that raises the `gsid` extent limit.

### `avb_slot_verify` / `dm-verity` verification failed
- **Cause:** Android Verified Boot rejected the unsigned/custom GSI image.
- **Fix:** With an unlocked bootloader, flash a disabled `vbmeta` image via fastboot:
  ```sh
  fastboot flash vbmeta vbmeta_disabled.img --disable-verity --disable-verification
  ```

### `We are already running in DynamicSystem`
- **Cause:** You attempted to install or inspect a DSU while currently booted inside a DSU session.
- **Fix:** Reboot back into your host OS first, then discard the previous DSU and install the new image.

### Image compatibility check shows "Scan incomplete"
- **Cause:** Sequential scanning of a large compressed (`.gz`/`.xz`) or `erofs` image hit the 20-second `ScanBudget` before finding `build.prop`.
- **Fix:** This is a warning, not a hard blocker. Verify your GSI's target Android version and CPU ABI manually from its download page before proceeding, or unpack to a seekable raw `.img` for instant `ext4` metadata reading.
