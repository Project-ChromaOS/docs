# Project ChromaOS 移植与开发者文档

[English](../README.md) | [简体中文](README.md)

**Project ChromaOS** 致力于将官方 **FydeOS for VMware (ARM64)** 与近主线 Linux 桌面以高可移植性运行到解锁 Bootloader 的 ARM64 安卓平板/手机硬件上。

## 仓库架构

| 仓库 | 职责 |
|---|---|
| [`build`](https://github.com/Project-ChromaOS/build) | 统一构建入口（`./compile.sh`）、Docker 构建环境、多设备配方 (`boards/*.yaml`) |
| [`ChromaOS`](https://github.com/Project-ChromaOS/ChromaOS) | 通用 `initramfs`、系统/二进制/ARC++ 动态修补器、`soc/` GPU 配置层与校验工具 |
| [`firmware`](https://github.com/Project-ChromaOS/firmware) | 去重后的共享 `/lib/firmware` 仓库（按 `common/`、`wlan/`、`soc/`、`board/` 分层） |
| [`linux-chromaos`](https://github.com/Project-ChromaOS/linux-chromaos) | 近主线 Linux 内核源码树、DTS、分层 Kconfig fragment 与打包脚本 |
| [`UEFI-ChromaOS`](https://github.com/Project-ChromaOS/UEFI-ChromaOS) | `Mu-Silicium` + `boot.img` 按键 `selector` + **Visor** 启动管理器 |
| [`cros-container`](https://github.com/Project-ChromaOS/cros-container) | 基于 Linux 命名空间的原生 Debian 13 容器守护进程（替代 `crosvm` / KVM） |
| [`device_xiaomi`](https://github.com/Project-ChromaOS/device_xiaomi) | 小米设备树集合仓库 — 含小米平板 8 Pro（`piano/` / SM8750）官方参考适配包 |
| [`device_samsung`](https://github.com/Project-ChromaOS/device_samsung) | 三星设备树集合仓库（按 `<codename>/` 目录提交，欢迎 `gts7fewifi/` 等社区 PR） |

## 文档目录

- [完整新设备移植指南](porting-guide.md) — 从 `new-board` 脚手架、内核配置、固件分层到构建验证的完整流程
- 英文详版分章文档：[架构设计](../01-architecture.md) · [新设备移植](../02-new-device-porting.md) · [UEFI 与启动模式](../03-uefi-and-boot-modes.md) · [Linux 与 ARC++ 容器](../04-containers-and-arc.md) · [常见故障排查](../05-troubleshooting.md) · [ChromebookOS (Android 17 Desktop)](../06-chromebookos-android-desktop.md)

## 社区交流

- **项目官网**：[https://code002.xyz](https://code002.xyz)
- **QQ 交流群**：`1092274657`
