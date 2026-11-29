# HP Pavilion 16 Recovery Linux Probes — 2026-11-28

**Status:** Verified for the specific HP Pavilion Gaming Laptop 16-a0xxx used in this session. These are exploratory functional probes, not release qualification or general hardware support claims. The fan-speed cause, the underlying cause of Wi-Fi dropouts, and a full install from the internal SSD remain **Unverified / Open Questions**.

## Test context

- Recovery Linux was booted from USB. The running base image was `26.11.28#20`; candidate `26.11.28#23` was built and staged into RAM for preview and UI hot-reload tests.
- The source snapshots for the code exercised here are [sbm-core `ffc4144`](https://github.com/smart-boot-menu/sbm-core/commit/ffc414453583919e4a81365d02b6dc6423a67d89), [install `9f1f278`](https://github.com/smart-boot-menu/install/commit/9f1f2783f3ffad4b3e36b29b44e3e50c6244b5ca), and [sbm-uefi `55ee3bf`](https://github.com/smart-boot-menu/sbm-uefi/commit/55ee3bf4840fa8bbf9e0c21045417876a47633ba).
- The Recovery Linux screenshot was retrieved using the authenticated remote screenshot command. No disk or firmware writes were performed during these probes.

## NVMe, GPT layout, and internal-install preview

The Alpine module-pruning failure was traced to the transitive dependency `nvme-core.ko.gz` → `drivers/hwmon/hwmon.ko.gz`. The builder now keeps the `modules.dep` dependency closure, and `sbm-init` probes `vmd` and `nvme`. Loading the matching `hwmon` module in a RAM-only probe allowed NVMe to attach; the live NVMe GPT passed `sgdisk --verify`.

The disk had an 800 MiB FAT ESP with about 679 MiB available, a 512 GiB ext4 partition, and a 418.7 GiB unallocated tail. The ESP contained GRUB and rEFInd. The default full-install preview reused that ESP and proposed 210 MiB for Recovery Linux data plus a separate 2 MiB dm-verity hash-tree partition in free space. The small verity partition contains integrity metadata, not a second operating system. A separate preview showed a dedicated SBM ESP, data, and verity partitions placed at the selected edge of the free extent. The existing partition and bootloader files were left untouched. These were read-only previews; install, uninstall, and rollback have not been applied on this laptop.

The on-screen source-media error was caused by validating a USB's flashed image GPT against the stick's larger physical capacity. Its valid backup GPT was at the image boundary, while a stale GPT signature remained at the end of the full USB. The source reader now validates the primary and backup headers within the verified image boundary. The internal destination still must match the physical disk geometry. A separate UEFI-only update can make the original USB loader fail the full-image inventory check; staging a whole image with a trusted SHA-256 provides a verified preview source without changing the USB.

The first cold-boot install without USB, bare-metal apply, NVRAM registration, rollback, and filesystem resize are still unverified. Keep the exact reviewed `DiskIdentity` and partition-table digest checks before any future live application.

## Idle reads and fan noise

During one 12-second sample with the GUI active, CPU idle was 96–98%, while the SATA and NVMe disks read about 13 MB/s combined. Pausing the framebuffer GUI for 12 seconds stopped reads from both disks; the reads resumed with the GUI. The GUI's snapshot poll was running full filesystem-signature discovery and SMART checks every two seconds. After hot-reloading the cached display snapshot, neither internal disk registered a read in another 12-second sample with the GUI active.

This connects the periodic disk reads to GUI polling and verifies that caching stopped that observed I/O. It does **not** establish the cause of the fast fan: no fan RPM or embedded-controller state was recorded. Temperatures were around 58°C, and the NVIDIA PCI function remained active without a bound GPU driver. The NVIDIA power state, firmware fan curve, and other thermal inputs need separate measurement.

## Wi-Fi reachability

With Wi-Fi power saving on, 20 paired SSH/LAN-API TCP probes took 29–785 ms and one pair timed out. With power saving disabled, all 20 pairs connected in 5–37 ms; macOS also resolved the `.local` hostname and fetched authenticated LAN status. During a separate on/off/on probe with eight-second idle gaps, all nine pings and TCP service probes succeeded; ping was 51–86 ms with power saving and 8–13 ms without it. The RTL8822CE remained associated, with no address or route changes in that sample.

These probes justify disabling Wi-Fi power saving during Recovery Linux operation as a mitigation. They do not identify the cause of earlier complete reachability drops, where the Mac's neighbor entry was incomplete. The measurements are from one laptop and one network and are not a general Wi-Fi performance benchmark.

## Panel backlight

With `simpledrm`, the laptop exposed no backlight sysfs device, even after loading the ACPI video module. Loading the matching Alpine `i915` module from RAM exposed `intel_backlight` and the i915 framebuffer. The UI followed the replacement framebuffer. Through `sbm-cored`, brightness changed from 120,000 (100%) to 84,000 (70%) and back to 120,000. No internal storage was changed. The default startup display path remains `simpledrm`; the optional i915 probe is limited to portable systems with an Intel boot display and no backlight interface.

## USB flash rate

The Samsung USB stick negotiated USB Full Speed (12 Mb/s) with the Mac. A 467 MiB flash averaged about 910 KB/s before read-back verification; the host read and hashed the image in under a second. This link rate accounts for the slow write in that session. It is a single observed device/port combination, not a broad flash benchmark. See [Apple's USB connection-speed reference](https://developer.apple.com/documentation/usbdriverkit/tiousbhostconnectionspeed).

## References

- [Linux kernel i915 documentation](https://docs.kernel.org/gpu/i915.html)
- [Linux device-mapper verity documentation](https://docs.kernel.org/admin-guide/device-mapper/verity.html)
- [Internal install and Calamares evaluation](../architecture/internal-install-and-calamares-evaluation.md)
- [HP bare-metal notes and current validation boundary](https://github.com/smart-boot-menu/docs/blob/main/hardware/hp-pavilion-16-baremetal-notes.md)
