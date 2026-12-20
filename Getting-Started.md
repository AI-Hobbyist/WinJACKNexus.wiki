# 安装与首次启动

## 下载

从 [WinJACKNexus 1.1](https://github.com/AI-Hobbyist/WinJACKNexus/releases/tag/1.1) 下载 `WJN_Release.7z`。解压后按编号安装。需要核对下载文件时，可同时下载 `WJN_Release.7z.sha256`，在 PowerShell 中运行 `Get-FileHash .\WJN_Release.7z -Algorithm SHA256`，比对两者的哈希值。

从 1.0.1 升级时，请先备份工程、设置和个人主题。待音频工作结束后退出旧版，将新版解压到独立目录。若打开旧工程时出现「接线已自动转换」，请先查看转换清单，确认分支与声道顺序，再选择「另存为副本」。详见[机架与分线器](Rack-View)。

## 系统要求

- Windows x64
- JACK2（整合包的第 1 步）
- Microsoft Visual C++ 运行库（系统未安装时需要）
- Virtual Audio Cable（需要虚拟音频线时安装，整合包的第 2 步）

## 整合包内容

整合包内按安装顺序提供三个文件：

| 顺序 | 文件 | 作用 |
| --- | --- | --- |
| 1 | `1_安装JACK.exe` | 安装 JACK2 音频服务器 |
| 2 | `2_安装VAC.exe` | 安装 Virtual Audio Cable 虚拟音频线 |
| 3 | `3_解压WinJACKNexus.7z` | 解压 WinJACKNexus 程序本体 |

按编号顺序操作。只连接现有音频设备时，可以从第 1 步直接跳到第 3 步。安装驱动和音频服务通常需要管理员权限。

## 步骤 1：安装 JACK

JACK 是一个音频服务器，负责在音频应用与声卡驱动之间传递音频和 MIDI。WinJACKNexus 作为 JACK 客户端运行，所以要先安装服务器。

1. 运行 `1_安装JACK.exe`，按向导完成安装。
2. WinJACKNexus 默认在 `C:\Program Files\JACK2` 查找 `jackd.exe`。如果安装到其他位置，启动应用后要在「JACK 服务器设置」中把目录改为 `jackd.exe` 所在的文件夹。
3. 安装完成后不必手动启动 jackd；WinJACKNexus 启动时会检查 JACK 服务器，并按设置启动或提示你启动。

更多信息：[JACK 官网](https://jackaudio.org/) · [在 Windows 上使用 JACK](https://jackaudio.org/faq/jack_on_windows.html)。

## 步骤 2：按需安装 Virtual Audio Cable

Virtual Audio Cable 会创建若干条虚拟音频线。每条线有一个播放端点和一个录音端点：应用把声音送到播放端后，驱动会把这段音频转发到同一线缆的录音端，另一个应用就能录制或处理它。这样不需要物理回环线，也能把其他应用的声音接入或引出处理链。

1. 运行 `2_安装VAC.exe`，按向导完成安装。
2. 如果安装程序提示重启，请先重启再继续。
3. 安装后可以在系统音频设备中看到 VAC 的虚拟播放/录音端点。

> VAC 只负责传递声音，不会自己产生声音；要听到声音仍需要连接真实的播放设备。Virtual Audio Cable 是第三方软件，授权与使用条件以其自身许可为准。

安装后可以在接线盘的 WASAPI 输入/输出节点中选择 VAC 的虚拟线。同一条线的播放端点和录音端点内部连通，因此同一条线只能用于录制或播放其中之一，选择方法见 [设备节点](Device-Nodes)。

更多信息：[VAC 官网](https://vac.muzychenko.net/en/) · [工作原理](https://vac.muzychenko.net/en/manual/principles.htm)。

## 步骤 3：解压 WinJACKNexus

1. 用 7-Zip 或支持 7z 的解压工具打开 `3_解压WinJACKNexus.7z`。
2. 解压到你有写入权限的目录，例如 `D:\Apps\WinJACKNexus`。
3. 保留解压出来的全部子目录，不要只复制 `WinJACKNexus.exe`。
4. 如系统缺少 Microsoft Visual C++ 运行库，安装 `prerequisites/` 下的 `vc_redist.x64.exe` 和 `vc_redist.x86.exe`。32 位插件进程和扫描助手使用 x86 运行库。
5. 运行 `WinJACKNexus.exe`。

## 首次启动

启动时会先确认 JACK 服务器是否可用。没有可用服务器时，若启用了「JACK 服务器设置」中的自动启动，会先用该设置尝试启动；仍未就绪就显示模态的「JACK 服务器设置」窗口，服务器就绪后该窗口自动关闭并继续启动。直接关闭这个窗口会退出应用。

在「JACK 服务器设置」中确认 Jackd 目录、驱动、设备和采样率，然后点「启动 JACK」。初次安装可以先按默认值启动，确认服务器能够就绪，再调整采样率和缓冲。

## 进程优先级

「全局设置 → Windows 进程优先级」提供低、低于正常、正常、高于正常、高和实时六档。

- 修改会立即应用到本程序。
- 此后启动的子进程（jackd、VST 宿主进程和 VST 扫描器）沿用该设置；已经在运行的子进程保持原有优先级。
- 实时优先级可能影响整个系统的响应，并且需要额外的 Windows 权限；Windows 拒绝时会恢复原值并提示失败。

## 检查安装

- 应用能启动，并在需要时弹出「JACK 服务器设置」。
- 接线盘可以打开，能看到并添加设备、调音台等节点。
- 需要时能在系统音频设备中看到 Virtual Audio Cable 的虚拟播放/录音设备。

## 其他安装方式

如果下载的是 Actions 构建的完整包，请先安装 `prerequisites/` 中的 JACK2 与 Microsoft Visual C++ 运行库，再运行 `WinJACKNexus.exe`。要定位构建工作流和产物，见[主仓库 README](https://github.com/AI-Hobbyist/WinJACKNexus/blob/main/README.md)。

增量覆盖包只包含变更文件，需要匹配的完整安装。先备份工程和待替换文件，正常退出应用后按相对路径覆盖。首次用支持机架的版本打开旧工程时，请先阅读[旧工程迁移说明](Rack-View)。

如果启动时提示缺少 `VCRUNTIME140.dll`、`MSVCP140.dll` 等文件，请安装 Microsoft Visual C++ 2015–2022 运行库（x64 和 x86 都要装）。

## 下一步

- [功能概览](Features)
- [使用指南](User-Guide)
- [常见问题](FAQ)
