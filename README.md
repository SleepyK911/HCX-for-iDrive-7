<p align="center"><img src="hcx-settings.png" alt="HCX for iDrive 7 设置与关于界面" width="880"></p>

# HCX for iDrive 7

**Beyond the Original.** 宝马 BMW iDrive 7（ID7 / MGU）有线手机投屏项目，集成华为 HiCar 和 ICCOA CarLink，支持全屏、车载音频和触控回传。

[实车照片](#实车照片) · [车机兼容性](#车机兼容性) · [发布进度](#发布进度) · [相关项目](#相关项目) · [English](#english)

## 实车照片

| 华为 HiCar | ICCOA CarLink |
| :---: | :---: |
| ![HiCar 投屏到宝马 ID7 中控](hicar-bmw-id7.jpg) | ![CarLink 投屏到宝马 ID7 中控](carlink-bmw-id7.jpg) |

上图是宝马 X5 40Li（2022，ID7 0726）车主实拍。下图由 0.1.33 的应用渲染代码生成，展示 HCX 原生首页。

![HCX 原生连接首页](hcx-home.png)

## 车机兼容性

- 目标平台为已具备 MGU Store 的 BMW iDrive 7（ID7 / MGU）。
- 两种协议均经车机 USB 数据口连接。根据手机选择 HiCar 或 ICCOA CarLink，后者要求手机系统内置兼容的车联功能。
- 实车内测已确认两条链路均能输出画面与声音。高清档可请求最高 1920 × 720 / 60 fps，实际由车机和手机协商决定。
- 停止连接或完全退出可释放会话资源。车机端简要日志用于记录连接、画面和音源状态。

## 发布进度

本仓库目前公开项目介绍、界面和实车照片。0.1.33 是私人测试版，公开安装包与源码仍在核对第三方组件授权和车机身份配置。

正式分发计划同时提供 MGU Store 可读取的 GitHub `catalog` 发布目录和 USB 离线部署包。BMW MGU Offline Manager 将使用同一 GitHub 目录作为下载源。可安装的目录和组件会在发布页一起上线。

## 相关项目

| 项目 | 用途 |
| --- | --- |
| [RideBili](https://github.com/SleepyK911/RideBili) | 同一维护者制作的 BMW iDrive 7 车机哔哩哔哩客户端 |
| [BMW MGU Offline Manager](https://github.com/SleepyK911/BMW-MGU-Offline-Manager) | Windows 端管理 GitHub 软件源、比较组件版本、生成 MGU Store USB 部署包 |
| [MGU Store](https://github.com/robertnisipeanu/mgu-store) | 社区车机应用管理及组件发布平台 |

感谢 [GGBondLab/OpenHC](https://github.com/GGBondLab/OpenHC)、[MiAuto](https://github.com/PiggyBackBayonet/MiAuto) 及其 [Gitee 分支](https://gitee.com/guo-zhc/MiAuto)，以及 [OpenCarLink PC](https://github.com/xhcoding1998/Carlink) 的开发者和贡献者。

## English

HCX is a community project for wired Huawei HiCar and ICCOA CarLink projection on BMW iDrive 7 (ID7 / MGU). Development builds have exercised fullscreen projection, vehicle audio and touch on a BMW X5 40Li. This repository currently documents the project. Public install packages and an MGU Store catalog are pending distribution clearance.

© 2026 Kan Ning · 社区项目，与 BMW、华为及 ICCOA 无官方关联。
