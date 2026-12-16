# BridgeLab 教学版 · Teaching Edition

**桥梁建模与地震分析 · Bridge modeling and seismic analysis**

[下载安装包 / Download R3 for Windows x64](https://github.com/liuxiang724590670/BridgeLab/releases/download/v1.0.0-r3/BridgeLab-1.0.0-Teaching-Setup-x64-R3.exe) · [SHA-256](https://github.com/liuxiang724590670/BridgeLab/releases/download/v1.0.0-r3/BridgeLab-1.0.0-Teaching-Setup-x64-R3.exe.sha256) · [使用指南 / User guide](Guide.txt) · [R2](https://github.com/liuxiang724590670/BridgeLab/releases/tag/v1.0.0-r2)

[English](#english) · [简体中文](#简体中文)

## 简体中文

BridgeLab 是基于 OpenSeesPy 的桌面软件，供桥梁工程科研与教学试用。可以在三维视图中建立梁、桥墩和支座模型，设置荷载与地震动，运行静力、模态和地震时程分析。在结果云图中定位峰值后，可按编号查看节点位移、单元内力和连接的力–位移曲线，导出时程，或用多条记录练习易损性与可靠度分析。

**切换语言**　首次启动默认为简体中文。点击主窗口右上角的 **中文 / English**，选择 **English** 或 **简体中文**，立即生效并记住选择。安装和卸载向导有独立的语言菜单。工程与对象名称保留原文，求解器日志、部分专业提示及详细教程可能仍使用原语言。

### 安装与升级

1. 使用 Windows 10 或 11 x64，准备 .NET Framework 4.8、支持三维显示的显卡驱动和至少 2 GB 安装空间，计算结果另计。已包含 Python 和 OpenSeesPy，可离线安装。
2. 下载上方的 `.exe` 文件。安装包未签名，请核对来源和下方的 SHA-256。GitHub 自动生成的 Source code 压缩包只含说明文件。
3. 已安装旧版时，请保存工程、停止求解、退出软件，在 Windows 设置的“应用”中卸载旧版。原工作目录会保留。安装 R3 时可选择原工作目录。工作目录发生变化后，可能需要重新关联旧结果。
4. 选择独立的程序目录和工作目录，例如 `D:\BridgeLab-Teaching` 和 `E:\BridgeLab-Data`。从开始菜单打开 **BridgeLab 教学版**。

### 第一次试用

打开 **项目 → 已算时程示例**。在 **分析与任务** 中选中已完成的任务，点击 **查看选中结果**。选择 **指定时刻／动画** 和 Y 方向，播放位移时程。

在 **结果 → 易损性 / 可靠度** 中加入全部三个示例任务，选择节点 6 的 Y 向位移，点击 **提取峰值**。三个峰值按从小到大排列约为 **2.852、6.190 和 15.141 mm**。

示例和参数仅供教学，实际工程需独立核对建模假设和数值结果。安装包内含可读的 Python 文件。本版限内部科研教学试用，未授予商业分发许可。请保留 `ThirdParty` 目录中的声明、许可及相应源码，并遵守各组件的使用条件。

## English

BridgeLab is an OpenSeesPy desktop application for bridge research and teaching. Build a 3D model with girders, piers and bearings, assign loads and ground motions, and run static, modal and earthquake time history analyses. Use contour plots to locate peak responses. Enter an object ID to inspect nodal displacements, member forces or link force–displacement curves. Export time histories or explore fragility and reliability with multiple records.

**Switch to English**　The first launch defaults to Simplified Chinese. Select **中文 / English → English** at the top right of the main window. The change takes effect immediately and is saved for future sessions. The setup and removal wizards have their own language selector. Project and object names retain their original text. Solver logs, some specialist messages and the detailed tutorial may remain in their original language.

### Install or upgrade

1. Use Windows 10 or 11 x64 with .NET Framework 4.8, a 3D-capable graphics driver and at least 2 GB for installation. Allow additional space for results. Python and OpenSeesPy are bundled for offline use.
2. Download the `.exe` linked above. The installer is unsigned. Verify its origin and the SHA-256 checksum below. GitHub’s automatic Source code archives contain only the documentation.
3. If upgrading, save your projects, stop solver jobs, close BridgeLab and uninstall the previous version in Windows Settings → Apps. Your workspace is retained. Select that folder again during setup. Moving your data may require relinking old results.
4. Choose separate folders for the application and workspace, for example `D:\BridgeLab-Teaching` and `E:\BridgeLab-Data`. Open **BridgeLab 教学版** from the Start menu.

### Try a solved example

Open **Project → Solved Example**. In **Analysis and Tasks**, select a completed task and click **View results**. Choose **Time / animation** and the Y direction to play the displacement history.

Under **Results → Fragility / Reliability**, click **Add all** to include all three example tasks. Select the Y displacement of node 6 and click **Extract peaks**. In ascending order the peaks should be approximately **2.852, 6.190 and 15.141 mm**.

The example is for teaching. Check modeling assumptions and numerical results independently before engineering use. The installer contains readable Python files. This edition is for internal research and teaching trials. No commercial redistribution rights are granted. Keep the notices, licenses and corresponding source files in `ThirdParty` and follow each component’s terms.

## 文件校验 / Verify the download

在下载目录中运行 PowerShell 命令，核对输出值。Run this PowerShell command in the download folder and compare the output.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\BridgeLab-1.0.0-Teaching-Setup-x64-R3.exe
```

**R3 SHA-256**  `4799dbe3c4ef167753cd0c4e85f91e883e1ca299ad86f79dfaaaa8b039a97ed3`

[版本说明 / Release notes](https://github.com/liuxiang724590670/BridgeLab/releases/tag/v1.0.0-r3) · [旧版下载 / Previous Chinese edition R2](https://github.com/liuxiang724590670/BridgeLab/releases/tag/v1.0.0-r2)
