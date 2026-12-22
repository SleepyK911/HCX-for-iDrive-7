<div align="center">

<img src="hcx-icon.png" alt="HCX" width="94">

# HCX for iDrive 7

**华为 HiCar　·　ICCOA CarLink　·　小米 CarWith**  
Beyond the Original.

![平台](https://img.shields.io/badge/BMW-iDrive%207%20%2F%20MGU-163556)
![有线投屏](https://img.shields.io/badge/USB-3%20protocols-117d82)
![版本](https://img.shields.io/badge/HCX-0.1.51-2377b7)
![状态](https://img.shields.io/badge/status-technical%20showcase-555d73)

[实车图集](#实车图集) · [兼容性](#兼容性) · [界面预览](#界面预览) · [技术思路](#技术思路) · [相关项目](#相关项目) · [English](#english)

</div>

在一辆 **2022 款宝马 X5 40Li** 上，我们用同一块原车中控屏，先后接通了华为、努比亚和小米手机。三条有线通道均已完成 USB 握手、全屏显示和车载音频播放。换回 iPhone，仍可以使用宝马原厂无线 CarPlay。车上的 **Maps On Cluster** 仪表盘地图投屏也得以保留。

> **项目现已转入技术展示阶段。** 这里记录实车结果、设计取舍和调试经验。当前没有公开安装包、源码或 MGU Store 下载源，后续是否开放分发尚未决定。

## 实车图集

同一辆 X5，同一套 iDrive 7（0726）。点击照片可查看大图。

| 原厂无线 Apple CarPlay | 小米 CarWith · USB 直连 |
| :---: | :---: |
| [![宝马原厂无线 CarPlay 主屏](carplay-bmw-id7.jpg)](carplay-bmw-id7.jpg) | [![小米 17 Pro 经 CarLife 有线通道显示 CarWith](carwith-bmw-id7.jpg)](carwith-bmw-id7.jpg) |
| **华为 HiCar · USB** | **ICCOA CarLink · USB** |
| [![华为 HiCar 在宝马 ID7 上的全屏桌面](hicar-bmw-id7.jpg)](hicar-bmw-id7.jpg) | [![努比亚手机经 ICCOA CarLink 投屏](carlink-bmw-id7.jpg)](carlink-bmw-id7.jpg) |

**这四张照片中，最值得对照的是第一排。** 左边是原车提供的无线 CarPlay，右边是 HCX 通过 USB 接收的小米 CarWith。两者保留各自的连接方式，按需切换。共存指这些功能在同一辆车上保留可用，不代表两个桌面同时显示、两路音乐同时混音，或三种手机都能把地图直接送到仪表盘。

## 兼容性

| 手机或功能 | 连接方式 | 这辆车上的实测结果 |
| :--- | :--- | :--- |
| 华为 Mate 80 Pro Max | HiCar · USB | 已完成握手、画面、声音与触控测试 |
| 努比亚手机 | ICCOA CarLink · USB | 已完成握手、全屏投影与车载音频播放 |
| 小米 17 Pro | CarWith · CarLife 4.1 有线通道 | 0.1.50 已完成直连并输出画面和声音，长时间连接仍在验证 |
| iPhone | BMW 原厂无线 CarPlay | 保留原车入口和无线连接 |
| Maps On Cluster | 车辆已有的仪表盘地图方案 | 与 HCX 共存，保持原有功能 |

以上结果仅覆盖实际测试过的组合。手机系统、车机固件、USB 数据口和手机开放的车联能力都会影响兼容性。其他安卓设备可手动选择 CarLink 或 CarWith，具体支持情况仍需逐机验证。

## 界面预览

以下是用 **HCX 0.1.51** 应用渲染代码在开发环境生成的界面，实车照片见上方图集。

### 连接首页

空闲时 HCX 不占用手机投屏接口。点击「USB 连接」开始检测。投屏中可通过右上角「···」返回菜单，查看简要日志或结束会话。

![HCX 0.1.51 USB 连接首页](hcx-home.png)

### 设置与关于

连接方式依次为 **自动识别 → HiCar → CarLink → CarWith**。默认根据设备信息选择通道，也可在下一次连接前手动指定。声音、画质、帧率和显示恢复各有独立入口。

![HCX 0.1.51 设置与关于](hcx-settings.png)

## 技术思路

### 同一个 USB 口，三条独立的会话路径

| 通道 | 如何接收手机画面 |
| :--- | :--- |
| HiCar | 建立 USB NCM 数据通路，在独立会话里处理控制、媒体和输入 |
| CarLink | 通过 Android USB 配件模式建立 ICCOA 会话，分别处理控制、媒体与触控 |
| CarWith | 选择手机系统提供的 CarLife 有线入口，按通道还原命令、视频、音频和触控数据，无需另装 HCX 手机助手 |

自动识别只做首次选择。协议选定后由对应的会话处理连接，退出时释放接口。这样既保留了手动选择能力，也避免几套握手程序同时尝试占用同一部手机。

### 为什么小米已经出画，还会在一分钟后退出

小米 17 Pro 的首次直连测试里，画面和声音已经正常，随后日志记录了 USB 外层帧异常。一次 USB 读取可能只包含半个包，也可能包含多个包。若在错误的位置读取长度，后续视频数据就可能被当成下一条命令。

**0.1.51 的改动**集中在接收端。读取超时时保留已完成的字节。进入投屏后，遇到异常帧头会在有限范围内重新核对通道、内外层长度和消息类型，并请求视频关键帧。持续异常仍会停止并释放 USB。模拟测试已覆盖错位及恢复，实车长时间复测仍在进行。

### 复用车机的显示和声音能力

三条会话共用 H.264 硬件解码、全屏图层、触控坐标映射和 SmartX 音频输出。高清档可请求 **1920 × 720、最高 60 fps**。实际分辨率和帧率以手机协商结果为准。简要日志把收包、解码、显示和音频状态分开，便于判断异常发生在哪一段。

## 相关项目

- [RideBili](https://github.com/SleepyK911/RideBili)　同一作者在 BMW iDrive 7 上的哔哩哔哩应用。
- [BMW MGU Offline Manager](https://github.com/SleepyK911/BMW-MGU-Offline-Manager)　在 Windows 上管理 MGU Store 来源与离线 USB 包。
- [MGU Store](https://github.com/robertnisipeanu/mgu-store)　宝马 MGU 社区应用平台。

### 参考与致谢

感谢 [OpenHC](https://github.com/GGBondLab/OpenHC)、[MiAuto](https://github.com/PiggyBackBayonet/MiAuto) 及其 [Gitee 分支](https://gitee.com/guo-zhc/MiAuto)、[OpenCarLink PC](https://github.com/xhcoding1998/Carlink)、[HyperCar](https://github.com/fw867/hypercar) 和 [WheelPlay](https://github.com/fython/wheelplay) 提供的技术参考。

欢迎在 [Issues](https://github.com/SleepyK911/HCX-for-iDrive-7/issues) 交流兼容性观察。附图前请遮挡车架号、配对码、账号及位置等个人信息。

## English

**HCX for iDrive 7** is a technical showcase of wired Huawei HiCar, ICCOA CarLink and Xiaomi CarWith on a 2022 BMW X5 40Li. All three USB paths have demonstrated a handshake, fullscreen projection and vehicle audio. The car retains factory wireless Apple CarPlay and its existing Maps On Cluster setup.

The Xiaomi 17 Pro connected directly over the CarLife USB transport in 0.1.50. Version 0.1.51 adds bounded recovery for framing errors. Longer in-car testing is pending. There is no public download or release commitment.

---

© 2026 Kan Ning　·　独立社区项目，与 BMW、Apple、华为、小米、百度及 ICCOA 无官方关联。
