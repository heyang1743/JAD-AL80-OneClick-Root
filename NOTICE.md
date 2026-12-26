# NOTICE — 第三方组件与许可说明

本整理包包含 / 改编自以下项目与组件。分发二进制时请同时遵守各项目的许可条款。

| 组件 | 来源 | 许可 | 本包位置 |
|---|---|---|---|
| BakaSU 内核模块源码（kernel/uapi） | https://github.com/Baka-SU/BakaSU （commit 591cb52） | **GPL-2.0** | `third_party/BakaSU/`（已打 5.4 兼容补丁：sucompat / kernel_compat / pkg_observer） |
| BakaSU 管理器 APK（`com.resukisu.resukisu` v1.0.0 / 35341） | Baka-SU/BakaSU GitHub Releases | GPL-2.0 | `app/src/main/assets/d2a_root/bakasu/bakasu_mgr.apk` |
| KernelSU | https://github.com/tiann/KernelSU | GPL-2.0（BakaSU 上游） | 概念上游 |
| One-Click Start ADB / Dirty2Adb | 瞑绡 | 本项目在其基础之上改编 | App 整体 |
| Magisk 相关（`magisk-adb/*`、`Magisk-31.1.apk`、`grant.sh` 等） | https://github.com/topjohnwu/Magisk | GPL-3.0 | `app/src/main/assets/d2a_root/` |
| miuix KMP（`top.yukonga.miuix.kmp`） | https://github.com/miuix-kotlin/… | 见其上游 LICENSE | Gradle 依赖（见 `app/app/build.gradle.kts`） |
| CVE-2026-43499 载荷（`cve.so`、`hu`）与本项目脚本/文档 | 本项目 | 作者自定（供研究与自有设备使用） | `app/src/main/assets/d2a_root/`、`kernel-adapt/` |

## 说明

- `third_party/BakaSU/kernel` 是 **打过 3 处 5.4 兼容补丁**的 BakaSU 内核源码（补丁脚本：
  `kernel-adapt/bakasu_patch_54.py`、`kernel-adapt/bakasu_patch_54b.py`），对应
  `app/src/main/assets/d2a_root/bakasu/bakasu_jad.ko` 这份二进制。
- 本项目在 GPL 组件（BakaSU 内核模块 / 管理器 APK / Magisk）之外的**自有代码**
  （App 的 Kotlin 代码、设备端 `d2a_all.sh` / `bakasu_activate.sh`、构建脚本与文档）
  的许可由作者自行确定；但整体分发（含上述 GPL 组件）须满足对应 GPL 条款
  （提供源码、保留声明等）。
- `app/src/main/assets/d2a_root/adbkey`、`adbkey.pub` 为开发期 adb 测试密钥，
  公开发布前请自行重新生成并替换。
- 本项目仅供**自有设备**上的安全研究与学习交流使用，请勿用于未授权设备。