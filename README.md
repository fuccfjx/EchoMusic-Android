# EchoMusic Android（Rust 内核移植骨架）

**鸣谢：[hoowhoami/EchoMusic](https://github.com/hoowhoami/EchoMusic)（本项目所基于的原始桌面端源码）、[bileizhen/CurrentMusicX](https://github.com/bileizhen/CurrentMusicX)（音源接口与移动端设计思路参考），以及 Tauri、Rust Android 交叉编译工具链与相关开源社区项目。**

基于 [hoowhoami/EchoMusic](https://github.com/hoowhoami/EchoMusic) v2.3.4-beta.5 源码的 Android 移植工程，并参考了 [bileizhen/CurrentMusicX](https://github.com/bileizhen/CurrentMusicX) 在音源接口与移动端设计上的思路。当前交付的是 **可安装、可启动、可验证的工程骨架**（方案 B），不是功能完整的 EchoMusic Android 客户端。
最低支持Android8.0

## 目前能做什么

- Tauri v2 + Rust 后端的 Android 应用（arm64-v8a，minSdk 24）
- 移动端单页界面：示例曲目列表、播放/暂停、上一首/下一首、进度条
- 通过 Rust 命令 `get_sys_info` 读取平台、版本、Rust 版本、构建模式
- 已剔除桌面端专属功能：Windows 任务栏歌词、桌面歌词、托盘、全局快捷键、窗口控制、开机自启、自动更新、UAC、系统媒体控制、桌面壁纸、投屏等
- 可离线构建 APK（依赖已缓存的 Android SDK / Gradle）

## 为什么没有做完整移植（方案 D）

原始仓库是一个 **Electron + Vue 3 + Node.js** 桌面应用：

- 前端约 **635 个 Vue/TS 文件、约 19.8 万行代码**，重度依赖 `window.electron`；
- 渲染进程调用约 **199 个 IPC 通道**（播放器、曲库、插件、桌面歌词、托盘等）；
- 本地音乐 API 服务是 Git 子模块（当前仓库未包含），包含数百个音源接口模块；
- 音频内核是 N-API 原生模块（`echo-audio-player` 等），依赖 FFmpeg、cpal、SoundTouch，是桌面 Electron 的进程内插件，不能直接放进 Android WebView；
- 原生平台适配只有 Windows / macOS 分支，移动端需要重写。

因此在本环境/本次会话内，把完整应用移植到 Android 属于多周工程量。按此前约定“D 行不通就选 B”，当前先交付可继续开发的工程骨架与可安装 APK，后续可以按下面的路线逐块补齐，而不是停留在只能看演示页的层面。

## 已实现 / 未实现

| 模块 | 状态 |
| --- | --- |
| Tauri Android 工程、Rust 构建链 | ✅ |
| APK 打包、安装包签名（debug/release） | ✅ |
| Rust 命令桥接 | ✅（`get_sys_info`） |
| 前端移动端界面 | ✅（骨架版，示例曲目） |
| 示例曲目播放 | ✅（WebView `<audio>` + 远程示例 MP3） |
| 本地音乐库扫描 / 权限 | ✅ |
| 酷狗概念版音源接口 | ✅ |
| 登录、搜索、推荐 | ✅ |
| 歌词、封面 | ✅ |
| FFmpeg / cpal 音频内核、均衡器、空间音效 | ❌ |
| 插件系统、投屏、一起听 | ❌ |
| Android 媒体通知 / 后台播放 / MediaSession | ✅ |

## 后续路线

1. **音频内核**：在 Rust 侧接入 `symphonia` + `cpal`（或把原 `echo-audio-player` 的 FFmpeg/cpal 部分改成 JNI/Android 后端），用 Tauri command 暴露播放控制。
2. **数据层**：用 Rust 实现本地音乐扫描（MediaStore / 文件权限）与 SQLite 持久化。
3. **音源层**：把原 Node 本地服务拆成 Rust HTTP 客户端；优先做搜索、歌曲详情、播放地址解析，而不是一次迁移全部 199 个 IPC。
4. **前端**：先做移动端专用 Vue/TS 界面；完整复用原 635 个文件需要先实现 Electron API 兼容层，不建议作为第一步。
5. **Android 集成**：媒体通知、前台服务、MediaSession、耳机线控、权限申请。

## 构建

当前工程在 Android 手机上的 Ubuntu (aarch64 proot) 中构建。环境细节：

- Android SDK: `/opt/android-sdk`
- NDK: `/opt/android-sdk/ndk/27.2.12479018`
- JDK: `/usr/lib/jvm/java-17-openjdk-arm64`
- Rust targets: `aarch64-linux-android` 等已安装
- 宿主是 aarch64，而 SDK/NDK 的 Linux 工具是 x86_64，因此本机做了包装：
  - `src-tauri/.cargo/config.toml` 把 Rust 链接器/CC 指向 `/opt/android-sdk/host-ndk-wrappers/*`（调用本机 clang + NDK sysroot）
  - SDK build-tools 中的 `aapt2` 等 x86 二进制，以及 NDK 的 `llvm-readelf` 等，通过 qemu-x86_64-static 包装后运行
  - Gradle wrapper 使用华为云镜像下载发行包

在同等环境中构建：

```bash
export ANDROID_HOME=/opt/android-sdk
export NDK_HOME=/opt/android-sdk/ndk/27.2.12479018
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-arm64
export PATH="$JAVA_HOME/bin:$PATH"
source ~/.cargo/env

cd /root/workspace/echo-mobile
cargo tauri android build --debug --apk --target aarch64 --ci

