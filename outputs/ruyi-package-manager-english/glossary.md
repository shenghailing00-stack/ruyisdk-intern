# Ruyi Package Manager 英译术语表

这份对照表供译稿校对使用，仅覆盖 [PR #154](https://github.com/ruyisdk/docs/pull/154) 的八篇指南。中文底稿取自 [restructure-zh 的 088dbbf](https://github.com/ruyisdk/docs/tree/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg)。

## 软件包与软件源

| 中文 | 统一英文 | 用法 |
| --- | --- | --- |
| Ruyi 包管理器 | Ruyi Package Manager | 正文可简称 Ruyi。可执行文件和命令用小写 `ruyi`。 |
| Ruyi 本体 | Ruyi itself / the Ruyi executable | 区分更新工具本身与刷新索引。 |
| 软件包 | package | 版本号用 Ruyi package version，区别于 upstream version。 |
| 软件源 | package repository | 上下文明确时简称 repository。 |
| 软件包索引 | package index | 索引仓库用 package index repository。 |
| 镜像源 | mirror | 例如 ISCAS mirror，系统镜像用 image。 |
| 分区、类别（软件包） | category | 与 `--category-is` 一致。磁盘分区用 partition。 |
| 包说明符 | package specifier | 包含版本表达式时保留示例中的引号。 |
| 版本表达式 | version expression | 单个条件可称 version constraint。 |
| 预发布版本 | prerelease | 原样保留命令输出中的 `latest-prerelease`。 |
| 解包 | extract | 源码归档用 source archive。 |

## 开发环境与设备

| 中文 | 统一英文 | 用法 |
| --- | --- | --- |
| 宿主机、主机 | host | 强调开发用途时用 development host。 |
| 目标平台 | target platform | 指生成的程序实际运行的平台。 |
| 工具链 | toolchain | GNU 上游工具链用 upstream GNU toolchain。 |
| 预置配置 | profile | 区别于一般配置文件 configuration file。 |
| Ruyi 虚拟环境 | Ruyi virtual environment | 区别于安装 Ruyi 本体使用的 Python virtual environment。 |
| 系统根目录 | sysroot | 编译和链接使用的目标系统开发文件目录。 |
| 根文件系统 | rootfs | 可用作准备 sysroot 的来源。 |
| 目标三元组 | target triple | 保留 `riscv64-unknown-linux-gnu` 等实际值。 |
| 模拟器 | emulator | QEMU 用户态模拟用 QEMU user-mode emulation。 |
| 用户态程序 | user-space program | 描述模拟器运行的程序。 |
| 构建产物 | build artifact | 明确是可执行文件时也可直接用 executable。 |
| 开发板 | development board | 上下文明确时简称 board。 |
| 硬件变体、硬件版本 | hardware variant, hardware revision | 变体可区分内存规格，版本表示硬件修订。 |
| 系统镜像 | system image | 刷写镜像用 flash an image。 |
| 块设备 | block device | 注意区分 whole disk 和 partition。 |
| 引导加载器 | bootloader | 保留 U-Boot 的原有拼写。 |

## 配置与维护

| 中文 | 统一英文 | 用法 |
| --- | --- | --- |
| 遥测模式 | telemetry mode | 模式值 `local`、`on`、`off` 原样保留。 |
| 首次运行标记 | first-run marker | 区别于遥测模式的持久化设置。 |
| 显式上传 | manual upload | 指用户主动请求上传的操作。 |
| 下载缓存 | download cache | 对应 `--distfiles`。 |
| 程序展开缓存 | program extraction cache | 对应 `--progcache`。 |
| 索引缓存 | index cache | 区别于软件包下载缓存。 |
| 链接待补充 | link pending | 原稿中的 15 处已补齐。11 处指向英文故障排查指南，4 处指向官网现有的 CoreMark 案例（`Package-Manager/cases/case1.md` 和 `case2.md`）。案例迁移后需复核路径。 |

## 校对备注

- [简介](./prod/pkg/intro.md)中的 `ruyi -h` 和 `ruyi list -h` 已与 [Ruyi 0.53.0 官方发行包](https://pypi.org/project/ruyi/0.53.0/)的英文实测输出逐行核对，内容、缩进和换行均一致。核对环境为 Ubuntu 24.04，`LC_ALL=C.UTF-8`，`LANGUAGE=en`，`COLUMNS=100`。
- [安装指南](./prod/pkg/install.md)中的 Arch Linux 版本已按 2026-12-23 的 [AUR 记录](https://aur.archlinux.org/rpc/v5/info/ruyi)和 [archlinuxcn 软件包索引](https://repo.archlinuxcn.org/x86_64/archlinuxcn.db)统一为 `0.55.0-1`。这是打包版本，命令帮助示例仍以 Ruyi 0.53.0 为准。
- 译稿沿用中文原稿的版本范围和示例。遥测行为对应 Ruyi 0.53.0。
