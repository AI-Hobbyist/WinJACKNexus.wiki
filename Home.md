# WinJACKNexus Wiki

WinJACKNexus 是 Windows x64 上的实时音频处理与 MIDI 路由工具，可用作直播机架。用接线盘连接 JACK 端口，把常用设备收进机架，再从控制面板调节增益、切换信号和观察电平。

## 第一次使用

1. 从 [GitHub Releases](https://github.com/AI-Hobbyist/WinJACKNexus/releases) 下载 `WJN_Release.7z`。按[安装与首次启动](Getting-Started)配置 JACK，需要虚拟音频线时再安装 VAC。
2. 打开[接线盘](Patchbay)，按[使用指南](User-Guide)把录音设备接到电平探针，确认有信号后保存工程。
3. 需要进一步处理声音时，添加[调音台](Mixer)、[原生效果](Native-Fx)或 [VST 插件](VST-Host)。

> **[1.1 发行说明](https://github.com/AI-Hobbyist/WinJACKNexus/releases/tag/1.1)**　1.1 整合包包含机架视图、分线器、广播推流节点、多声道峰值表、分析表盘和响度表组。从 1.0.1 升级时请先备份工程，查看[接线转换说明](Rack-View)，确认后另存副本。

## 按任务查找

| 页面 | 内容 |
| --- | --- |
| [功能概览](Features) · [使用指南](User-Guide) | 选择模块，搭建第一条音频链路 |
| [接线盘](Patchbay) · [设备节点](Device-Nodes) | 添加音频和 MIDI 设备，连线、定位、恢复离线设备 |
| [机架与分线器](Rack-View) | 在前后面板操作设备，分配或汇合信号，转换旧工程，复用 `.wjnrack` |
| [Control Deck](Control-Deck) · [电平表桥](Meterbridge) | 布置置顶控件，观察波形、频谱和响度，记录 CSV |
| [广播与远程音频](Broadcast-System) | 配置独立服务端，推送多条流，复制 WAV 或 Opus 收听地址 |
| [术语表](Glossary) | 节点、端口、AUX、SEL 等常用名词 |
| [主题与自定义](Themes) | 切换主题、调整颜色/字体/背景、导出主题包 |
| [开发](Development) | 构建入口、接口文档与约定 |
| [常见问题](FAQ) | 安装、启动、快捷栏、插孔占用和旧工程迁移 |

## 相关链接

- [主仓库](https://github.com/AI-Hobbyist/WinJACKNexus)
- [问题反馈](https://github.com/AI-Hobbyist/WinJACKNexus/issues)
- README：[简体中文](https://github.com/AI-Hobbyist/WinJACKNexus/blob/main/README.md) · [English](https://github.com/AI-Hobbyist/WinJACKNexus/blob/main/README.en.md) · [日本語](https://github.com/AI-Hobbyist/WinJACKNexus/blob/main/README.ja.md) · [한국어](https://github.com/AI-Hobbyist/WinJACKNexus/blob/main/README.ko.md)

> 本 Wiki 目前只提供简体中文，其他语言版本待补充。
