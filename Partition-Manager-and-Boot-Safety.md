## Partition Manager (Root)

The **Partitions** tab communicates with Android's `IGsiService` / `IImageService` to manage backing images stored under `/data/gsi`:

- **List images:** Displays backing images across active/installed DSU slot prefixes (such as `dsu/dsu/`).
- **Add / Replace image:** Creates or replaces a backing image (`imageSize` must be a positive multiple of 512 bytes and leave at least 512 MiB free on `/data/gsi`), maps it via `IImageService`, and streams the selected image file directly to the mapped block device.
- **Export image:** Maps an existing backing image and streams its raw contents to a SAF output file.
- **Delete image:** Unmaps the backing image if mapped (releasing any inspector mount first) and deletes it.

Active transfers can be canceled at any time; incomplete writes automatically unmap and delete the partial backing image.

## Boot modes: One-shot vs. Sticky

Android's DSU metadata (`/metadata/gsi/dsu/`) tracks whether an enabled DSU will boot once or persist across reboots:

- **One-shot (`ONE_SHOT`):** Boots into the DSU on the next reboot only. A subsequent normal reboot automatically returns you to your host OS. This is the safest mode for testing GSIs.
- **Sticky (`STICKY`):** Boots into the DSU on every reboot until you explicitly disable or discard it (`gsi_tool disable` / `gsi_tool wipe`). If a sticky GSI fails to boot, recovering back to your host OS can require `adb` or recovery intervention.
- **Disabled (`DISABLED`):** A DSU is installed on disk, but the device will boot normally into the host OS.
- **Unknown (`UNKNOWN`):** Boot metadata could not be read reliably.

### Double confirmation for sticky/unknown boots

When you tap **Reboot to DSU**, Dsu Extended checks the current boot mode both before and after arming `setEnable(true, oneShot = true)`. If the device reports `STICKY` or `UNKNOWN`, the reboot is aborted, DSU is disarmed, and the app requires an explicit second confirmation before rebooting.

## Home-screen widget

Dsu Extended includes a Material 3 Glance home-screen widget showing the current DSU status and providing a quick reboot action that goes through the same boot-mode safety checks.

## Discarding a DSU

To remove an installed DSU and reclaim `/data` storage:

1. Boot back into your host OS (you cannot discard a DSU while booted into it).
2. Tap **Discard** on the Home screen.
3. Dsu Extended unmounts any active inspector mount, calls `IDynamicSystemService.remove()`, and sweeps any leftover backing images across DSU slot prefixes.
