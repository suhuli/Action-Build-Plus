**简体中文** | [English](README-en.md)

[![Build](https://img.shields.io/github/actions/workflow/status/suhuli/Action-Build-Plus/Build%20Kernel%20OnePlus.yml?branch=main&label=Build&logo=github-actions&style=flat-square)](https://github.com/suhuli/Action-Build-Plus/actions/workflows/Build%20Kernel%20OnePlus.yml)

# Action-Build-Plus

为 **一加 Ace 竞速版**（`oneplus_ace_race_t` / MT6895 / Android 13）编译带 **BakaSU / SukiSU-Ultra + SUSFS** 的 Linux 5.10.110 内核，生成 AnyKernel3 刷机包。

## 当前版本（2026-11-23）

已恢复改版前的完整参数界面、顺序、默认值与直接选择方式，不使用 PROFILE 或覆盖层。BakaSU 升至上游 `963810b7`，由上游原生完成 SUSFS `cfa08c38` 的 SELinux 类型/规则注册与 UID 过滤适配，本地 SELinux 桥接已移除。BakaSU 的原选项名仍为 `RESUKISU` / `RESUKISU_SPOOF`。

| 组件 | 固定版本 / 策略 |
|---|---|
| 机型源码 | [OnePlusOSS/android_kernel_5.10_oneplus_mt6895](https://github.com/OnePlusOSS/android_kernel_5.10_oneplus_mt6895)，`oneplus/mt6895_t_13.0.0_ace_racing` |
| BakaSU（默认） | 官方 [`963810b7`](https://github.com/Baka-SU/BakaSU/commit/963810b7a14406599ced98b8d64107921b01a951)（2026-12-16 核对），包含上游原生 preinit 与原生 SUSFS SELinux 适配；不绕过上游 SUSFS 限制，不沿用旧 Fork 的 `KSU_NO_PREINIT` 适配 |
| SUSFS v2.4.0 | BakaSU 固定 [`cfa08c38`](https://gitlab.com/simonpunk/susfs4ksu/-/commit/cfa08c385724de6a7c172a0e024b69ca3cd92953)（符号隐藏改为编译期从 kallsyms 剔除）；SukiSU 仍自动选择最新兼容提交，保底 `5436438b` |
| SukiSU-Ultra | `builtin` [`1cfa5734`](https://github.com/SukiSU-Ultra/SukiSU-Ultra/commit/1cfa57340590971cba7521ed536da8ebbedc5f0a)，UAPI 6 |
| 显式旧版源码回退的 SUSFS 保底 | [`31eb14ad`](https://gitlab.com/simonpunk/susfs4ksu/-/commit/31eb14add587b0a089dfe1819f92cc94920e141e)，保留旧组合的回退能力 |
| Baseband-guard | [`028ff7fd`](https://github.com/vc-teahouse/Baseband-guard/commit/028ff7fd509e2104596da7cc1ef8e6ce2a0c9082)，适配回移的 `selinux_cred` |
| AnyKernel3 | Numbersf [`47f23f7e`](https://github.com/Numbersf/AnyKernel3/commit/47f23f7ece3ef212a392ec9ea5466e5f0b55d3c7)，**v31.0 beta**；这次上游更新更换 `magiskboot` / `magiskpolicy` 二进制 |
| KPM 工具 | SukiSU_patch [`eec45788`](https://github.com/SukiSU-Ultra/SukiSU_patch/commit/eec45788c9a115e5498040298133336d6b6071dd)，仅 SukiSU-Ultra + KPM 使用 |
| SukiSU 默认普通管理器 | [`645ef986`](https://github.com/SukiSU-Ultra/SukiSU-Ultra/commit/645ef9860b9b7f900bb5d1b27e224f2c311d39c0)，UAPI 6；versionCode 41150；与正式 v4.3.0-r2 同一 main 提交，按该提交 CI 产物配对（CI 文件名仍带 r1） |
| 构建环境 | 固定 Ubuntu 22.04，显式安装依赖并验证工具；make + ccache，失败时回退官方构建脚本 |

> [!CAUTION]
> 默认组合（BakaSU `963810b7` + SUSFS `cfa08c38`）已通过完整 CI 构建（[#49718093966](https://github.com/suhuli/Action-Build-Plus/actions/runs/49718093966)），并于 2026-12-16 实机刷入验证。上一个实测通过的组合是 BakaSU `44011d7b` + SUSFS `6205b1e5`（2026-12-02），回退可用 `KSU_META=//44011d7bfb16c2a1fce585c4614128b8f10e780b` 配 `SUSFS_META=6205b1e5c24710b3b07505a2e6984dbba7dcf6a6`。其他组合或今后的依赖更新仍需单独编译和实机验收；刷入前备份当前 `boot`，异常时恢复已知可用的备份。

## 使用

1. 打开 **Actions → Build OnePlus Ace Race T Kernel → Run workflow**，选择 `main`。
2. 默认 `MANAGER_SOURCE=RESUKISU`、`KSU_META=//`、`SUSFS_META` 留空。
3. 默认不发布 Release；从成功运行的 **Artifacts** 下载刷机包。Artifacts 外层 zip 需先解压一次。
4. 管理器仅在同提交的成功 CI 产物可下载且 APK versionCode 匹配时附带；不可用则不附带，不拿旧 release 或另一个 main APK 代替。
5. 手动勾选 `RELEASE` 才发布；使用当前 AnyKernel3 beta 的构建始终标记**预发布**。

## 参数说明

| 参数 | 默认 | 说明 |
|---|---|---|
| 管理器调用方向 `MANAGER_SOURCE` | `RESUKISU` | 内核里集成哪一个 KernelSU：`RESUKISU` 为 BakaSU，`SUKISU` 为 SukiSU-Ultra；带 `_SPOOF` 的附带伪装版管理器（随机包名）。SukiSU-Ultra 管理器的 MIUIX / Material 3 界面在管理器设置里切换，不再分两个选项 |
| 内核模块实现 `KPM` | `N/A` | `KPM`/`KPN` 仅 SukiSU-Ultra 可用，BakaSU 下会自动跳过 |
| SUSFS 版本 `SUSFS_META` | 空 | 默认 BakaSU 固定 `cfa08c38`；SukiSU 自动选兼容提交。BakaSU 如需回退，可指定经过校验的旧组合或用 `-1` 关闭 |
| 构建时间 `BUILD_TIME` | `Mon Oct 24 22:45:30 UTC 2022` | 写入 `uname -v` 的时间（自动加上 `#1 SMP PREEMPT`）。默认与原厂内核一致；`F` 为实际编译时间，也可填任意时间字符串 |
| 版本参数 `KSU_META` | `//` | 格式 `分支/自定义标识/提交哈希`，三段都可留空，但两个 `/` 不能删 |
| 内核后缀 `SUFFIX` | `9-00011-g8efa13274425-ab9212784` | `uname -r` 中 `5.10.110-android12-` 之后的部分。默认与原厂内核一致；清空则使用随机字符串 |
| 内核等级 `SUBLEVEL` | 空 | 伪装内核小版本号，系统更新后内核源码未同步导致无法开机时使用 |
| `LSM_BBG` | 开 | Baseband-guard，防止基带/关键分区被恶意改写 |
| `CCM` | 开 | BBR、BBRv3 拥塞控制（只编进内核，默认算法不变，需要时用 sysctl 或调度类模块切换）。ECN 不需要编译选项，任何内核都可以用 `sysctl net.ipv4.tcp_ecn` 开关 |
| `UNICODE_BYPASS` | 开 | 修复用 Unicode 不可见字符绕过路径检测的漏洞 |
| `DROID_SPACES` / `RE_KERNEL` | 关 | Droid Spaces 容器支持 / Re:Kernel 墓碑支持 |
| `SUSFS_DEV` | 关 | 使用 SUSFS 开发分支，仅测试用 |
| `RELEASE` | 关 | 勾选后，构建成功时发布 Release；默认不发布 |
| `SPACE_NOCLEAN` / `BUILD_NOCCACHE` | 关 | 跳过磁盘清理 / 不使用 ccache |

原项目中对本机型无效的选项（ZRAM、NETFILTER、风驰调度、动态清单、SUSFS 模块打包等）已移除。ReSukiSU / SukiSU-Ultra 管理器都自带 SUSFS 设置，不需要另装 SUSFS 模块。

## 管理器与接口检查

- BakaSU 使用与固定源码**同一提交**的官方 CI 管理器，校验 APK versionCode。源码与旧 release 完全相同时，才允许使用相应 release APK。
- SukiSU 默认固定源码＋普通管理器使用已成功编译的固定 main 管理器提交；显式源码/伪装版仍按内核 **UAPI** 选择兼容正式版 / main CI。内核版本号绑定到所选 APK versionCode。不要自行混装不匹配的最新管理器。
- SukiSU `builtin` 必须开启 SUSFS，否则即使能编译也无法正常获取 root。BakaSU 可通过 `SUSFS_META=-1` 关闭。
- `scripts/susfs_ksu_check.py` 双向检查补丁所需的 KSU 符号及 KSU 调用的 `susfs_*` 实现；新 builtin 缺少 SELinux helper 的旧 SUSFS 会被拒绝。本轮增加对 BakaSU 已审查的 `my_setprocattr` 宏别名识别：要求真实函数定义、SUSFS hook 与上游 Kbuild 检测契约同时存在，不忽略缺失符号、不生成空实现。
- 该检查不是完整 C 预处理器，不验证所有类型、配置、Kbuild 可达性或运行语义，不能代替完整编译和实机测试。
- BakaSU `63ad1ea3` 起已原生集成 SUSFS priority UID filter 与 sus_path UID filter（Kconfig、supercall 守卫与包扫描后刷新），`susfs_feature_compat.py` 对其不做任何修改。

- `susfs_feature_compat.py` 在候选选择时只检查，选定后才应用真实上游 priority Kconfig，保护 ioctl 与包观察器调用，并对齐已审查的 SELinux helper 参数宽度；有效 `.config` 再验证是否启用。未知结构直接停止，不造空实现。
- 最新 BakaSU 已取消伪装管理器 CI：选择 `RESUKISU_SPOOF` 会在编译前提示改选普通 `RESUKISU`。显式旧版本仅在源码仍提供伪装构建且有同提交产物时支持；不再静默换成普通 APK。

## SUSFS 选源和回退

BakaSU 在 `SUSFS_META` 留空且未开启 `SUSFS_DEV` 时固定 `cfa08c38`；不会静默回退。SukiSU 自动选择策略不变，默认保底 `5436438b`，显式旧版保底 `31eb14ad`。不兼容的组合停止构建：所选 SUSFS 带 SELinux 类型/规则账本时，BakaSU 必须原生注册（上游 `0799a678` 及之后），否则直接报错。

- 早于 `0799a678` 的 BakaSU（如 `7b65bde0`、`548d1dda`）以前依赖本地 SELinux 桥接，桥接已移除，不能再搭配带 SELinux 账本的 SUSFS（`b0e47464` 及之后）。需要回退请保留旧刷机包，或使用下面不带账本的旧组合。
- 回退上一次 BakaSU：`KSU_META=//5b76b884c75f729a220bb317aa4a4fc78f0e0e9c`，配 `SUSFS_META=31eb14add587b0a089dfe1819f92cc94920e141e`。
- 更早 BakaSU release：`KSU_META=//239e1e8871b8fcd51a6e5b3002e0ba522fdd99fb`。
- 更早 SUSFS：`ca7093a1a26f7911987110c34a1352d74cfb1d09` 或 `82f08351fadb8b19dd6591bd14634d02ad832145`，仅用于明确的兼容性回退，不保证适合新 BakaSU。

`KSU_META` 格式仍为 `分支/自定义标识/提交哈希`。自定义分支/哈希优先于默认固定版本；未验证组合保持预发布。修改参数不会恢复已经刷入的手机。

## 构建与自动维护

- 依赖显式 apt 安装，缺少 `ccache`、编译器等必需工具时提前失败，不依赖 APT 缓存命中。
- SUSFS、Unicode 和 BBRv3 补丁失败即停止；`susfs_fixups.py` 处理本机 5.10.110 的上下文差异和 VMA 宏。
- `.github/workflows/compat-tests.yml` 在 main 推送 / PR 时跑离线回归，可本地执行：`python3 -m unittest discover -s tests -v`。
- `maintenance.yml` 每日检查 BakaSU 主线、SUSFS、SukiSU、AnyKernel3、Baseband-guard、KPM 工具并维护更新 Issue，不自动升级固定版本；GET 有限重试并尊重限流，失败不误报已最新；保留 ccache 保活。版本记录在 `config/versions.json`，测试校验与工作流固定值一致。
- 缓存清理使用 **Workflow and Cache Cleanup**，无需保留旧测试分支。本次只恢复原交互方式，不把依赖降回旧版。

## 实机验收

至少检查：开机、管理器识别与授权 root、模块 post-fs-data/service/boot-completed、重启后状态、SELinux enforcing / 隐藏开关、SUSFS 查询及已启用功能、无新增 avc/exec 异常。保留可恢复的原始 boot。

## 致谢与许可

基于 [Numbersf/Action-Build](https://github.com/Numbersf/Action-Build)。感谢 BakaSU、SukiSU-Ultra、KernelSU、simonpunk/susfs4ksu、Numbersf/AnyKernel3、osm0sis/AnyKernel3、vc-teahouse/Baseband-guard。沿用原项目许可，见 [LICENSE](LICENSE)。
