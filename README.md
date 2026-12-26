# P50Pro一键root — 开源整理包

华为 P50 Pro（JAD-AL80，HarmonyOS 4.0.0.132，内核 `5.4.86-qgki-gaf98ec8f381d-dirty`）
的「提权 + 激活 BakaSU（KernelSU 变体）」Android 工具。

- 基于 **瞑绡 One-Click Start ADB** 项目改编
- 提权：CVE-2026-43499（`cve.so` + `hu` 中继）
- Root 方案：**BakaSU** 的 *Tracepoint Syscall Redirect* 路线（LKM 形态，不改 sys_call_table / 不 patch 内核代码）

---

## 目录结构

```
app/                             Android 工程（Gradle；Kotlin + Compose/MIUIX）
  app/src/main/kotlin/…          App 代码（MainActivity / RootFlow / KernelCheck / HomeScreen …）
  app/src/main/assets/d2a_root/  设备端载荷（cve.so、hu、d2a_all.sh、bakasu/* 等）
  ROOT-ADDON.md                  当前功能 / 流程说明
  改装指引.md                     新增内核适配载荷的完整指引
kernel-adapt/                   内核侧构建脚本（BakaSU ko + loader）
  build_bakasu_jad.sh            5.4.86 BakaSU 模块构建（CONFIG_KSU_TRACEPOINT_HOOK=y）
  bakasu_patch_54.py           ┐
  bakasu_patch_54b.py          ├ 5.4 兼容补丁（sucompat / kernel_compat / pkg_observer）
                               ┘
  gen_syms_bakasu.py             ko 的 UND 符号 + System.map → ksu_syms_*.h
  build_loader_bakasu.sh         编译 load_ko_lio_bakasu
  load_ko_lio.c / load_ko_lio_bakasu.c / ksu_syms_bakasu.h
  example_load_bakasu.sh         上机手动装载示例（root 侧）
third_party/BakaSU/              打过 5.4 兼容补丁的 BakaSU 内核源码（GPL-2.0）
  kernel/  uapi/  LICENSE
NOTICE.md                        第三方组件与许可说明
```

---

## 构建 App

1. 用 Android Studio 打开 `app/`；或在 `app/local.properties` 写一行：
   `sdk.dir=D:/AndroidSdk`（路径按你本机改）
2. 构建：`./gradlew :app:assembleDebug`（JDK 17+；compileSdk 37.0，AGP 8.13 / Kotlin 2.4，见 `GRADLE-EXPORT.md`）
3. **签名**：用你自己的 keystore 重签（`apksigner sign --ks …`）。
   若手机里已装有同包名旧版，**必须用同一把签名**，否则会
   `INSTALL_FAILED_UPDATE_INCOMPATIBLE`。
4. 安装：大 APK 用 `adb install` 流式安装可能卡住，稳妥做法：
   `adb push xxx.apk /data/local/tmp/x.apk` → `adb shell pm install -r /data/local/tmp/x.apk`

> App 运行时依赖的载荷都在 `app/src/main/assets/d2a_root/`，构建时自动打包，不用额外配置。

---

## 内核适配 / 重新编译

- 详细步骤见 **`app/改装指引.md`**（含 BakaSU 编译、5.4 兼容补丁、loader 符号表生成、上机验证、多内核目录约定）。
- 构建脚本在 `kernel-adapt/`；打过补丁的 BakaSU 源码在 `third_party/BakaSU/`。

---

## 使用提示

- 只适用于内核版本完全匹配的机器（App 启动时会校验 `uname -r`，不匹配则禁止提权步骤）。
- 每次重启后需重新走一遍：**打开 adb 调试 → 一键激活 BakaSU**。
- 仅供自有设备上的安全研究 / 学习交流使用。

⚠️ `app/src/main/assets/d2a_root/adbkey` 与 `adbkey.pub` 是开发时用的 adb 测试密钥；
要公开发布的话，建议重新生成一对（`adb keygen`）换成你自己的，不要把私钥留在仓库里。

---

## 许可与致谢

见 `NOTICE.md`。BakaSU 内核源码为 **GPL-2.0**（已随包附上源码与补丁）；
分发本工具（含 `bakasu_jad.ko`、`bakasu_mgr.apk` 等二进制）时请遵守相应 GPL 条款。