# 使用指南

本页是各模块使用方法的入口。第一次使用请先看 [安装与首次启动](Getting-Started)。

## 第一次使用

1. 启动 WinJACKNexus，确认 JACK 服务器已经就绪。
2. 在 [接线盘](Patchbay) 的「节点」库中拖入需要的节点（设备、调音台、效果等）。
3. 从输出端口拖线到输入端口，把信号接到目标节点。
4. 需要混音时打开数字调音台；需要电平/响度分析时打开电平桥。
5. 用「文件 → 保存工程」保存为 `.wjnproj`。

## 模块

| 模块 | 用途 |
| --- | --- |
| [接线盘](Patchbay) | 节点、端口、连线、子图与工程 |
| [设备节点](Device-Nodes) | WASAPI 与系统 MIDI 输入输出 |
| [数字调音台](Mixer) | 通道、AUX、Sub Mix、监听与 FX 链 |
| [Classic Mixer](Classic-Mixer) | 8/16/24 通道经典调音台 |
| [Native Fx](Native-Fx) | Gate、EQ、压缩、混响等内置效果 |
| [电平桥](Meterbridge) | 电平/响度测量、历史曲线与 CSV |
| [VST 宿主](VST-Host) | VST3/VST2 插件加载与编辑器 |
| [MIDI Tools](MIDI-Tools) | 通道拆分、16×16 矩阵、SF2/SFZ |
| [Control Deck](Control-Deck) | 信号开关、音效、峰值表、增益旋钮 |
| [术语表](Glossary) | 节点、端口、AUX、SEL 等常用名词 |
