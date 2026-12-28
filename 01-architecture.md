# Architecture Overview

Instead of recompiling ChromiumOS/FydeOS from full source for each board, **Project ChromaOS** transforms an official **FydeOS for VMware (ARM64)** `.vmdk` / `.ova` payload at image build time through six decoupled layers:

| Layer | Repository | Responsibility |
|---|---|---|
| Orchestrator | [`build`](https://github.com/Project-ChromaOS/build) | Single `./compile.sh` entrypoint, Docker environment, `TASK=new-board`, `TASK=validate` |
| Core Builder | [`ChromaOS`](https://github.com/Project-ChromaOS/ChromaOS) | Static ARM64 `initramfs`, ELF/startup/ARC++ runtime patchers, `soc/` GPU profiles, GPT/ESP tools |
| Firmware Pool | [`firmware`](https://github.com/Project-ChromaOS/firmware) | Deduplicated `common/`, `wlan/`, `soc/`, and `board/` `/lib/firmware` sets |
| Kernel | [`linux-chromaos`](https://github.com/Project-ChromaOS/linux-chromaos) | Near-mainline kernel sources, DTS files, layered `.config` fragments, `scripts/package-chroma.sh` |
| UEFI Bootloader | [`UEFI-ChromaOS`](https://github.com/Project-ChromaOS/UEFI-ChromaOS) | `Mu-Silicium` + `boot.img` key `selector` + **Visor** boot manager |
| Linux Container | [`cros-container`](https://github.com/Project-ChromaOS/cros-container) | Native namespace Debian 13 container daemon replacing `crosvm` / KVM |
| Board Package | `device_<vendor>/<codename>` | Per-vendor repo with declarative `device.yaml`, kernel `Image`/DTB/modules, UCM2 audio, Upstart helpers |

## Boot Sequence (Loopback Dual-Boot Example)

1. **ABL -> `boot.img` (`selector`)**: Stock Xiaomi/Qualcomm ABL loads Android `boot_a`/`boot_b`. If no volume key is held during splash, `selector` transfers execution to embedded Mu-Silicium UEFI; Volume Down jumps to `fastboot`, Volume Up jumps to Recovery.
2. **UEFI -> Visor (`EFI/BOOT/BOOTAA64.EFI`)**: Visor scans `/loader/entries/*.conf` on the FAT32 `ESP` partition alongside `android.conf` (`AndroidBoot.efi`).
3. **Kernel -> ChromaOS `initramfs` (`initramfs/init.c`)**:
   - Mounts `devtmpfs`, `proc`, `sysfs`.
   - Parses `chroma.*` kernel parameters from `/proc/cmdline`.
   - Locates host partition (`win_data`, `Data`, `userdata`, `chroma`, `linux`, or explicit `chroma.partlabel=` / `chroma.partuuid=`), probes `ntfs3` (with `force` fallback), `ext4`, `f2fs`, `exfat`, `vfat`.
   - Attaches `fydeos.img` via `LOOP_CTL_GET_FREE` + `LO_FLAGS_PARTSCAN` and switches root (`MS_MOVE` + `chroot` + `execv("/sbin/init")`) onto `ROOT-A` (`p3`).
4. **ChromiumOS Startup & Services (`common/patchers.py`)**:
   - `/sbin/chromeos_startup` wrapper passes `--encrypted_stateful` to `/sbin/chromeos_startup.bin`; `/sbin/clobber-state` is guarded in loopback mode.
   - `libbrillo-storage.so` includes the binary patch shifting loop device partition minors (`lsr w1, wN, #4`) required when `loop.max_part=15` is enabled.
   - `/etc/init/udev-trigger-early.conf` and `/usr/share/cros/init/ui-pre-start` load declared `early_modules` and wait for `drm_wait_paths` before Chrome UI starts.
   - `binderfs.conf` prepares `/dev/binderfs`, `/run/arc/bpf`, `/run/arc/sdcardfs_stub`, `vkms` DRM card0, and netfilter modules for ARC++.
   - `cros-container.conf` intercepts `org.chromium.DlcService` (`dlcservice.real` runs on `org.chromium.DlcRealSvc`) to run native Debian 13 Linux apps cleanly without KVM.
