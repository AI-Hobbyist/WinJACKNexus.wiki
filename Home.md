# WinJACKNexus Wiki

WinJACKNexus 是面向 Windows x64 的模块化音频与 MIDI 路由工具：在图形化接线盘中连接 JACK 端口，把设备、调音台、原生效果、VST 宿主和子图组合成自己的处理链。

## 安装（三步）

整合包按编号顺序提供三个文件：

| 顺序 | 文件 | 作用 |
| --- | --- | --- |
| 1 | `1_安装JACK.exe` | JACK2 音频服务器 |
| 2 | `2_安装VAC.exe` | Virtual Audio Cable 虚拟音频线 |
| 3 | `3_解压WinJACKNexus.7z` | WinJACKNexus 程序本体 |

按 1 → 2 → 3 执行，详细步骤见 [安装与首次启动](Getting-Started)。

> 从 [GitHub Releases](https://github.com/AI-Hobbyist/WinJACKNexus/releases) 下载 `WJN_Release.7z`，解压后按 1 → 2 → 3 执行。

## 页面

| 页面 | 内容 |
| --- | --- |
| [安装与首次启动](Getting-Started) | 整合包三步安装、JACK 服务器设置与首次启动 |
| [功能概览](Features) | 当前提供的模块 |
| [广播与远程音频](Broadcast-System) | 多流发送、独立服务端、JSON配置、可选TLS与NGINX |
| [使用指南](User-Guide) | 各模块的入口、操作步骤与第一个信号链 |
| [术语表](Glossary) | 节点、端口、AUX、SEL 等常用名词 |
| [主题与自定义](Themes) | 切换主题、调整颜色/字体/背景、导出主题包 |
| [开发](Development) | 构建入口、接口文档与约定 |
| [常见问题](FAQ) | 安装、启动、进程优先级与窗口行为 |

## 项目状态

项目仍在持续开发。已经实现的功能以主仓库 README 和各计划书为准；规划中的功能不会因为出现在 Wiki 里就被视为可用。

## 相关链接

- [主仓库](https://github.com/AI-Hobbyist/WinJACKNexus)
- [问题反馈](https://github.com/AI-Hobbyist/WinJACKNexus/issues)
- README：[简体中文](https://github.com/AI-Hobbyist/WinJACKNexus/blob/main/README.md) · [English](https://github.com/AI-Hobbyist/WinJACKNexus/blob/main/README.en.md) · [日本語](https://github.com/AI-Hobbyist/WinJACKNexus/blob/main/README.ja.md) · [한국어](https://github.com/AI-Hobbyist/WinJACKNexus/blob/main/README.ko.md)

> 本 Wiki 目前只提供简体中文，其他语言版本待补充。
