# 新设备移植指南（简体中文）

本文档说明如何为一台新的 ARM64 安卓平板或手机完成 **Project ChromaOS** 适配。

---

## 一、快速初始化板级仓库

在包含 `build/`、`ChromaOS/`、`firmware/` 的工作目录下执行：

```bash
./build/compile.sh TASK=new-board \
  --vendor <vendor> \
  --codename <codename> \
  --soc <soc> \
  --gpu-profile generic-drm \
  --kver 7.4.0-<codename>
```

该命令会同时生成：
1. `device_<vendor>/<codename>/`（包含 `device.yaml`、`flash.sh` 与标准叠加目录）
2. `build/boards/<vendor>-<codename>.yaml`（统一构建配方）

---

## 二、内核适配与关键配置（`linux-chromaos`）

使用 `linux-chromaos` 中的 `scripts/package-chroma.sh` 可合并多个 Kconfig fragment 并将 `Image`、目标 `.dtb` 与 `modules.tar.zst` 直接打包进 `device_<vendor>/<codename>/kernel/`：

```bash
bash scripts/package-chroma.sh \
  --device-dir ../device_<vendor>/<codename> \
  --dtb qcom/<board>.dtb \
  --configs "sm8750-desktop.config <board>.config"
```

### 必备内核选项检查清单

1. **早期根设备与环回启动（必须编译为内建 `=y`）**：
   - 存储控制器及 PHY（例如 UFS：`CONFIG_SCSI_UFSHCD=y`、`CONFIG_SCSI_UFS_QCOM=y`、`CONFIG_PHY_QCOM_QMP_UFS=y`）
   - 宿主与根文件系统：`CONFIG_EXT4_FS=y`、`CONFIG_EXT4_FS_POSIX_ACL=y`、`CONFIG_EXT4_FS_SECURITY=y`，若从 NTFS 或 F2FS `userdata` 挂载镜像还需内建 `CONFIG_NTFS3_FS=y` / `CONFIG_F2FS_FS=y`
   - 环回与内存盘：`CONFIG_BLK_DEV_LOOP=y`、`CONFIG_BLK_DEV_RAM=y`
   - 早期显示移交：显示时钟控制器（如 `sm_dispcc_*`）、面板/背光驱动、`CONFIG_GPIO_SHARED_PROXY=y`；若引导器附加 `console=ttynull`，务必开启 `CONFIG_NULL_TTY=y`
2. **Android 13 容器（`ARC++`）**：
   - `CONFIG_ANDROID_BINDERFS=y`
   - `CONFIG_DRM_VKMS=m`（为 Android `minigbm` 提供 `card0`，同时不破坏物理 KMS）
   - `CONFIG_PSI=y` 及完整网络过滤/流量控制模块（`xt_policy`、`xt_bpf`、`xt_quota2`、`cls_bpf` 等）
3. **休眠与功耗**：
   - 若 PCIe 控制器在 `s2idle` 下无法退出 D0，需开启 `CONFIG_HOTPLUG_PCI_PCIE=y`
   - 在 `sm8750` 上需关闭 `CRYPTO_DEV_QCE`（`# CONFIG_CRYPTO_DEV_QCE is not set`），避免长期持有总线投票阻止 CX collapse

---

## 三、编写 `device.yaml` 与选择启动/显卡模式

### 1. UEFI 与引导模式（`boot.bootmgr`）
- **`external`（双系统推荐：Mu-Silicium + Visor）**：
  - 如 [`UEFI-ChromaOS`](https://github.com/Project-ChromaOS/UEFI-ChromaOS)，通过向 `boot_a`/`boot_b` 注入 `selector` 启动 Visor，完全不替换厂商的 `uefi_a` / `dtbo_a`。
  - `chroma-build.py`（`loopback` 模式）仅生成 `/loader/entries/chroma-<codename>.conf` 与内核文件，不会覆盖 ESP 中的 `EFI/BOOT/BOOTAA64.EFI`。
- **`systemd-boot`（独立 UEFI 或 `--mode raw` 整盘镜像）**：
  - 由 `ChromaOS/esp-base/EFI` 提供 `bootaa64.efi`。

### 2. GPU 配置层（`device.gpu_profile`）
- `qcom-adreno`：高通 Adreno + 开源 `drm/msm` + Mesa Freedreno / Turnip + `minigbm`。
- `generic-drm`：通用非高通平台（Mali Panfrost/Panthor 或早期点亮）。若暂未开启硬件 3D 加速，可在 `chrome.add_flags` 暂加 `--use-gl=angle --use-angle=swiftshader`。

### 3. 共享固件与板级叠加层
- 将无线芯片、SoC 公共固件放入 [`firmware`](https://github.com/Project-ChromaOS/firmware) 并在 `device.yaml` 的 `kernel.firmware_sets` 声明引用列表；保留 `firmware/firmware.manifest` 用于校验。
- `rootfs-overlay/` 仅存放设备独有配置，例如 ALSA UCM2（`usr/share/alsa/ucm2/`）、触摸屏/IRQ 调优 Upstart 服务（`etc/init/`）等，不要提交上游已自带的通用文件。

---

## 四、构建与离线验证

```bash
# 1. 校验 device.yaml、资源文件与共享固件集
./build/compile.sh BOARD=<vendor>-<codename> TASK=validate

# 2. 构建发布镜像（支持 --docker 容器环境）
sudo ./build/compile.sh BOARD=<vendor>-<codename> TASK=image \
  VMWARE=/path/to/chromiumos.vmdk \
  MODE=loopback SIZE_GB=20

# 3. 离线核验 SHA256SUMS、GPT CRC32、e2fsck、模块与 libbrillo-storage 补丁
sudo ./build/compile.sh BOARD=<vendor>-<codename> TASK=verify
```

---

## 五、常见问题排查对照

- **`Timed out waiting for /dev/loop0p3`**：检查 cmdline 是否包含 `loop.max_part=15`，内核是否内建 `CONFIG_BLK_DEV_LOOP=y`。
- **`Timed out waiting for host partition`**：存储驱动（UFS/NVMe）或宿主分区文件系统未编译进内核；或确认镜像放置在 `/fydeos/fydeos.img`、`/media/0/fydeos/fydeos.img`。
- **黑屏或 UI 不断重启**：确认 `boot.early_modules` 与 `boot.drm_wait_paths`（如 `/dev/dri/renderD128`）配置正确，且没有遗漏 `gpu_profile`。
- **触控无响应**：如小米平板 8 Pro 采用 SPI THP 驱动 `nt36532e_thp`，需配套用户态守护进程 `/usr/sbin/piano-touchd`（`etc/init/piano-touch.conf`）将原始数据转为标准 `uinput` 触控事件。
- **Linux 容器异常**：在宿主终端查看 `/var/log/cros-containerd.log`，或使用 `sudo /usr/local/bin/cros-container-bootstrap --status` / `--restart` 检查和重启容器锚点进程。
