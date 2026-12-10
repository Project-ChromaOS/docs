# Linux Container (`cros-container`) & Android (`ARC++`)

## 1. Native Linux Container (`cros-container`)

On mainline Android kernels where `crosvm` / protected KVM is absent or cannot expose native GPU hardware, [`cros-container`](https://github.com/Project-ChromaOS/cros-container) implements ChromeOS's Crostini control plane using Linux namespaces (`unshare` + `pivot_root`):

- **D-Bus Services Replaced**:
  - `org.chromium.DlcService` (intercepted by `cros_containerd.py`; real `dlcservice` is binary-patched to `org.chromium.DlcRealSvc`)
  - `org.chromium.VmConcierge`, `org.chromium.VmCicerone`, `org.chromium.Seneschal`, `org.chromium.VmApplicationsService`
- **Automatic Hardware & GPU Discovery (`container_mgr.py`)**:
  - Dynamically probes host GIDs for `video`, `audio`, `input`, `uinput`, `hidraw`, `render`, and `dri` rather than assuming fixed numeric IDs.
  - Auto-discovers 64-bit Vulkan ICD JSON manifests (`*64.json` / `*aarch64.json`) under `/usr/local/share/vulkan/icd.d` and `/usr/share/vulkan/icd.d` inside the container, supporting Freedreno/Turnip, Panfrost/Panthor, Lavapipe, etc.
- **X11 / Wine / Proton Bridge (`xwayland-run`)**:
  - Automatically installed at `/usr/local/bin/xwayland-run` both during `bootstrap_rootfs()` and `ensure_mounts()` (covering pre-baked `--linux-rootfs` images).
  - Launches an isolated `Xwayland` display (`:10..:49`) with `openbox` window management inside the container:
    ```bash
    xwayland-run -w 1920 -h 1200 steam
    ```
- **Host CLI Utilities**:
  ```bash
  sudo /usr/local/bin/cros-container-bootstrap --status
  sudo /usr/local/bin/cros-container-bootstrap --restart
  sudo /usr/local/bin/cros-container-bootstrap --tarball /path/to/debian13-arm64.tar.xz --start
  ```

## 2. Android 13 Container (`ARC++`) on Mainline Kernels

Stock ChromiumOS/FydeOS kernels include downstream `/dev/binder`, `altSyscall`, and `sdcardfs` drivers absent from mainline Linux. `ChromaOS` handles this automatically at build time (`common/patchers.py`) and boot time (`common/rootfs/etc/init/`):

1. **`patch_android_config()`**:
   - Removes `linux.altSyscall`.
   - Removes legacy `/dev/binder`, `/dev/hwbinder`, `/dev/vndbinder` device entries and adds a `/var/run/arc/binderfs` -> `/dev/binderfs` bind mount.
   - Rebinds `/sys/fs/bpf` -> `/run/arc/bpf` and `/config/sdcardfs` -> `/run/arc/sdcardfs_stub`.
   - Injects board-declared `android.dri_devices` (e.g. `card0` for `vkms` allocator, `card1` for hardware DRM).
2. **`binderfs.conf` (`start on starting boot-services`)**:
   - Mounts `binderfs` at `/dev/binderfs` and symlinks `binder`, `hwbinder`, `vndbinder` into `/dev/`.
   - Mounts `bpf` at `/run/arc/bpf` and creates `/run/arc/sdcardfs_stub` with Android UID/GID `655360`.
   - Loads `vkms` and disables its virtual connector output so Chrome UI only displays physical panels.
   - Preloads netfilter/tc/xfrm kernel modules needed by `netd`.
3. **`arc-media-sharing-autoload.conf`**:
   - Bridges `/home/chronos/user/MyFiles/Downloads` into Android's `MediaProvider` FUSE mounts once `vold` finishes mounting emulated storage.
