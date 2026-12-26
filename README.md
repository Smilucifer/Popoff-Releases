<div align="center">

# Popoff

**零注入、低开销的游戏高光自动录制与融合时间轴精剪工具**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D4?style=flat-square&logo=windows)](https://github.com/Smilucifer/Popoff-Releases/releases/latest)
[![Capture](https://img.shields.io/badge/Capture-WGC%20%E9%9B%B6%E6%B3%A8%E5%85%A5-10B981?style=flat-square)](https://github.com/Smilucifer/Popoff-Releases/releases/latest)
[![Encoder](https://img.shields.io/badge/Encoder-NVENC%20%E7%A1%AC%E4%BB%B6%E7%BC%96%E7%A0%81-76B900?style=flat-square&logo=nvidia)](https://github.com/Smilucifer/Popoff-Releases/releases/latest)
[![Updater](https://img.shields.io/badge/Updater-%E5%86%85%E7%BD%AE%E8%87%AA%E5%8A%A8%E6%9B%B4%E6%96%B0-6366F1?style=flat-square)](https://github.com/Smilucifer/Popoff-Releases/releases/latest)
[![Release](https://img.shields.io/badge/Version-v0.1.0-F59E0B?style=flat-square)](https://github.com/Smilucifer/Popoff-Releases/releases/latest)

[立即下载最新版](https://github.com/Smilucifer/Popoff-Releases/releases/latest) · [界面预览](#界面预览) · [核心特性](#核心特性) · [下载安装与校验](#下载安装与校验) · [更新日志](#版本更新日志摘要v010)

</div>

---

## 界面预览

### 录像与片段库
![录像与片段库](./screenshots/library.png)
> 按游戏与对局清晰归档整局原片、高光切片与收藏片段，支持关键词搜索、条件筛选与批量管理；磁盘自动清理严格保护已收藏片段。

### 融合时间轴播放器与高光拼接
![融合时间轴播放器与高光拼接](./screenshots/player.png)
> 融合 NLE 时间轴集成事件标记、APM 操作曲线、局部缩放平移、悬停雪碧图预览、片段快速导出及多段高光一键拼接（Montage）。

### 音频多轨与软件声音设置
![音频多轨与软件声音设置](./screenshots/settings-audio.png)
> 默认完整收录指定输出设备声音，支持按软件进程单独捕获语音与音乐、物理分轨输出及实时麦克风试音电平表。

---

## 核心特性

### 1. 零影响局内性能
- **WGC 零注入采集**：基于 Windows Graphics Capture 与精简独立录制子进程，不向任何游戏进程注入 DLL，远离反作弊风险与游戏崩溃隐患。
- **纯 NVENC ASIC 硬件编码**：零 CUDA 渲染资源抢占，局内帧率与输入延迟近乎零损耗。
- **后台任务智能避让**：缩略图生成、切片整理与存储清理自动避开对局进行时段，把主机算力完整留给游戏本身。

### 2. 英雄联盟深度适配与多游戏支持
- **英雄联盟（LOL）自动识别与高光标记**：自动检测对局开始与结束，精准记录击杀、多杀、助攻、推塔、胜利、大招释放与 APM 操作强度曲线；支持 **全对局录制** 与 **自动高光切段** 双模式自由切换。
- **多游戏通用录制**：支持自定义监控游戏列表，可按游戏独立配置「窗口出现自动开录」或「热键手动启停（默认 `F9`）」。
- **全局热键书签**：局内随时按下书签热键（默认 `F8`，可自定义）打点标记精彩操作，搭配极轻本地提示音，全屏盲按也能确认生效。

### 3. 专业级快速剪辑与集锦拼接
- **融合 NLE 时间轴精剪**：支持局部放大平移、悬停雪碧图帧级预览与事件一键跳转，拖拽起止手柄即可精准定框。
- **双模式极速导出**：支持超快无损直出，以及带可选角落 Popoff 品牌水印的硬件加速帧级精准导出。
- **多段高光一键拼接（Montage）**：直接勾选单局内的多个精彩片段并自由调整顺序，一键拼接输出完整个人高光集锦。

### 4. 灵活多音轨与软件进程抓音
- **开箱即收全声道**：默认完整捕获指定输出设备声音，无需繁琐路由配置即可避免漏录。
- **按软件进程精细分轨**：支持按进程单独捕获语音或通讯软件（如 KOOK、Discord、英雄联盟内置语音等），并支持独立物理分轨，导出或二次剪辑时可按需保留或静音人声。
- **实时麦克风试音**：设置页内置实时麦克风电平表与独立增益调节，开录前即可直观确认收音清晰度。

### 5. 开箱即用与自动更新
- **一体化独立安装包**：内置精简录制与媒体处理运行时，无需提前安装 OBS Studio 或手动配置 FFmpeg 环境变量。
- **安全省心的应用内自动更新**：自动检测新版本并展示清晰中文更新日志，下载后执行 **SHA-256 强校验** 与静默覆盖升级；若当前正在录制或导出，会自动延迟等待任务安全结束后再更新，绝不损毁媒体文件。

---

## 下载安装与校验

### 下载与安装
1. 前往本仓库 [**Releases 页面**](https://github.com/Smilucifer/Popoff-Releases/releases/latest)。
2. 在最新版本的资产列表中下载 Windows 安装程序：`Popoff_<版本号>_x64-setup.exe`（当前最新版为 `Popoff_0.1.0_x64-setup.exe`）。
3. 双击运行安装向导完成安装即可使用；已安装旧版本可直接运行新安装包覆盖升级，或在 Popoff 设置中直接点击检查更新完成一键静默升级。

### 安装包 SHA-256 完整性校验
每个正式版本都会随安装包一并发布清单文件 [`latest.json`](https://github.com/Smilucifer/Popoff-Releases/releases/latest/download/latest.json)，其中包含权威的 `sha256` 与 `sizeBytes` 字段。可在下载目录中打开 PowerShell 进行核对：

```powershell
# 计算本地下载安装包的 SHA-256（将文件名替换为实际下载的版本）
(Get-FileHash .\Popoff_0.1.0_x64-setup.exe -Algorithm SHA256).Hash.ToLower()

# 与同版本 Release 页面说明或 latest.json 中的 sha256 字段比对，完全一致即可放心安装
```

---

## 系统要求

| 项目 | 要求 / 建议 |
| --- | --- |
| **操作系统** | Windows 10（版本 2004 / Build 19041 及以上）或 Windows 11，仅支持 **64 位（x64）** |
| **显卡硬件** | 推荐支持 **NVENC** 硬件编码的 NVIDIA 独立显卡（支持硬件低开销录制与快速导出） |
| **磁盘空间** | 建议预留至少 10 GB 以上高速存储空间用于存放录像与切片（可在设置中自定义存储目录与自动清理上限） |

### 关于管理员权限与 Windows UIPI 的说明
- 日常游玩普通权限启动的游戏时，无需管理员权限即可正常录制游戏画面与音频。
- 当部分游戏或客户端以 **管理员身份** 运行时，受 Windows **UIPI（用户界面特权隔离）** 安全机制限制，非提权进程无法接收来自高权限窗口的全局按键事件，这会导致 **APM 统计** 与 **局内全局热键（如手动书签、启停录制与大招按键记录）** 暂时无法捕获。
- Popoff 会自动检测此类场景并在窗口顶部给出明确提示，点击 **「以管理员身份重启」** 即可完整恢复 APM 与局内热键捕获能力。

---

## 版本更新日志摘要（`v0.1.0`）

> **发布日期**：`2026-12-27`
>
> Popoff 首个正式发行版：零注入低开销自动录制、融合时间轴精剪、多音轨与软件声音分轨、内置自动更新。

- WGC 零注入录制与纯 NVENC ASIC 硬件编码，局内零 CUDA 抢占、极低资源占用
- 英雄联盟（LOL）对局自动识别与高光标记（击杀 / 多杀 / 助攻 / 推塔 / 胜利 / 大招与 APM 曲线），支持全对局与自动高光双模式
- 多游戏通用窗口自动/手动录制，支持自定义监控游戏列表与全局热键书签
- 融合 NLE 时间轴精剪：局部放大平移、悬停雪碧图预览、片段无损/水印烧录导出、多段高光一键拼接（Montage）
- 灵活多音轨音频系统：默认完整收录指定输出设备声音，支持按软件进程单独捕获（KOOK / Discord / LOL 内置语音等）、物理分轨与实时麦克风试音电平表
- 内置应用内自动更新与 SHA-256 强校验静默覆盖升级

---

## 版权、开源许可与免责声明

### 版权声明
**Copyright © 2026 Smilucifer / Popoff. All rights reserved.**

### 捆绑的开源运行时许可
Popoff 安装包内以独立子进程形式附带以下未修改的第三方开源组件，其权利与义务受各自开源许可证约束：
- **OBS Studio / `libobs`**：遵循 **GNU General Public License v2.0 or later (GNU GPL-2.0-or-later)**，项目源码见 <https://github.com/obsproject/obs-studio>。
- **FFmpeg**：遵循 **GNU General Public License v3.0 (GNU GPL-3.0)**（采用 Gyan.dev `ffmpeg-release-essentials` 构建），项目源码见 <https://ffmpeg.org> 与 <https://www.gyan.dev/ffmpeg/builds/>。

其余底层开源组件（Tauri、Vue 3、Vite、SQLite / rusqlite、windows-rs、Tokio、reqwest 等）均遵循其各自的 MIT / Apache-2.0 / ISC / Public Domain 开源协议。

### Riot Games 合规免责声明
> Popoff isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

Popoff 未获得 Riot Games 的背书或认可，亦不代表 Riot Games 或任何正式参与制作、管理 Riot Games 旗下作品之个人或组织的观点与立场。Riot Games 及所有相关资产均为 Riot Games, Inc. 的商标或注册商标。
