# Ruyi 包管理器英文译稿

这 8 篇指南对应 [RuyiSDK 文档 PR #154](https://github.com/ruyisdk/docs/pull/154)。下表左侧链接到翻译时使用的中文原稿，右侧打开英文审阅稿。

## 中英文对照

| 中文原稿 | English draft |
| --- | --- |
| [Ruyi 包管理器简介](https://github.com/ruyisdk/docs/blob/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg/intro.md) | [Introduction to the Ruyi Package Manager](./prod/pkg/intro.md) |
| [安装 Ruyi](https://github.com/ruyisdk/docs/blob/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg/install.md) | [Install Ruyi](./prod/pkg/install.md) |
| [管理软件包](https://github.com/ruyisdk/docs/blob/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg/manage.md) | [Manage packages](./prod/pkg/manage.md) |
| [配置开发环境](https://github.com/ruyisdk/docs/blob/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg/dev-env.md) | [Set up a development environment](./prod/pkg/dev-env.md) |
| [为设备安装系统](https://github.com/ruyisdk/docs/blob/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg/flash-os.md) | [Install an operating system on a device](./prod/pkg/flash-os.md) |
| [配置与维护](https://github.com/ruyisdk/docs/blob/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg/maintenance.md) | [Configuration and maintenance](./prod/pkg/maintenance.md) |
| [Ruyi 命令详解](https://github.com/ruyisdk/docs/blob/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg/commands.md) | [Ruyi command reference](./prod/pkg/commands.md) |
| [问题排查与求助](https://github.com/ruyisdk/docs/blob/088dbbfc94adaf5ebad5bfc687a75cbb4da0368e/prod/pkg/troubleshooting.md) | [Troubleshooting and getting help](./prod/pkg/troubleshooting.md) |

## 校对与验证

- 逐篇核对正文、表格和命令示例，统一了软件源、工具链、虚拟环境等术语。详见[英译术语表与校对记录](./glossary.md)。
- 简介中的两段帮助文本已与 Ruyi 0.53.0 的英文输出逐行比对。原稿中的 15 处待补链接已补齐。
- 官网工程的中英文构建均通过。已检查 62 张表格、150 个代码块和 135 处正文内链，并在 1440、1024 和 390 像素宽度下检查了 8 篇文档的排版。

## 审阅说明

这份副本使用 GitHub 的章节链接，两篇 CoreMark 案例链接到官网仓库的英文原文。后续合入官网时使用保留 Docusaurus 标题标记和站内链接的版本，并复核案例迁移后的路径。

两组刷写流程均已核对主步骤编号、子步骤和代码块归属。安装指南补充了 `local` 模式的自动上传条件，并统一了 Arch Linux 两个渠道的版本记录。详见[中文原稿修订建议](./chinese-review-notes.md)。
