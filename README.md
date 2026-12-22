<p align="center">
  <img src="https://raw.githubusercontent.com/Project-ChromaOS/.github/main/profile/logo.png" width="112" alt="Project ChromaOS" />
</p>

# Project ChromaOS Documentation

[![Docs Link Check](https://github.com/Project-ChromaOS/docs/actions/workflows/ci.yml/badge.svg)](https://github.com/Project-ChromaOS/docs/actions/workflows/ci.yml)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

[English](README.md) | [简体中文](zh-CN/README.md)

Complete architecture and multi-device porting handbook for **Project ChromaOS** — running bare-metal **FydeOS for VMware (ARM64)** and mainline Linux desktops on unlocked Android hardware.

## Repository Map

```mermaid
flowchart LR
  Build["build (compile.sh)"] --> Kernel["linux-chromaos (Image + DTB + modules)"]
  Build --> UEFI["UEFI-ChromaOS (Mu-Silicium + Visor)"]
  Build --> FW["firmware (common/wlan/soc/board)"]
  Build --> Dev["device-<vendor>-<codename> (device.yaml + overlays)"]
  Build --> Core["ChromaOS (initramfs + patchers + soc/)"]
  Core --> CC["cros-container (native Debian 13 container)"]
  Core --> Out["Flashable Release (esp/ + fydeos.img / chroma-*.img)"]
```

## Guides

| Document | Topic |
|---|---|
| [01 — Architecture](01-architecture.md) | Layered system design, build pipeline, and boot-to-desktop sequence |
| [02 — New Device Porting](02-new-device-porting.md) | Scaffolding a board, kernel config requirements, `device.yaml`, and firmware sets |
| [03 — UEFI & Boot Modes](03-uefi-and-boot-modes.md) | Dual-boot (`Visor` / `systemd-boot`), `raw` GPT images, and `initramfs` cmdline flags |
| [04 — Containers & ARC++](04-containers-and-arc.md) | `cros-container` (`pivot_root` + `xwayland-run`) and Android 13 mainline adaptation |
| [05 — Troubleshooting](05-troubleshooting.md) | Common bring-up failures, DRM/touch/Wi-Fi/suspend checklists, and `verify-image.py` |
| [06 — ChromebookOS (Android 17 Desktop)](06-chromebookos-android-desktop.md) | Bare-metal Android 17 Desktop bring-up, Rust Binder, Turnip `snapalloc`, shims & `vold` storage |
| [简体中文移植手册](zh-CN/README.md) | 完整的中文架构说明、新设备移植流程与排查指南 |

## Community

- **Website**: [https://code002.xyz](https://code002.xyz)
- **QQ Group (交流群)**: `1092274657`
