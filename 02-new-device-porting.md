# New Device Porting Guide

Follow these steps to add support for a new ARM64 tablet or phone under **Project ChromaOS**.

## 1. Scaffold the Device & Build Recipe

From a workspace containing `build/`, `ChromaOS/`, and `firmware/`:

```bash
./build/compile.sh TASK=new-board \
  --vendor <vendor> \
  --codename <codename> \
  --soc <soc> \
  --gpu-profile generic-drm \
  --kver 7.4.0-<codename>
```

This creates both:
- `device-<vendor>-<codename>/` (with `device.yaml`, `README.md`, `flash.sh`, and standard subdirs)
- `build/boards/<vendor>-<codename>.yaml`

## 2. Kernel Requirements (`linux-chromaos`)

Your board kernel must support the following options (use `scripts/package-chroma.sh` in `linux-chromaos` to merge fragments and package `Image`, `.dtb`, and `modules.tar.zst`):

- **Root & Loopback Boot (built-in `=y`)**:
  - Storage controller & PHY (`CONFIG_SCSI_UFSHCD=y`, `CONFIG_SCSI_UFS_QCOM=y` or SoC MMC/NVMe equivalent)
  - Filesystems: `CONFIG_EXT4_FS=y`, `CONFIG_EXT4_FS_POSIX_ACL=y`, `CONFIG_EXT4_FS_SECURITY=y`, plus `CONFIG_NTFS3_FS=y` / `CONFIG_F2FS_FS=y` if `initramfs` mounts NTFS or Android `userdata` before modules load
  - `CONFIG_BLK_DEV_LOOP=y`, `CONFIG_BLK_DEV_RAM=y`
  - Early console/display handoff (if using `simple-framebuffer` handoff): display clock controller (e.g. `CONFIG_SM_DISPCC_*`), panel/backlight drivers, `CONFIG_GPIO_SHARED_PROXY=y`, and `CONFIG_NULL_TTY=y` when bootloader appends `console=ttynull`
- **ARC++ (Android Container)**:
  - `CONFIG_ANDROID_BINDERFS=y`, `CONFIG_DRM_VKMS=m`, `CONFIG_PSI=y`, `CONFIG_NETFILTER` + `CONFIG_NF_TABLES` / `xt_policy`, `xt_bpf`, `xt_quota2`
- **Power / Suspend**:
  - Enable native PCIe hotplug (`CONFIG_HOTPLUG_PCI_PCIE=y`) if PCIe controllers stay in D0 during `s2idle`
  - Disable drivers that permanently hold interconnect votes (e.g. `# CONFIG_CRYPTO_DEV_QCE is not set` on `sm8750`)

Package outputs directly into your device repo:

```bash
bash scripts/package-chroma.sh \
  --device-dir ../device-<vendor>-<codename> \
  --dtb qcom/<board>.dtb \
  --configs "sm8750-desktop.config <board>.config"
```

## 3. Configure `device.yaml`

Key sections in `device.yaml`:

```yaml
os_label: FydeOS 23.1

device:
  vendor: <vendor>
  codename: <codename>
  name: Human Readable Model
  soc: <soc>
  gpu_profile: generic-drm   # or qcom-adreno

boot:
  uefi_repo: Project-ChromaOS/UEFI-ChromaOS
  bootmgr: external          # 'external' (Visor) or 'systemd-boot'
  kernel: kernel/Image
  dtb: kernel/<board>.dtb
  esp_subdir: fydeos
  image_relpath: /fydeos/fydeos.img
  rootpart: 3
  timeout: 3
  cmdline:
    - cpuidle.governor=teo
  early_modules: []          # Probed in udev-trigger-early.conf
  drm_wait_paths:
    - /dev/dri/renderD128

kernel:
  repo: Project-ChromaOS/linux-chromaos
  version: <kernelrelease>
  modules: kernel/modules.tar.zst
  firmware_sets:
    - common/regulatory
    - board/<vendor>-<codename>

android:
  dri_devices:
    - [226, 0, /dev/dri/card0]
    - [226, 1, /dev/dri/card1]
```

### Selecting `gpu_profile`

- `qcom-adreno`: Qualcomm Snapdragon Adreno with open-source `drm/msm` + Mesa Freedreno/Turnip + `minigbm`.
- `generic-drm`: Fallback for ARM Mali (Panfrost/Panthor), virtual/bring-up targets, or stock VMware Mesa. During initial bring-up without 3D acceleration, add `--use-gl=angle --use-angle=swiftshader` under `chrome.add_flags`.

## 4. Board Overlays & Firmware

- **Shared Firmware**: Add common wireless/SoC payloads to [`Project-ChromaOS/firmware`](https://github.com/Project-ChromaOS/firmware) under `wlan/`, `soc/`, or `board/<vendor>-<codename>/` and register them in `firmware/sets.yaml`. Keep `firmware/firmware.manifest` (`sha256sum`) in the device repo for verification.
- **Device Rootfs Overlay (`rootfs-overlay/`)**: Add **only** hardware-specific files (ALSA UCM2 configs under `usr/share/alsa/ucm2/`, Upstart helpers under `etc/init/`, custom input daemons like `piano-touchd`). Do not duplicate upstream ChromiumOS files already in `ROOT-A`.

## 5. Validate, Build & Verify

```bash
# 1. Validate schema, asset paths, and firmware sets
./build/compile.sh BOARD=<vendor>-<codename> TASK=validate

# 2. Build bare-metal release
sudo ./build/compile.sh BOARD=<vendor>-<codename> TASK=image \
  VMWARE=/path/to/chromiumos.vmdk \
  MODE=loopback SIZE_GB=20

# 3. Run offline GPT CRC32, e2fsck, module, firmware, and ELF checks
sudo ./build/compile.sh BOARD=<vendor>-<codename> TASK=verify
```
