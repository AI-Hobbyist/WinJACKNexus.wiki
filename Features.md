# 功能概览

完整清单和交付状态以主仓库 README 为准。各模块的详细用法见 [使用指南](User-Guide) 和对应的模块页面。

| 模块 | 说明 |
| --- | --- |
| [接线盘](Patchbay) | 可视化音频/MIDI 连线、工程保存与恢复、子图 |
| [设备节点](Device-Nodes) | WASAPI 输入/输出、系统 MIDI 输入/输出 |
| [数字调音台](Mixer) / [Classic Mixer](Classic-Mixer) | 数字调音台，以及 8/16/24 通道 Classic Mixer |
| [Native Fx](Native-Fx) | Gate、31 段图示 EQ、De-Esser、Compressor、Limiter、Delay、参数 EQ、Reverb |
| [电平桥](Meterbridge) | 多通道电平显示、历史曲线与 CSV 记录 |
| [VST 宿主](VST-Host) | VST3；本地配置也支持 VST2 |
| [MIDI Tools](MIDI-Tools) | 通道拆分、16×16 矩阵、SF2/SFZ 音源加载 |
| [Control Deck](Control-Deck) | 信号开关、音效按钮、单声道峰值表、多声道增益旋钮 |
| [广播与远程音频](Broadcast-System) | JACK-only多流节点、独立Rust服务端、UDP推流、HTTP WAV/Opus收听；其他远程音频能力为后续规划 |
| [主题与语言](Themes) | 主题 Token、自定义主题；简体中文、日语、英语、韩语 |
