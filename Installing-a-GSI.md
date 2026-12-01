## Supported image formats

Dsu Extended accepts the following image formats:

| Format | Built-in installer (Root) | System DSU / Shizuku / ADB | Notes |
| :--- | :--- | :--- | :--- |
| **`.img`** (raw or Android sparse) | Streamed directly | Compressed to `.img.gz` in workspace | Supports `ext4` and `erofs` system images |
| **`.img.gz` / `.gzip`** | Unpacked to `.img`, then streamed | Passed directly to DSU | For `.gz` > 3 GiB, uncompressed size is counted in memory without writing to flash |
| **`.img.xz`** | Unpacked to `.img`, then streamed | Unpacked to `.img`, then packed to `.img.gz` | Requires free workspace space equal to the unpacked `.img` |
| **`.zip`** (DSU package) | Streamed entry-by-entry | Passed directly to DSU | Installs supported partition images (`system.img`, `product.img`, etc.); skips `boot`, `vbmeta`, `userdata`, `dtbo`, `super_empty`, `system_other`, `scratch` |

Images that contain a full disk partition table (GPT), a `super.img` dynamic partition container, or an Android `boot.img` (`ANDROID!` header) are rejected by the compatibility checker because DSU only installs logical system/product partitions.

## Configuration options

- **Userdata size:** Sets the virtual userdata partition size allocated for the GSI (default is 2 GiB). Larger values allow installing more apps inside the DSU, at the cost of `/data` free space on your host OS.
- **Image size override (optional):** Normally detected automatically from the file, sparse header, or GZIP footer. Only specify this manually if the source stream does not report an accurate uncompressed size.
- **Unmount SD card:** Temporarily unmounts external/public SD card volumes for 30 seconds when starting the system DSU service. Enable this if `gsid` fails with a `Permission denied` SELinux error when an SD card is inserted.

## Installation lifecycle

1. **Pre-install compatibility check:** Runs read-only analysis of the selected image before any data is written. Canceling at the report sheet cleans up temporary files and aborts cleanly.
2. **Preparation:** Unpacks/recompresses the image if required by the active privilege mode.
3. **Installation:** Writes the userdata and system partitions via `IDynamicSystemService` (built-in root mode) or `com.android.dynsystem` (Shizuku/Dhizuku/ADB mode). If an installation is interrupted or fails mid-write in built-in mode, the incomplete DSU slot is automatically aborted and rolled back.
4. **Reboot:** Once finished, reboot into the DSU from the Home screen, notification, or widget.
