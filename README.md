<div align="center">

# Popoff

**零注入、低开销的游戏高光自动录制与融合时间轴精剪工具**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D4?style=flat-square&logo=windows)](https://github.com/Smilucifer/Popoff-Releases/releases/latest)
[![Capture](https://img.shields.io/badge/Capture-WGC%20%E9%9B%B6%E6%B3%A8%E5%85%A5-10B981?style=flat-square)](https://github.com/Smilucifer/Popoff-Releases/releases/latest)
[![Encoder](https://img.shields.io/badge/Encoder-NVENC%20%7C%20AMF%20%7C%20QSV%20%7C%20x264-76B900?style=flat-square)](https://github.com/Smilucifer/Popoff-Releases/releases/latest)
[![Updater](https://img.shields.io/badge/Updater-%E5%86%85%E7%BD%AE%E8%87%AA%E5%8A%A8%E6%9B%B4%E6%96%B0-6366F1?style=flat-square)](https://github.com/Smilucifer/Popoff-Releases/releases/latest)
[![Release](https://img.shields.io/badge/Version-v0.3.2-E5A93C?style=flat-square)](https://github.com/Smilucifer/Popoff-Releases/releases/latest)

[立即下载最新版](https://github.com/Smilucifer/Popoff-Releases/releases/latest) · [界面预览](#界面预览) · [核心特性](#核心特性) · [下载安装与校验](#下载安装与校验) · [更新日志](#版本更新日志摘要)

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

### 1. 低开销录制
- 使用 Windows Graphics Capture 采集游戏窗口，录制在独立进程中运行，无需向游戏进程注入 DLL。
- 支持 NVIDIA NVENC、AMD AMF 和 Intel QSV 硬件编码。Popoff 会检测可用编码器，也可使用 x264 软件编码。
- 即时回放模式可保留最近 30、60 或 120 秒的画面，按热键即可保存到片段库。

### 2. 英雄联盟深度适配与多游戏支持
- **英雄联盟自动录制**支持全对局和自动高光两种模式。读条时提前采集，游戏时钟同步后定位开局。若中途开录，只保留实际录到的画面。
- **第一段高光从哪里开始？** 如果首次触发高光的击杀发生在 00:06，片段从 00:00 开始。如果发生在 00:40，片段从 00:30 开始。需要回看整个开局时，请选择「全对局录制」。
- **多游戏通用录制**：支持自定义监控游戏列表，可按游戏独立配置「窗口出现自动开录」或「热键手动启停（默认 `F9`）」。
- **全局热键书签**：局内随时按下书签热键（默认 `F8`，可自定义）打点标记精彩操作，搭配极轻本地提示音，全屏盲按也能确认生效。

### 3. 专业级快速剪辑与集锦拼接
- **融合 NLE 时间轴精剪**：支持局部放大平移、悬停雪碧图帧级预览与事件一键跳转，拖拽起止手柄即可精准定框。
- **双模式极速导出**：支持超快无损直出，以及带可选角落 Popoff 品牌水印的硬件加速帧级精准导出。
- **多段高光一键拼接（Montage）**：在同一局中选取多个高光，或从片段库跨局选择片段，调整顺序后导出集锦。

### 4. 灵活多音轨与软件进程抓音
- **开箱即收全声道**：默认完整捕获指定输出设备声音，无需繁琐路由配置即可避免漏录。
- **按软件进程精细分轨**：支持按进程单独捕获语音或通讯软件（如 KOOK、Discord、英雄联盟内置语音等），并支持独立物理分轨，导出或二次剪辑时可按需保留或静音人声。
- **实时麦克风试音**：设置页内置实时麦克风电平表与独立增益调节，开录前即可直观确认收音清晰度。

### 5. 开箱即用与自动更新
- **一体化独立安装包**：内置精简录制与媒体处理运行时，无需提前安装 OBS Studio 或手动配置 FFmpeg 环境变量。
- 应用内更新会显示中文更新日志并校验安装包的 SHA-256。录制或导出期间，安装会等到任务结束后再进行。

---

## 下载安装与校验

### 下载与安装
1. 前往本仓库 [**Releases 页面**](https://github.com/Smilucifer/Popoff-Releases/releases/latest)。
2. 下载 [Popoff_0.3.2_x64-setup.exe](https://github.com/Smilucifer/Popoff-Releases/releases/download/v0.3.2/Popoff_0.3.2_x64-setup.exe)。
3. 双击运行安装向导完成安装即可使用；已安装旧版本可直接运行新安装包覆盖升级，或在 Popoff 设置中直接点击检查更新完成一键静默升级。

### 安装包 SHA-256 完整性校验
每个正式版本都会随安装包一并发布清单文件 [`latest.json`](https://github.com/Smilucifer/Popoff-Releases/releases/latest/download/latest.json)，其中包含权威的 `sha256` 与 `sizeBytes` 字段。可在下载目录中打开 PowerShell 进行核对：

```powershell
# 计算本地下载安装包的 SHA-256（将文件名替换为实际下载的版本）
(Get-FileHash .\Popoff_0.3.2_x64-setup.exe -Algorithm SHA256).Hash.ToLower()

# 与同版本 Release 页面说明或 latest.json 中的 sha256 字段比对，完全一致即可放心安装
```

---

## 系统要求

| 项目 | 要求 / 建议 |
| --- | --- |
| **操作系统** | Windows 10（版本 2004 / Build 19041 及以上）或 Windows 11，仅支持 **64 位（x64）** |
| **显卡硬件** | 推荐支持 NVENC、AMF 或 QSV 硬件编码的显卡 |
| **磁盘空间** | 建议预留至少 10 GB 以上高速存储空间用于存放录像与切片（可在设置中自定义存储目录与自动清理上限） |

### 关于管理员权限与 Windows UIPI 的说明
- 日常游玩普通权限启动的游戏时，无需管理员权限即可正常录制游戏画面与音频。
- 当部分游戏或客户端以 **管理员身份** 运行时，受 Windows **UIPI（用户界面特权隔离）** 安全机制限制，非提权进程无法接收来自高权限窗口的全局按键事件，这会导致 **APM 统计** 与 **局内全局热键（如手动书签、启停录制与大招按键记录）** 暂时无法捕获。
- Popoff 会自动检测此类场景并在窗口顶部给出明确提示，点击 **「以管理员身份重启」** 即可完整恢复 APM 与局内热键捕获能力。

---

## 版本更新日志摘要

**v0.3.2** · 2027-01-01

> Popoff v0.3.2 改进了英雄联盟开局录制。全对局录像按游戏时钟对齐 00:00，第一段高光和后续片段都沿用原来的事件裁剪规则。

- 自动录制在读条期间提前采集画面，给录制引擎留出启动时间。启动超时后会更快重试，减少开局漏录。
- 自动高光仍保留事件前 10 秒、后 8 秒的画面，最早从游戏 00:00 开始。中途开录或重连时，录制前发生的事件不会堆在视频起点。
- 同步游戏时钟前暂存 F8 书签。读条时的书签定位到开局，开局后的书签按实际时间定位。APM 统计也会排除读条期间的键鼠操作。
- 游戏事件接口失联时，保留整局录像和已识别的高光。整局去读条改为后台处理，减少对下一局开录的影响。
- 裁剪结果通过检查并成功入库后才清理原片。处理意外中断时，下次启动会尝试恢复原片。
- 录制引擎启动期间会暂停应用更新安装和管理员重启，避免打断开录。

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
