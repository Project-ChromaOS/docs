# Troubleshooting & Verification Checklist

## 1. Automated Pre-Flash Verification

Always run offline verification before copying files to your device:

```bash
./build/compile.sh BOARD=<vendor>-<codename> TASK=validate
sudo ./build/compile.sh BOARD=<vendor>-<codename> TASK=verify
```

`verify-image.py` confirms:
- `SHA256SUMS.txt` integrity
- Valid BLS `.conf` entries and `init` binary inside `initrd-chroma.img`
- GPT primary & backup header/table CRC32 checksums
- Clean `e2fsck -fn` on both `STATE` and `ROOT-A`
- Every `LoopDeviceC1` callsite in `libbrillo-storage.so` patches `lsr w1, wN, #4`

## 2. Common Boot & Bring-Up Issues

| Symptom | Likely Cause | Fix |
|---|---|---|
| `Timed out waiting for /dev/loop0p3` | Missing `loop.max_part=15` or kernel `BLK_DEV_LOOP=m` | `chroma-build.py` adds `loop.max_part=15` automatically; ensure `CONFIG_BLK_DEV_LOOP=y`. |
| `Timed out waiting for host partition` | UFS / NVMe / eMMC or filesystem driver built as module | Build storage controller, PHY, and host filesystem (`EXT4_FS`, `NTFS3_FS`, `F2FS_FS`) into kernel (`=y`). |
| `libbrillo-storage` fails mounting images at runtime | Unpatched loop minor lookup inside ChromeOS userspace | Verify `[PASS] ... ELF loop fix` in `verify-image.py`; confirm `patch_libbrillo_storage` patched all callsites. |
| Black screen after Visor / early kernel handoff | Display clocks disabled (`clk_disable_unused`) before `msm` probes, or Chrome starts before `/dev/dri/renderD128` | Build `dispcc`, panel, backlight, and `gpio_shared_proxy` built-in (`=y`), and add DRM modules + nodes to `early_modules` / `drm_wait_paths`. |
| Touchscreen dead despite kernel driver loaded | Device uses userspace THP daemon (e.g. `nt36532e_thp` on `piano`) | Ensure device Upstart unit (`piano-touch.conf` -> `/usr/sbin/piano-touchd`) is present under `rootfs-overlay/etc/init/`. |
| Wi-Fi firmware load failure (`ath12k` BDF) | Wrong firmware path or dropped `board-id` | Check `dmesg \| grep ath12k`; e.g. WCN7860 searches `/lib/firmware/ath12k/WCN7860/hw2.0/`. |
| Excessive battery drain in `s2idle` suspend | PCIe Root Port stuck in D0 or interconnect vote held | Enable `CONFIG_HOTPLUG_PCI_PCIE=y`; disable `CRYPTO_DEV_QCE` on SM8750 (`# CONFIG_CRYPTO_DEV_QCE is not set`). |
| Linux container fails or `Turn on Linux` loops | Host Python squashfs or `/dev/kvm` node missing | Inspect `/var/log/cros-containerd.log` and run `sudo /usr/local/bin/cros-container-bootstrap --status`. |
