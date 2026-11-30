<div align="center">

<img src="hcx-icon.png" alt="HCX app icon" width="96">

# HCX for iDrive 7

**华为 HiCar · ICCOA CarLink｜宝马 ID7 有线投屏**  
Beyond the Original.

[![平台](https://img.shields.io/badge/platform-BMW%20iDrive%207-14253a)](#运行环境与实测)
[![连接](https://img.shields.io/badge/connection-USB-2377b7)](#连接与退出)
[![版本状态](https://img.shields.io/badge/status-0.1.33%20vehicle%20test-c88735)](#安装渠道与发布状态)

[实车照片](#实车照片) · [功能一览](#功能一览) · [运行环境](#运行环境与实测) · [安装渠道](#安装渠道与发布状态) · [相关项目](#相关项目) · [English](#english)

</div>

HCX 面向 **BMW iDrive 7（ID7 / MGU）**。接上 USB 数据线，车机可以接收华为 HiCar 或 ICCOA CarLink 的车载桌面，并用中控触屏操作、通过车载音响播放。项目把两种投屏协议放在同一个应用里，默认自动识别，也能指定安卓 CarLink。

> **当前为项目展示与实车内测阶段。** 0.1.33 是内测版本。公开安装包、源码及 MGU Store 导入目录的进展见[安装渠道与发布状态](#安装渠道与发布状态)。

## 实车照片

拍摄于 **2022 年宝马 X5 40Li，iDrive 7 0726**。两张照片均为车主实拍。

| 华为 HiCar | ICCOA CarLink |
| :---: | :---: |
| [![HiCar 全屏车载桌面实拍](hicar-bmw-id7.jpg)](hicar-bmw-id7.jpg) | [![CarLink 全屏车载桌面实拍](carlink-bmw-id7.jpg)](carlink-bmw-id7.jpg) |

## 界面预览

以下两张由 HCX **0.1.33 应用渲染代码**在开发环境生成。

### 连接首页

USB 连接、停止连接、简要日志、设置与完全退出都在同一页。空闲时不会申请手机投屏接口。

![HCX 原生连接首页](hcx-home.png)

### 设置与关于

可切换设备识别、声音、画质和帧率。音源诊断、恢复声音和恢复显示各有独立入口。

![HCX 设置与关于](hcx-settings.png)

## 功能一览

| 功能 | 车机上的表现 |
| :--- | :--- |
| 两种 USB 投屏协议 | 华为 HiCar 与 ICCOA CarLink 独立处理各自的握手和会话 |
| 全屏与高帧率 | H.264 硬解，高清档可请求 1920 × 720、最高 60 fps；实际画质和帧率取决于协商与设备 |
| 车载声音 | 投屏音频通过 SmartX 路由到车载音响，内测版提供首播校准与手动恢复 |
| 触控 | 车机触屏操作手机的投屏界面，右上角「···」返回 HCX 菜单 |
| 画面恢复 | 首次投屏会重新绑定视频图层，CarLink 可向手机请求关键帧 |
| 简要日志 | 显示连接阶段、视频队列、关键帧请求和音源状态，便于实车拍照反馈 |

## 运行环境与实测

| 项目 | 当前范围 |
| :--- | :--- |
| 车机 | BMW iDrive 7 / MGU，具备 MGU Store 环境 |
| 手机 | 华为 HiCar 手机，或系统内置兼容 ICCOA CarLink 的安卓手机 |
| 连接方式 | 车机 USB 数据口与支持数据传输的线缆 |
| 内测结果 | 两种协议均已在项目车辆上验证有线握手、全屏画面与车载音频 |
| 实测边界 | 其他车型、车机固件和安卓手机型号仍需分别验证；当前以有线连接为主 |

## 连接与退出

1. 插入手机数据线，在 HCX 首页点「USB 连接」。
2. 按手机提示确认车联。遇到设备识别问题时，在「设置与关于」选择「安卓 · CarLink」，再重新连接。
3. 投屏时，点右上角「···」回到菜单。可查看简要日志、返回全屏或停止连接。
4. 要释放会话和 USB 资源，选择「完全退出」。设置里的画质和帧率在下次连接时生效。

## 安装渠道与发布状态

**公开安装包尚未上线。** 目前公开的是项目介绍、界面和实车结果。分发前仍需完成第三方组件授权核对和车机身份配置拆分。这里会同步更新实际可用的安装渠道。

| 发布渠道 | 安装包开放后的用法 |
| :--- | :--- |
| MGU Store | 在「来源」添加 `SleepyK911/HCX-for-iDrive-7`，选择 **Releases / 发布** |
| BMW MGU Offline Manager | 在电脑端添加同一个仓库，选择 **发布目录（catalog）**，校验并生成 USB 部署包 |
| 手动 USB | 从 Releases 取得离线 ZIP，将其中的 `mgu-repo` 放到 U 盘根目录，再由 MGU Store 同时安装 HCX 和 HCX ID7 USB 服务 |

## 相关项目

- **[RideBili](https://github.com/SleepyK911/RideBili)** 在宝马 ID7 上浏览和播放哔哩哔哩。同一维护者的车机应用。
- **[BMW MGU Offline Manager](https://github.com/SleepyK911/BMW-MGU-Offline-Manager)** 在 Windows 上管理 MGU Store 来源、比较版本并制作全量或增量 USB 包。
- **[MGU Store](https://github.com/robertnisipeanu/mgu-store)** 社区车机应用安装与分发平台。

## 反馈与致谢

遇到问题时，可在 [Issues](https://github.com/SleepyK911/HCX-for-iDrive-7/issues) 提供车型、iDrive 软件版本、手机型号与系统版本、连接协议、HCX 版本和脱敏的简要日志。

感谢 [GGBondLab/OpenHC](https://github.com/GGBondLab/OpenHC)、[MiAuto](https://github.com/PiggyBackBayonet/MiAuto) 及其 [Gitee 分支](https://gitee.com/guo-zhc/MiAuto)、[OpenCarLink PC](https://github.com/xhcoding1998/Carlink) 和 MGU Store 开发者的工作。

© 2026 Kan Ning。HCX 是独立社区项目，与 BMW、华为及 ICCOA 无官方关联。

## English

**HCX for iDrive 7** brings wired Huawei HiCar and ICCOA CarLink projection to BMW iDrive 7 (MGU). The vehicle test build has demonstrated both protocols on a 2022 BMW X5 40Li, with fullscreen projection, vehicle audio and a head-unit touch interface. The high-resolution profile can request up to 1920 × 720 at 60 fps. Actual resolution and refresh depend on the phone and head unit.

This repository currently contains the project overview, interface previews and vehicle photos. The public install package and MGU Store catalog are pending third-party distribution clearance and separation of receiver identity configuration.
