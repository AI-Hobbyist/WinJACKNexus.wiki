# 常见问题

## 从哪里下载整合包？

从 [GitHub Releases](https://github.com/AI-Hobbyist/WinJACKNexus/releases) 下载 `WJN_Release.7z`，解压后按 `1_安装JACK.exe`、`2_安装VAC.exe`、`3_解压WinJACKNexus.7z` 的顺序安装。

## 整合包里的三个文件要按顺序安装吗？

要。先装 JACK（音频服务器），再装 Virtual Audio Cable（虚拟音频线），最后解压并运行 WinJACKNexus。文件编号就是推荐顺序。

## 可以只装 JACK，不装 Virtual Audio Cable 吗？

可以。JACK 是运行所必需的；Virtual Audio Cable 只在需要虚拟音频线、把其他应用的声音接入或引出处理链时使用。

## JACK 和 Virtual Audio Cable 分别做什么？

- **JACK** 是音频服务器，负责在音频应用与声卡驱动之间传递音频和 MIDI。WinJACKNexus 作为 JACK 客户端运行。
- **Virtual Audio Cable** 创建虚拟音频线，每条线有播放和录音两个端点：应用把声音送到播放端，驱动转发到录音端，另一个应用就能接收。

## VAC 的同一条线能同时给 WASAPI 输入和输出用吗？

不能。VAC 同一条线的播放端点和录音端点内部连通，同时接输入和输出会形成自环。系统播放使用 `Line 1` 时，录制应选择 `Line 2`，后续依次类推。

## 启动时提示找不到 jackd.exe 怎么办？

打开「JACK 服务器设置」，点「浏览」把 Jackd 目录指向 `jackd.exe` 所在的文件夹。WinJACKNexus 默认到 `C:\Program Files\JACK2` 查找。

## 启动时提示缺少 VCRUNTIME140.dll 或 MSVCP140.dll 怎么办？

安装 Microsoft Visual C++ 2015–2022 运行库，x64 和 x86 两个版本都要装。当前完整包的 `prerequisites/` 目录里带有这两个安装程序。

## 安装后需要重启吗？

如果安装程序提示重启，请先重启再继续。没有提示时可以直接进行下一步。VAC 会安装音频驱动，安装完成后如果系统音频暂时不可用，重启通常可以恢复。

## 启动时没有检测到 JACK 服务器怎么办？

若启用了「JACK 服务器设置」中的自动启动，程序会先用该设置尝试启动；仍未就绪时会显示「JACK 服务器设置」窗口。在窗口中启动 JACK，服务器就绪后窗口会自动关闭并继续启动。直接关闭窗口会退出应用。

## 修改进程优先级后，已经运行的 jackd 没有变化？

设置只影响本程序和此后启动的子进程。已经在运行的 jackd、VST 宿主或扫描器会保持原优先级，重新启动它们后才会使用新设置。

## 为什么通道总览和通道详情没有跟主调音台一起最小化？

它们现在是独立的顶层窗口，各自有任务栏缩略图，因此可以单独最小化或切到前台。

## 还有别的问题？

请到 [Issues](https://github.com/AI-Hobbyist/WinJACKNexus/issues) 反馈。
