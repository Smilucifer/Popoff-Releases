# Third-Party Notices & License Information

## 版权声明 / Copyright

**Copyright © 2026 Smilucifer / Popoff. All rights reserved.**

Popoff 应用程序本体（包括但不限于源代码、界面设计与交互、图标及品牌视觉资产）受著作权法保护，保留所有权利。未经书面许可，不得对 Popoff 本体进行再分发、反编译或商业转售。

Popoff 在运行与分发过程中集成了以下第三方开源软件与运行库；这些第三方组件各自归其原始著作权人所有，并继续遵循其对应的开源许可证条款。

---

## 捆绑的 GNU GPL 运行时组件（独立子进程隔离）

Popoff 遵循独立进程边界原则，通过标准跨进程通信（IPC）或外部命令行调用下述未修改的开源运行时二进制文件，不将 GPL 代码静态链接至主程序，亦不向任何游戏进程注入 DLL。

### 1. OBS Studio / `libobs`
- **许可证**：GNU General Public License v2.0 or later (**GNU GPL-2.0-or-later**)
- **项目与源码地址**：<https://github.com/obsproject/obs-studio>
- **许可证全文**：<https://www.gnu.org/licenses/old-licenses/gpl-2.0.html>
- **使用说明**：Popoff 随安装包附带未经修改的最小化 `libobs` 运行时子集（`obs.dll`、着色器数据及 5 个零注入白名单模块：`win-capture`、`win-wasapi`、`obs-nvenc`、`obs-ffmpeg`、`obs-outputs`，以及辅助程序 `obs-nvenc-test.exe` 与 `obs-ffmpeg-mux.exe`），并在独立录制子进程 `popoff-recorder.exe` 中加载运行。所有 `graphics-hook*` 游戏注入组件均被显式剔除。

### 2. FFmpeg
- **许可证**：GNU General Public License v3.0 (**GNU GPL-3.0**)
- **官方项目与源码地址**：<https://ffmpeg.org>
- **预编译分发来源（gyan.dev essentials build）**：<https://www.gyan.dev/ffmpeg/builds/>
- **许可证全文**：<https://www.gnu.org/licenses/gpl-3.0.html>
- **使用说明**：Popoff 随安装包附带未经修改的 `ffmpeg.exe` 静态可执行文件（来自 gyan.dev `ffmpeg-release-essentials` 发行版），仅通过外部子进程命令行调用，用于片段无损剪辑、逐帧精准转码、角落水印烧录、悬停雪碧图生成以及多段高光拼接（Montage）。

> **GPL 源码获取说明**：上述 OBS Studio (`libobs`) 与 FFmpeg 二进制均为上游官方或 gyan.dev 发布的未修改版本，对应完整源代码可直接从上方链接获取。如您在获取对应版本源代码时遇到困难，可通过发布仓库 Issues 联系维护者获取协助。

---

## 核心开源依赖组件（MIT / Apache-2.0 / ISC / Public Domain）

Popoff 的前端界面与 Rust 桌面后端使用了以下核心开源库与工具链组件：

| 组件名称 | 用途说明 | 许可证 | 项目地址 |
| --- | --- | --- | --- |
| **Tauri** (`tauri`, `tauri-build`, `@tauri-apps/api`, `tauri-plugin-single-instance`) | 跨平台轻量桌面应用框架与单实例保护 | MIT / Apache-2.0 | <https://tauri.app> |
| **Vue 3** (`vue`) | 响应式前端用户界面框架 | MIT | <https://vuejs.org> |
| **Vite** (`vite`, `@vitejs/plugin-vue`) | 前端构建与开发服务器工具 | MIT | <https://vite.dev> |
| **TypeScript** (`typescript`, `vue-tsc`) | 静态类型系统与模板类型检查 | Apache-2.0 / MIT | <https://www.typescriptlang.org> |
| **SQLite**（随 `rusqlite` 内置） | 本地嵌入式关系型数据库引擎 | Public Domain | <https://www.sqlite.org/copyright.html> |
| **rusqlite** | Rust SQLite 安全绑定层 | MIT | <https://github.com/rusqlite/rusqlite> |
| **windows-rs** (`windows`) | Rust 官方 Win32 / COM / WASAPI 系统 API 绑定 | MIT / Apache-2.0 | <https://github.com/microsoft/windows-rs> |
| **Tokio** (`tokio`) | Rust 异步运行时 | MIT | <https://tokio.rs> |
| **reqwest** | Rust 异步 HTTP/HTTPS 客户端（用于更新清单检查与下载） | MIT / Apache-2.0 | <https://github.com/seanmonstar/reqwest> |
| **Serde & serde_json** | Rust 序列化与 JSON 解析框架 | MIT / Apache-2.0 | <https://serde.rs> |
| **anyhow / thiserror** | Rust 结构化与上下文错误处理库 | MIT / Apache-2.0 | <https://github.com/dtolnay/anyhow> |
| **chrono** | Rust 日期与时间处理库 | MIT / Apache-2.0 | <https://github.com/chronotope/chrono> |
| **tracing & tracing-subscriber** | 结构化诊断日志框架 | MIT | <https://github.com/tokio-rs/tracing> |
| **libloading** | 动态链接库（`obs.dll`）安全加载封装 | ISC | <https://github.com/nagisa/rust_libloading> |
| **sha2** (RustCrypto) | SHA-256 完整性校验算法实现 | MIT / Apache-2.0 | <https://github.com/RustCrypto/hashes> |
| **uuid** | 唯一标识符生成库 | MIT / Apache-2.0 | <https://github.com/uuid-rs/uuid> |
| **base64** | Base64 编解码库 | MIT / Apache-2.0 | <https://github.com/marshallpierce/rust-base64> |

以上双许可（MIT / Apache-2.0）组件按 MIT 或 Apache-2.0 任一许可条款使用；所有组件均按“原样（AS IS）”提供，不附带任何明示或默示担保。完整许可条款请参阅各项目官方仓库中的 `LICENSE` / `NOTICE` 文件。

---

## Riot Games 官方合规免责声明（Legal Jibber Jabber）

> Popoff isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

**中文说明**：Popoff 未获得 Riot Games 的背书或认可，亦不代表 Riot Games 或任何正式参与制作、管理 Riot Games 旗下作品之个人或组织的观点与立场。Riot Games 及所有相关资产（包括《英雄联盟 / League of Legends》）均为 Riot Games, Inc. 的商标或注册商标。

Popoff 对《英雄联盟》对局与高光事件的识别仅依赖 Riot Games 官方本地只读接口（Live Client Data API）与 Windows Graphics Capture（WGC）零注入窗口采集，不读取或修改游戏进程内存，不注入任何 DLL，亦不提供任何影响对局公平性的功能。
