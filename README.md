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

[实车复测](#实车复测) · [实车图集](#实车图集) · [兼容性](#兼容性) · [界面预览](#界面预览) · [技术思路](#技术思路) · [相关项目](#相关项目) · [English](#english)

</div>

在一辆 **2022 款宝马 X5 40Li（X5L）** 上，我们用同一块原车中控屏，先后接通了华为、努比亚和小米手机。三条有线通道均已完成 USB 握手、全屏显示和车载音频播放。原厂无线 Apple CarPlay 和这辆车已有的 **Maps On Cluster** 仪表盘地图功能也得以保留。

> **项目现已转入技术展示阶段。** 这里记录实车结果、设计取舍和调试经验。当前没有公开安装包、源码或 MGU Store 下载源，后续是否开放分发尚未决定。

## 实车复测

**HCX 0.1.57 · USB 服务 0.1.55 · BMW iDrive 7 / MGU**

车主在这辆 X5L 上分别确认了小米有线投屏、华为 HiCar 和原厂无线 CarPlay 均可正常使用。车主反馈画面流畅、运行稳定，本轮未再遇到此前的投屏中断。此次观察限于这辆车，仍需留意偶发问题是否复现。

**导航播报和音乐可以一起听。** 在本车已验证的场景中，iPhone 通过原厂无线 CarPlay 播报导航，接入 HCX 的手机继续播放音乐或其他媒体。两路声音都从车内扬声器输出，彼此没有打断或静音。

HCX 每次只运行一个有线投屏会话。上述结果不涵盖所有手机与协议组合，也不代表支持同时显示多个桌面、混播两路音乐或所有通话场景。

## 实车图集

以下是同一辆 X5 早期测试的实拍存档（当时的 iDrive 7 版本为 0726）。本轮没有新增 0.1.57 实车照片。点击照片可查看大图。

| 原厂无线 Apple CarPlay | 小米 CarWith · USB 直连 |
| :---: | :---: |
| [![宝马原厂无线 CarPlay 主屏](carplay-bmw-id7.jpg)](carplay-bmw-id7.jpg) | [![小米 17 Pro 经 CarLife 有线通道显示 CarWith](carwith-bmw-id7.jpg)](carwith-bmw-id7.jpg) |
| **华为 HiCar · USB** | **努比亚 ICCOA CarLink · USB** |
| [![华为 HiCar 在宝马 ID7 上的全屏桌面](hicar-bmw-id7.jpg)](hicar-bmw-id7.jpg) | [![努比亚 Z60 Ultra 经 ICCOA CarLink 投屏](carlink-bmw-id7.jpg)](carlink-bmw-id7.jpg) |

第一排左侧是宝马原厂无线 CarPlay，右侧是小米 CarWith 通过 USB 投屏的桌面。两者可以按需切换。仪表盘地图沿用车辆已有方案，三种投屏协议各自的仪表盘输出能力尚未逐一验证。

## 兼容性

以下汇总这辆车**历次测试**的记录。本轮未逐一复测表中所有机型。

| 手机或功能 | 连接方式 | 这辆车上的实测结果 |
| :--- | :--- | :--- |
| 华为 Mate 80 Pro Max | HiCar · USB | 已完成握手、画面、声音与触控测试 |
| 努比亚 Z60 Ultra | ICCOA CarLink · USB | 已完成握手、全屏投影与车载音频播放 |
| 小米 17 Pro | CarWith · CarLife 4.1 有线通道 | 已完成 USB 直连并输出画面和声音 |
| iPhone | BMW 原厂无线 CarPlay | 保留原车入口和无线连接 |
| Maps On Cluster | 车辆已有的仪表盘地图方案 | 与 HCX 共存，保持原有功能 |

**小米的通道选择。** 自动识别时，HCX 为识别到的小米手机选择 CarWith。本次车主将小米投屏称为 CarLink，未附通道日志，因此仅记录小米投屏成功。表中的 ICCOA CarLink 实测机型为努比亚。

兼容性会随 MGU 硬件、iDrive 版本、手机型号与固件、USB 数据口和音频配置而变化。其他安卓设备可手动选择 CarLink 或 CarWith，具体支持情况仍需逐机验证。

## 界面预览

以下两张图由 **HCX 0.1.57** 的应用代码在开发环境渲染。USB 扫描状态和 30 fps 选项仅展示界面，实车运行参数取决于设置和手机协商结果。

### 连接首页

空闲时 HCX 不占用手机投屏接口。点击「USB 连接」开始检测。投屏中可通过右上角「···」返回菜单，查看简要日志或结束会话。

![HCX 0.1.57 连接首页，正在扫描华为手机](https://raw.githubusercontent.com/SleepyK911/HCX-for-iDrive-7/7874be41c493e3aada9c7c8226daa9e4dd316424/hcx-home.png)

### 设置与关于

连接方式依次为 **自动识别 → HiCar → CarLink → CarWith**。默认根据设备信息选择通道，也可在下一次连接前手动指定。声音、画质、帧率和显示恢复各有独立入口。

![HCX 0.1.57 设置与关于，显示画质、帧率、连接方式与恢复选项](https://raw.githubusercontent.com/SleepyK911/HCX-for-iDrive-7/7874be41c493e3aada9c7c8226daa9e4dd316424/hcx-settings.png)

## 技术思路

### 同一个 USB 口，三条独立的会话路径

| 通道 | 如何接收手机画面 |
| :--- | :--- |
| HiCar | 建立 USB NCM 数据通路，在独立会话里处理控制、媒体和输入 |
| CarLink | 通过 Android USB 配件模式建立 ICCOA 会话，分别处理控制、媒体与触控 |
| CarWith | 选择手机系统提供的 CarLife 有线入口，按通道还原命令、视频、音频和触控数据，无需另装 HCX 手机助手 |

自动识别只做首次选择。协议选定后由对应的会话处理连接，退出时释放接口。这样既保留了手动选择能力，也避免几套握手程序同时尝试占用同一部手机。

### 复用车机的显示和声音能力

三条会话共用 H.264 硬件解码、全屏图层、触控坐标映射和 SmartX 音频输出。高清档可请求 **1920 × 720、最高 60 fps**。实际分辨率和帧率以手机协商结果为准。简要日志把收包、解码、显示和音频状态分开，便于判断异常发生在哪一段。

### HiCar 启动时如何保持画面

0.1.57 在短暂切出再返回时，优先沿用仍然有效的视频资源。仅有前后台变化时，HCX 不再主动释放并重新注册视频。检测到视频持续停读或注册失败时，仍会尝试恢复。这个改动只在 HCX 内完成，沿用原版 Renderer。实车反馈与预期一致，但无法据此确定以往每次中断的原因。

## 相关项目

- [RideBili](https://github.com/SleepyK911/RideBili)　同一作者在 BMW iDrive 7 上的哔哩哔哩应用。
- [BMW MGU Offline Manager](https://github.com/SleepyK911/BMW-MGU-Offline-Manager)　在 Windows 上管理 MGU Store 来源与离线 USB 包。
- [MGU Store](https://github.com/robertnisipeanu/mgu-store)　宝马 MGU 社区应用平台。

### 参考与致谢

感谢 [OpenHC](https://github.com/GGBondLab/OpenHC)、[MiAuto](https://github.com/PiggyBackBayonet/MiAuto) 及其 [Gitee 分支](https://gitee.com/guo-zhc/MiAuto)、[OpenCarLink PC](https://github.com/xhcoding1998/Carlink)、[HyperCar](https://github.com/fw867/hypercar) 和 [WheelPlay](https://github.com/fython/wheelplay) 提供的技术参考。

HCX 关于页标注 GPL-3.0-only。上游组件保留各自的许可证和版权声明。

请在安全停车后进行设置、安装或测试，保留可回退的应用与配套服务，避免安装来源不明的包。欢迎在 [Issues](https://github.com/SleepyK911/HCX-for-iDrive-7/issues) 交流兼容性观察。附图前请遮挡车架号、配对码、账号及位置等个人信息。

## English

**HCX for iDrive 7** brings wired Huawei HiCar, ICCOA CarLink and Xiaomi CarWith to the original BMW display. The car keeps its factory wireless Apple CarPlay and existing Maps On Cluster setup.

### Tested configuration

| Vehicle | Head unit | HCX app | USB service |
| :--- | :--- | :--- | :--- |
| 2022 BMW X5 40Li (X5L) | iDrive 7 / MGU | 0.1.57 | 0.1.55 |

The owner confirmed that wired projection from a Xiaomi phone, Huawei HiCar and factory wireless CarPlay each worked smoothly. The earlier projection interruptions did not recur during this test. They may still occur under other conditions.

### Audio coexistence

**You can hear CarPlay directions while the projected phone keeps playing music.** On this X5L, navigation prompts from an iPhone using wireless Apple CarPlay and media from the phone connected to HCX both played through the car’s speakers. Neither interrupted or muted the other.

HCX runs one USB projection session at a time. This observation covers navigation guidance alongside media playback. It does not establish support for multiple desktops, two simultaneous music streams, calls or every phone and audio configuration.

### Compatibility and scope

Across tests on this car, the Huawei Mate 80 Pro Max (HiCar), Nubia Z60 Ultra (ICCOA CarLink) and Xiaomi 17 Pro (CarWith over CarLife 4.1 USB) each completed the handshake and delivered full-screen video and audio. HCX selects CarWith automatically for recognized Xiaomi phones. The latest Xiaomi test confirmed successful projection without a session log identifying the protocol.

Version 0.1.57 keeps a valid HiCar video binding when the app briefly loses focus. It can still recover if frame reads stall or registration fails. The shared Renderer is unchanged. Results may vary with MGU hardware, iDrive software, phone model, firmware, USB port and audio settings.

The [in-car photos](#实车图集) are from earlier tests. The [home and settings previews](#界面预览) were rendered by the 0.1.57 app in a development environment.

**Project status.** This independent technical showcase is unaffiliated with BMW, Apple, Huawei, Xiaomi, Baidu and ICCOA. There is no public installer, source distribution or MGU Store feed, and no release commitment. The app lists GPL-3.0-only. Upstream components retain their respective licenses and credits.

Only install or test software while safely parked. Keep a working app and service pair for rollback and avoid untrusted packages. Remove personal information before sharing screenshots in [Issues](https://github.com/SleepyK911/HCX-for-iDrive-7/issues).

---

© 2026 Kan Ning　·　独立社区项目，与 BMW、Apple、华为、小米、百度及 ICCOA 无官方关联。
