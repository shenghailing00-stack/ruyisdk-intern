# Ruyi 包管理器中文原稿修订建议

以下行号对应 [PR #154](https://github.com/ruyisdk/docs/pull/154) 合入后的中文底稿（`088dbbf`）。这些是供原稿维护者审阅的建议，尚未改动中文文档。

## 建议优先处理

### 刷写流程的编号和层级

[使用 dd 的流程](https://github.com/ruyisdk/docs/blob/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg/flash-os.md#L161-L216)和[使用 fastboot 的流程](https://github.com/ruyisdk/docs/blob/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg/flash-os.md#L283-L329)在官网中分别渲染成 5 段和 4 段从 1 开始的列表。建议将每组加粗的主步骤连续编号为 1 至 6，具体操作用缩进的无序列表，代码块放到对应操作下。

| 步骤 | dd | fastboot |
| --- | --- | --- |
| 1 | 用 `lsblk` 确认目标介质 | 准备并连接设备 |
| 2 | 卸载目标介质上已挂载的分区 | 用 `fastboot devices` 核对目标 |
| 3 | 启动向导并选择配置 | 启动向导并选择配置 |
| 4 | 确认镜像下载和解包 | 确认下载并核对操作清单 |
| 5 | 输入已核实的目标路径 | 再次确认设备可访问 |
| 6 | 复核目标后写入 | 等待所有阶段结束 |

可对照[英文修订稿](./prod/pkg/flash-os.md)。渲染后检查两组编号是否连续，尤其要确认命令后的警告仍在所属步骤内。

### 明确 local 模式可能自动上传数据

[安装指南第 420 行](https://github.com/ruyisdk/docs/blob/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg/install.md#L420)只提到手动上传。建议与维护指南保持一致，表格内可改为以下文字。

> 使用数据记录在本地，可手动上传。首次交互运行时，或后续运行时存在上次上传记录且距该次上传已满 7 天，Ruyi 也可能自动上传数据。

依据为 [Ruyi 0.53.0 的上传判断逻辑](https://github.com/ruyisdk/ruyi/blob/0.53.0/ruyi/telemetry/provider.py#L475-L525)。建议保留首次运行前设置 `RUYI_TELEMETRY_OPTOUT=1` 的说明。

## 版本与下载入口

- [安装指南第 91–101 行](https://github.com/ruyisdk/docs/blob/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg/install.md#L91-L101)建议下载最新版本，链接却固定到 0.53.0。建议改用[发布列表](https://github.com/ruyisdk/ruyi/releases)，后面的文件名仍以 0.53.0 为例。
- [Arch Linux 概览表](https://github.com/ruyisdk/docs/blob/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg/install.md#L194)写的是 0.50.0，[正文](https://github.com/ruyisdk/docs/blob/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg/install.md#L215)写的是 0.52.0 系列。2026-12-23 查询 [AUR 元数据](https://aur.archlinux.org/rpc/v5/info/ruyi)和 [archlinuxcn 的 x86_64 仓库索引](https://repo.archlinuxcn.org/x86_64/archlinuxcn.db)，两者均为 `0.55.0-1`。建议表格、正文同步注明版本与核对日期。此次查询无法判断原稿两个历史版本各自的核对日期。

## 文字与格式

- [安装指南第 39 行](https://github.com/ruyisdk/docs/blob/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg/install.md#L39)可将“容错性最高”改为“可以逐步检查安装过程，发现问题后便于定位和纠正”。
- [简介第 116 行](https://github.com/ruyisdk/docs/blob/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg/intro.md#L116)的安装命令中有两个连续空格，建议写成 `ruyi install <toolchain-package-name>`。
- [Milk-V Duo 示例第 233、235 行](https://github.com/ruyisdk/docs/blob/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg/flash-os.md#L233-L237)的两段均以分号结尾。上下文能够衔接，建议请原作者确认是否原计划补充示例。若无遗漏，将两处分号改为句号即可。
