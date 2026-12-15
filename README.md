# BridgeLab 教学版

BridgeLab 是基于 OpenSeesPy 的桥梁建模与分析桌面软件，面向科研和教学试用。可以在三维视图中建模，运行模态和地震时程分析，查看响应云图、时程曲线和峰值包络，并导出结果。

**[下载 Windows x64 安装包（约 248 MiB）](https://github.com/liuxiang724590670/BridgeLab/releases/download/v1.0.0-r2/BridgeLab-1.0.0-Teaching-Setup-x64-R2.exe)** · [安装与使用说明](Guide.txt) · [版本与校验文件](https://github.com/liuxiang724590670/BridgeLab/releases/tag/v1.0.0-r2)

## 安装

1. 使用 Windows 10 或 11 x64，准备 .NET Framework 4.8 和支持三维显示的显卡驱动。安装盘建议预留 2 GB，计算结果另计。安装包包含 Python 与 OpenSeesPy，可离线安装。
2. 下载上面的 `.exe` 文件。GitHub 自动提供的 Source code 压缩包仅含本仓库的说明文件。安装程序未签名，请先核对校验值。
3. 选择一个新的程序安装目录。工作目录默认跟随安装位置，也可取消勾选后单独指定。两个目录应当相互独立。例如程序放在 `D:\BridgeLab-Teaching`，计算数据放在 `E:\BridgeLab-Data`。
4. 如已安装旧版，请先保存工程、退出求解任务，在 Windows 设置中卸载旧版。卸载保留工作目录。旧工程的自定义任务路径不会自动迁移。

## 第一次试算

打开 **项目 → 已算时程示例**。在 **分析与任务** 中选择已完成的任务，点击 **查看选中结果**。切换到指定时刻和 Y 方向即可播放时程。

在 **结果 → 易损性 / 可靠度** 中加入三个示例任务，选择节点 6 的 Y 向位移并提取峰值。按从小到大排序，结果约为 2.852、6.190 和 15.141 mm。示例用于熟悉操作，工程应用需另行验证建模假设和计算结果。

## 文件校验

在安装包所在文件夹运行 PowerShell 命令。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\BridgeLab-1.0.0-Teaching-Setup-x64-R2.exe
```

R2 安装包的 SHA-256 应为 `a6ce00012ec6a697b129aefbe770291170e20660d50895f374f85493817a419c`。

## 使用范围

本仓库提供教学试用版的安装包与使用说明。安装包中含可读的 Python 程序文件。公开下载不代表授予商业分发许可。请保留安装目录下 `ThirdParty` 中的第三方声明、许可与对应源码，遵守各组件的使用条件。
