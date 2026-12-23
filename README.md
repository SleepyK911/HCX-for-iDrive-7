<div align="center">

<img src="hcx-icon.png" alt="HCX" width="94">

# HCX for iDrive 7

**华为 HiCar　·　ICCOA CarLink　·　小米 CarWith**  
Beyond the Original.

![平台](https://img.shields.io/badge/BMW-iDrive%207%20%2F%20MGU-163556)
![有线投屏](https://img.shields.io/badge/USB-3%20protocols-117d82)
![实测版本](https://img.shields.io/badge/HCX-0.1.57-2377b7)
![USB 服务](https://img.shields.io/badge/USB_service-0.1.55-163556)
![状态](https://img.shields.io/badge/status-technical%20showcase-555d73)

[实车验证](#实车验证) · [实车图集](#实车图集) · [界面预览](#界面预览) · [技术架构](#技术架构) · [相关项目](#相关项目) · [English](#english)

</div>

**HCX for iDrive 7** 是面向 BMW iDrive 7（MGU）的多协议有线投屏项目。华为 HiCar、ICCOA CarLink 和小米 CarWith 通过同一个 USB 接口接入，使用原车中控屏全屏显示，支持触控回传和车载音响播放。

HCX 将三套协议的连接与会话管理分开实现，复用 MGU 的硬件解码、显示和音频输出能力。在保留原厂无线 Apple CarPlay 和现有 Maps On Cluster 仪表盘地图功能的同时，**CarPlay 导航语音与 HCX 投屏音乐可通过原车音响同时播放**。

## 实车验证

**测试平台**　2022 款 BMW X5 40Li（X5L） · iDrive 7 / MGU

**HCX 0.1.57 · USB 服务 0.1.55**　华为 HiCar 与小米 CarWith（CarLife 有线通道）均完成实车复测，画面流畅，测试期间未出现投屏中断。原厂无线 Apple CarPlay 连接与导航播报正常。

### 兼容性

| 实测设备 | 投屏协议 | 连接方式 | 历次实测结果 |
| :--- | :--- | :--- | :--- |
| 华为 Mate 80 Pro Max | HiCar | USB NCM | 全屏显示、车载音频、触控回传 |
| 努比亚 Z60 Ultra | ICCOA CarLink | Android USB 配件模式（AOA） | 全屏显示、车载音频 |
| 小米 17 Pro | CarWith | CarLife 4.1 有线通道（USB） | 全屏显示、车载音频 |
| iPhone | Apple CarPlay | BMW 原厂无线连接 | 原车界面、导航语音播报 |

### 音频共存

中控屏显示 HCX 投屏界面时，iPhone 可继续通过原厂无线 CarPlay 播报导航。实测中，导航提示清晰可听，USB 投屏手机的音乐或其他媒体持续播放，两路声音均通过原车扬声器输出，互不打断或静音。

HCX 每次运行一个有线投屏会话。音频验证范围为导航播报与媒体播放。实际兼容性取决于 MGU 硬件、iDrive 版本、手机型号与固件、USB 接口及音频配置。

## 实车图集

BMW X5L · iDrive 7（0726） · 早期实车测试照片，点击可查看原图。

| 原厂无线 Apple CarPlay | 小米 CarWith · CarLife 有线通道 |
| :---: | :---: |
| [![宝马原厂无线 CarPlay 主屏](carplay-bmw-id7.jpg)](carplay-bmw-id7.jpg) | [![小米 17 Pro 经 CarLife 有线通道显示 CarWith](carwith-bmw-id7.jpg)](carwith-bmw-id7.jpg) |
| **华为 HiCar · USB** | **努比亚 ICCOA CarLink · USB** |
| [![华为 HiCar 在宝马 ID7 上的全屏桌面](hicar-bmw-id7.jpg)](hicar-bmw-id7.jpg) | [![努比亚 Z60 Ultra 经 ICCOA CarLink 投屏](carlink-bmw-id7.jpg)](carlink-bmw-id7.jpg) |

## 界面预览

**HCX 0.1.57** · 开发环境渲染的应用界面。图中 30 fps 为当前设置，实际输出由手机与车机协商。

### 连接首页

空闲时 HCX 不占用手机投屏接口。点击「USB 连接」开始检测。投屏中可通过右上角「···」返回菜单，查看简要日志或结束会话。

![HCX 0.1.57 连接首页，正在扫描华为手机](https://raw.githubusercontent.com/SleepyK911/HCX-for-iDrive-7/7874be41c493e3aada9c7c8226daa9e4dd316424/hcx-home.png)

### 设置与关于

连接方式依次为 **自动识别 → HiCar → CarLink → CarWith**。默认根据设备信息选择通道，也可在下一次连接前手动指定。声音、画质、帧率和显示恢复各有独立入口。

![HCX 0.1.57 设置与关于，显示画质、帧率、连接方式与恢复选项](https://raw.githubusercontent.com/SleepyK911/HCX-for-iDrive-7/7874be41c493e3aada9c7c8226daa9e4dd316424/hcx-settings.png)

## 技术架构

### USB 接入与协议隔离

| 协议 | 会话实现 |
| :--- | :--- |
| HiCar | 建立 USB NCM 数据通路，在独立会话里处理控制、媒体和输入 |
| ICCOA CarLink | 通过 Android USB 配件模式建立 ICCOA 会话，分别处理控制、媒体与触控 |
| 小米 CarWith | 通过 CarLife 4.1 有线通道直连，分别处理命令、视频、音频与触控数据，无需额外的手机端助手 |

自动识别模式根据 USB 设备信息选择协议，小米手机默认使用 CarWith。每次连接仅启动选定协议的握手流程，会话结束后释放 USB 接口。也可在连接前手动指定协议。

### 视频、音频与触控

三套协议共用 H.264 硬件解码、全屏图层、触控坐标映射和 SmartX 音频输出。高清模式可请求 **1920 × 720、最高 60 fps**。实际分辨率、帧率与码率由设备协商。应用分别记录数据接收、解码、显示与音频输出状态。

### HiCar 显示资源管理

从 0.1.57 起，HiCar 在短暂切换前后台时保留有效的视频资源绑定，减少重复创建纹理和缓冲区的开销。视频读取持续停滞或资源注册失败时，HCX 会尝试恢复显示。该机制在应用内实现，无需修改 MGU Store 的共享 Renderer。

## 相关项目

- [RideBili](https://github.com/SleepyK911/RideBili)　同一作者在 BMW iDrive 7 上的哔哩哔哩应用。
- [BMW MGU Offline Manager](https://github.com/SleepyK911/BMW-MGU-Offline-Manager)　在 Windows 上管理 MGU Store 来源与离线 USB 包。
- [MGU Store](https://github.com/robertnisipeanu/mgu-store)　宝马 MGU 社区应用平台。

### 参考与致谢

感谢 [OpenHC](https://github.com/GGBondLab/OpenHC)、[MiAuto](https://github.com/PiggyBackBayonet/MiAuto) 及其 [Gitee 分支](https://gitee.com/guo-zhc/MiAuto)、[OpenCarLink PC](https://github.com/xhcoding1998/Carlink)、[HyperCar](https://github.com/fw867/hypercar) 和 [WheelPlay](https://github.com/fython/wheelplay) 提供的技术参考。

### 项目与许可

本仓库用于展示 HCX 的技术架构与实车验证结果。目前未公开源代码、安装包或 MGU Store 下载源。HCX 应用标注 GPL-3.0-only，上游组件保留各自的许可证和版权声明。

请在安全停车后进行安装、设置与测试，保留可回退的应用与配套服务，避免安装来源不明的软件包。在 [Issues](https://github.com/SleepyK911/HCX-for-iDrive-7/issues) 提交兼容性信息时，请遮挡车架号、配对码、账号和位置等个人信息。

## English

**HCX for iDrive 7** integrates Huawei HiCar, ICCOA CarLink and Xiaomi CarWith with BMW’s MGU head unit. All three use the same USB port and share a full-screen display, touch input and audio output through the vehicle’s speakers. The integration preserves factory wireless Apple CarPlay and the vehicle’s existing Maps On Cluster setup.

### Tested configuration

| Vehicle | Head unit | HCX app | USB service |
| :--- | :--- | :--- | :--- |
| 2022 BMW X5 40Li (X5L) | iDrive 7 / MGU | 0.1.57 | 0.1.55 |

In testing with HCX 0.1.57, **Huawei HiCar** and **Xiaomi CarWith over the CarLife USB transport** both delivered smooth, uninterrupted projection. Factory wireless Apple CarPlay remained available for navigation and voice guidance.

### Device compatibility

The following configurations have been tested on the X5L across HCX builds.

| Device | Projection system | Connection | Verified functions |
| :--- | :--- | :--- | :--- |
| Huawei Mate 80 Pro Max | HiCar | USB NCM | Full-screen video, audio and touch input |
| Nubia Z60 Ultra | ICCOA CarLink | Android Open Accessory (AOA) over USB | Full-screen video and audio |
| Xiaomi 17 Pro | CarWith | CarLife 4.1 over USB | Full-screen video and audio |
| iPhone | Apple CarPlay | Factory wireless connection | CarPlay interface and navigation prompts |

### Audio coexistence

**Apple CarPlay navigation prompts remain audible while HCX plays media from the USB-connected phone.** During testing, the iPhone delivered spoken directions over factory wireless CarPlay while the HCX session stayed on screen. Both audio streams played through the vehicle’s speakers without interrupting or muting each other.

HCX runs one wired projection session at a time. Audio testing covered navigation prompts alongside media playback. Compatibility varies with MGU hardware, iDrive version, phone model and firmware, USB port and audio configuration.

### Architecture

Each protocol manages its own handshake and session. HCX selects CarWith for recognized Xiaomi devices by default and offers manual protocol selection before connection. Only the selected protocol opens a session. HCX releases the USB interface when the session ends.

The three implementations share hardware H.264 decoding, touch coordinate mapping and SmartX audio output. HCX can request **1920 × 720 at up to 60 fps**. The negotiated stream determines the actual resolution, frame rate and bitrate.

In version 0.1.57, HiCar retains valid video resources when the app briefly loses focus. HCX can still initiate recovery if frame reads stall or resource registration fails. This requires no changes to the shared MGU Store Renderer.

The [in-car photos](#实车图集) are from earlier tests. The [home and settings previews](#界面预览) were rendered by the 0.1.57 app in a development environment.

### Project status and licensing

This repository documents the architecture and in-car testing of HCX. The project currently offers no public source code, installer or MGU Store feed. The app lists GPL-3.0-only. [Upstream projects](#参考与致谢) retain their respective licenses and copyright notices.

HCX is an independent project with no official affiliation with BMW, Apple, Huawei, Xiaomi, Baidu or ICCOA.

Only install or test software while safely parked. Keep a working app and service pair for rollback and avoid untrusted packages. Remove personal information before sharing screenshots in [Issues](https://github.com/SleepyK911/HCX-for-iDrive-7/issues).

---

© 2026 Kan Ning　·　独立社区项目，与 BMW、Apple、华为、小米、百度及 ICCOA 无官方关联。
