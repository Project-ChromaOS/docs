# 06 — ChromebookOS (Android 17 Desktop) Bare-Metal Bring-Up

In addition to FydeOS for VMware, **Project ChromaOS** supports experimental bare-metal booting of **ChromebookOS / Android 17 Desktop** (`arsp-26Q3-desktop-release`, tested with Dell XPS Googlebook `mica` `17.CL3B.260622.301.R2` ARM64 recovery image) on unlocked Android hardware (`Xiaomi Pad 8 Pro` / `sm8750` reference target).

All ChromebookOS-specific sources live in [`ChromaOS/chromebookos/`](https://github.com/Project-ChromaOS/ChromaOS/tree/main/chromebookos) and are orchestrated via [`build`](https://github.com/Project-ChromaOS/build) (`TASK=chromebookos`).

---

## 1. Kernel Requirements (`7.4.0-rc6-ChromaOS`)

Compared to standard FydeOS builds, Android 17 Desktop (`arsp-26Q3`) requires:

- **Rust Android Binder**: `CONFIG_RUST=y` and `CONFIG_ANDROID_BINDER_IPC_RUST=y` (built with `rustc` 1.85.0 and `CONFIG_LOCALVERSION="-ChromaOS"`).
- **Netfilter / Netd**: `CONFIG_NET_KEY=y`, `nfnetlink_log`, `nfnetlink_queue`, `xt_NFLOG`, `xt_NFQUEUE`, and `xfrm_*` modules so `netd` (`netd1shot`) succeeds.
- **Early Hardware Modules (`144` modules in `initramfs`)**:
  - **Wi-Fi 7 (`WCN7860`)**: `ath12k_wifi7` + `qrtr_mhi` (required for PCIe MHI QMI IPC so `wlan0` initializes).
  - **Type-C / OTG / PD-PPS**: `qcom_pd_mapper`, `qcom_spmi_adc5`, `qcom_spmi_adc5_gen3`, `qcom_vadc_common`, `xiaomi_mca`, `ucsi_glink`, `qcom_battmgr`, `qcom_usb_vbus_regulator`.
  - **Keys**: `qcom_pon` (`pmic_pwrkey` + `pmic_resin` for power and volume-down).
  - **Audio**: `snd_aloop` (`id=hamoax1e80100cr`) for `dras.core.audio`.

---

## 2. Two-Stage Boot & Overlay Architecture

1. **UEFI / Visor (`sda35` ESP)**: Loads `chromebookos/Image`, `sm8750-xiaomi-piano-desktop.dtb`, and `chromebookos/initramfs.img` via `loader/entries/chromebookos.conf`.
2. **`preinit.c` (`/init` in `initramfs`)**:
   - Mounts `devtmpfs`, loads early kernel modules from `/lib/modules/7.4.0-rc6-ChromaOS`, mounts host ext4 (`sda38`) at `/mnt_linux`, and binds `loop0..loop7` to `images/{system,vendor,product,system_ext,metadata,userdata,persist,misc}.img`.
   - Mounts `overlayfs` (`upper/` + `work/` on `/mnt_linux/chromebookos/overlays/`) for `system` (`/`), `vendor`, `product`, and `system_ext`.
   - Loads `ath12k_wifi7` after `/vendor/firmware` is visible, then `chroot`s into `/newroot /system/bin/init`.

---

## 3. Runtime Shims & `init.piano.rc` Fixes

| Issue Encountered | Root Cause | Fix in `ChromaOS/chromebookos/` |
|---|---|---|
| `netd1shot` failure | Missing `netbpfload` BPF status | `netbpfload_piano.c` sets `bpf.progs_loaded=1` |
| `system_server` Watchdog (66s) | Blocked waiting for `IWeaver/default` | Empty VINTF manifest `android.hardware.weaver-service.android-desktop.xml` |
| `INVALID_KEY_BLOB` loop on reboot | `keymint_soft` (`libkeymint_fake_latest.so`) uses ephemeral key | `on post-fs-data` stops `keystore2`, clears `spblob`/`keystore`/`locksettings.db*`, restarts `keystore2` |
| `zygote64` & `Volume external_primary not found` | `/` is `ro` overlay; `vold` tears down `/mnt/user` on start | `on zygote-start` mounts `tmpfs` on `/mnt/user`, `/mnt/pass_through`, and `/mnt/runtime` |
| Turnip screen corruption ("花屏") | `snapalloc` (`disable_ubwc=1`) handles lack `gmsm` magic -> `DRM_FORMAT_MOD_INVALID` | Patch Mesa `u_gralloc_fallback.c` to return `DRM_FORMAT_MOD_LINEAR` + `TU_DEBUG=noubwc` |
| Touch (`event2`) `Permission denied` | `piano_touchd` in `class main` raced `EventHub` `inotify` | Move `piano_touchd` to `class core` and remove `sys.boot_completed` restart |
| `wifi-service` HAL start failed | Legacy HAL checks `/dev/wlan` | `symlink /dev/null /dev/wlan` in `on init` |
| `dras.core.audio` missing IPC symbols | Missing Qualcomm AGM/PAL IPC libs | `stub_ipc.c` compiled into `libagmipcservice.so`, `libpalipcservice.so`, `libpaleventnotifier.so` |

---

## 4. Build & Deploy

```bash
# Build via Project-ChromaOS/build
./compile.sh BOARD=xiaomi-piano TASK=chromebookos RECOVERY=/path/to/recovery.bin

# Deploy to device (Linux/macOS or Windows)
bash ../ChromaOS/chromebookos/deploy_adb.sh --out /tmp/chromebookos_out
```
