# 功能概览

以下按当前源码列出模块。使用 [1.0.1 整合包](https://github.com/AI-Hobbyist/WinJACKNexus/releases/tag/1.0.1)时，请留意表中的版本说明。第一次接线可从[使用指南](User-Guide)开始。

| 模块 | 说明 |
| --- | --- |
| [接线盘](Patchbay) | 音频与 MIDI 连线、嵌套子图、工程保存与恢复、离线设备重新检测 |
| [机架与分线器](Rack-View) | 前面板参数映射、后面板接线、音频与 MIDI 分配和汇合、独立机架文件。1.0.1 之后加入 |
| [设备节点](Device-Nodes) | WASAPI 输入/输出、系统 MIDI 输入/输出 |
| [数字调音台](Mixer) / [Classic Mixer](Classic-Mixer) | 数字调音台，以及 8/16/24 通道 Classic Mixer |
| [Native Fx](Native-Fx) | Gate、31 段图示 EQ、De-Esser、Compressor、Limiter、Delay、参数 EQ、Reverb |
| [电平桥](Meterbridge) | 多通道电平显示、历史曲线与 CSV 记录 |
| [VST 宿主](VST-Host) | VST3；本地配置也支持 VST2 |
| [MIDI Tools](MIDI-Tools) | 通道拆分、16×16 矩阵、SF2/SFZ 音源加载 |
| [Control Deck](Control-Deck) | 信号开关、音效按钮、增益旋钮和峰值表。1.0.1 之后增加多声道峰值表、五类分析表盘和响度表组 |
| [广播与远程音频](Broadcast-System) | 主图多流推送、本地监听、独立 Rust 服务端与 HTTP WAV / Opus 收听。1.0.1 之后加入 |
| [主题与语言](Themes) | 主题 Token、自定义主题；简体中文、日语、英语、韩语 |
