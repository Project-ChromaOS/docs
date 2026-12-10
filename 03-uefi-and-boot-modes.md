# UEFI Firmware & Boot Modes

ChromaOS separates bootloader choice (`UEFI`) from rootfs delivery (`initramfs`), supporting both Android dual-boot setups and dedicated disk installations.

## 1. Boot Manager Modes (`boot.bootmgr`)

### `external` (Recommended for Android Dual-Boot — Mu-Silicium + Visor)

Reference implementation: [`Project-ChromaOS/UEFI-ChromaOS`](https://github.com/Project-ChromaOS/UEFI-ChromaOS) (based on [`android_device_xiaomi_piano-uefi`](https://github.com/xiaomi-pad-8-pro-development/android_device_xiaomi_piano-uefi)).

- Injects `selector` + `Mu-<board>.img` after the stock Android kernel in `boot_a`/`boot_b`, leaving vendor partitions (`uefi_a`, `dtbo_a`) intact:
  - **No key held**: UEFI -> **Visor** (`\EFI\BOOT\BOOTAA64.EFI`) -> Boot menu
  - **Volume Down**: Reboot to `fastboot`
  - **Volume Up**: Reboot to Recovery (`OrangeFox` / `TWRP`)
- Setting `boot.bootmgr: external` in `device.yaml` instructs `chroma-build.py` (`--mode loopback`) to omit `esp/EFI` and `loader/loader.conf` so staging `esp/` adds `/loader/entries/chroma-<codename>.conf` cleanly alongside `android.conf` without overwriting Visor.

### `systemd-boot` (Standalone UEFI / `--mode raw`)

- Copies `ChromaOS/esp-base/EFI/Boot/bootaa64.efi` (`systemd-boot`) and writes `loader/loader.conf`.
- Always used automatically when building `--mode raw` self-contained GPT images regardless of `boot.bootmgr`.

## 2. Image Modes (`--mode`)

| Mode | Output | Target Storage |
|---|---|---|
| `loopback` | `esp/` payload + `fydeos/fydeos.img[.gz]` | Existing FAT32 `ESP` + host data partition (`win_data` NTFS or Android `userdata` ext4/f2fs) |
| `raw` | Single `chroma-<codename>.img[.gz]` GPT disk | Dedicated USB drive, SD card, or flashed block device |
| `both` | Both `loopback` and `raw` artifacts | Multi-target releases |

## 3. Universal `initramfs` Kernel Command-Line Reference

`ChromaOS/initramfs/init.c` evaluates these parameters at early boot:

| Parameter | Default | Description |
|---|---|---|
| `chroma.rootdev=` | *(unset)* | Direct root partition mode (e.g. `PARTLABEL=ROOT-A`, `PARTUUID=...`, or `/dev/sda3`) |
| `chroma.rootfstype=` | `ext4` | Root filesystem type |
| `chroma.partlabel=` | Auto-scan | Host partition GPT `PARTNAME` (when omitted, scans `win_data`, `Data`, `userdata`, `chroma`, `linux`) |
| `chroma.partuuid=` | *(unset)* | Explicit host partition GPT `PARTUUID` |
| `chroma.fstype=` | `auto` | Host filesystem (`ntfs3`, `ext4`, `f2fs`, `exfat`, `vfat`) |
| `chroma.img=` | Auto-scan | Image path inside host partition (when omitted, probes `/fydeos/fydeos.img`, `/chroma/fydeos.img`, `/media/0/fydeos/fydeos.img`, `/media/0/chroma/fydeos.img`) |
| `chroma.rootpart=` | `3` | GPT partition index inside loopback image for `ROOT-A` (`loop.max_part=15` required) |
| `chroma.wait=` | `15` | Timeout in seconds waiting for block/loop device nodes (`1..120`) |
