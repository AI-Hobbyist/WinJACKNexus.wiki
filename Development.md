# 开发

## 构建入口

构建环境与命令以主仓库的 [开发指南](https://github.com/AI-Hobbyist/WinJACKNexus/blob/main/Develop/Development-Guide.md) 为准。

## 接口与约定

- [UI API](https://github.com/AI-Hobbyist/WinJACKNexus/blob/main/Docs/UI-API.md)
- [Node API](https://github.com/AI-Hobbyist/WinJACKNexus/blob/main/Develop/Node/Node-API.md)
- [Native Fx API](https://github.com/AI-Hobbyist/WinJACKNexus/blob/main/Develop/NativeFx/NativeFx-API.md)
- [机架前面板适配](https://github.com/AI-Hobbyist/WinJACKNexus/blob/main/Develop/Node/Rack-Front-Panel.md)涵盖虚拟节点、参数映射、端口、仪表和电源控制。
- [Control Deck 组件开发](https://github.com/AI-Hobbyist/WinJACKNexus/blob/main/Docs/ControlDeck/组件开发指南.md)介绍如何接入控制面板与公共分析控件。
- [VST 子图处理与机架参数](https://github.com/AI-Hobbyist/WinJACKNexus/blob/main/Develop/Vst/Virtual-Processing.md)说明宿主和插件进程如何交换音频块、参数和状态。

## 主题开发

主题包结构、CSS 规则和构建方式见 [制作主题包](Theme-Authoring)。

## 计划与文档

计划书、模块说明和接口文档都在主仓库的 [Docs](https://github.com/AI-Hobbyist/WinJACKNexus/tree/main/Docs) 与 [Develop](https://github.com/AI-Hobbyist/WinJACKNexus/tree/main/Develop) 目录中。

## 构建产物

- [桌面完整包](https://github.com/AI-Hobbyist/WinJACKNexus/actions/workflows/release.yml)的手动工作流生成 `WinJACKNexus-Release-x64-VST3`，只启用 VST3。
- [独立广播服务端](https://github.com/AI-Hobbyist/WinJACKNexus/actions/workflows/broadcast-server.yml)单独构建 Windows x64、Linux x64 和 Linux ARM64 目标。各平台的产物与校验文件见对应的成功运行。部署说明见[广播与远程音频](Broadcast-System)。
