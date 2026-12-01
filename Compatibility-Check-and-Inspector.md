Dsu Extended provides two separate inspection layers: a **pre-install compatibility check** (works in all modes without root) and a **read-only GSI Inspector** for already-installed DSU partitions (requires root).

## Pre-install compatibility check

Before writing anything to `/data/gsi`, Dsu Extended inspects the selected image read-only and evaluates it against your device profile:

- **Device prerequisites:** Android API >= 29, Project Treble (`ro.treble.enabled`), Dynamic Partitions (`ro.boot.dynamic_partitions`), active DSU state (`ro.gsid.image_running` / `gsid.image_installed`), and bootloader lock state.
- **Image structure:** Rejects GPT disk images, `super.img`, `boot.img`, empty images, and ZIP archives missing `system.img`. Detects `ext4`, `erofs`, `f2fs`, sparse wrapping, and `gzip`/`xz`/`zip` compression.
- **Metadata extraction:** For seekable `ext4` images (including sparse `ext4`), reads the superblock, group descriptors, inodes, and `build.prop` directly without decompressing or walking the full image. For compressed or `erofs` streams, scans sequentially within a 20-second `ScanBudget` and stops as soon as the decision properties (`ro.build.version.sdk` and `ro.product.cpu.abi`) are found.
- **ABI & Android/VNDK compatibility:** Verifies CPU ABI against `Build.SUPPORTED_ABIS`, compares the GSI SDK level with the host device SDK and cross-version Treble support, and flags VNDK mismatches when both sides expose a version.
- **Storage & host data safety:** Calculates `rawImageSize + userdataSize + 256 MiB` and checks both available `/data` space and Android's `gsid` minimum free-space allocation threshold.

Results are grouped into **Blockers**, **Warnings**, **Info**, and **Passed** checks along with an overall verdict (`Compatible`, `Likely compatible`, `Risky`, or `Incompatible`). Anything the analyzer cannot prove within the time budget is explicitly flagged as a warning rather than assumed safe.

## Read-only GSI Inspector (Root)

Open the **Inspector** tab (requires Root, and DSU must not currently be running) to inspect an installed DSU partition:

- **Metadata view:** Reads `build.prop` from the installed backing image (`SDK`, `Android version`, `CPU ABI`, `VNDK`, `Security patch`, `Build fingerprint`, and `Treble` status).
- **File browser:** Mounts the backing image read-only (`-o ro,nodev,noatime` as `erofs` or `ext4`) and lets you browse directories safely (with path-traversal protection). `userdata` and `scratch` partitions are excluded from inspection.
- **Export file:** Copies any individual file out of the mounted read-only partition to a user-chosen SAF destination.

The temporary mount is automatically torn down when inspection completes or before any partition delete/discard operation.
