# Emby NextGen for CoreELEC and LibreELEC

Unofficial CE/LE edition by JK0666, based on [quickmic’s Emby NextGen 12.5.5](https://github.com/MediaBrowser/plugin.video.emby/tree/plugin.service.emby-next-gen_12.5.5).

## Features

- **Library covers** refresh in the background after startup sync, wait during playback and preserve custom images.
- **Series logos** retain support for older ClearLogo links and transparent PNGs.
- **LibreELEC** asks for a source only once per episode playback.

## Updates · 12.5.5.5

- **Startup** can continue when Kodi’s image cache is busy or unavailable.
- **Libraries** retry an empty list once, skip incomplete entries and explain why nothing is selectable.
- **Video Helper** checks for missing or disabled installations and offers to install from an enabled repository.
- **HTTP STRM** detects video file extensions and optionally uses movie or episode titles as filenames.
- **ISO playback** can use Emby’s original stream in add-on mode when Kodi cannot see a server-local path. Existing direct paths and shares are preserved. Adapted from quickmic and forbxy.
- **Multi-version selection** handles disc images with missing stream details.

**Interface languages** · English, Traditional Chinese, Simplified Chinese

Upstream project: [Emby for Kodi Next Gen](https://github.com/MediaBrowser/plugin.video.emby).

---

## 简体中文

基于官方 Emby NextGen 12.5.5 的非官方 CE／LE 增强版。

### 功能

- **分库封面** · 启动同步后在后台更新，播放时暂缓，保留自定义封面。
- **剧集标志** · 兼容旧版 ClearLogo 链接，保留 PNG 透明背景。
- **LE 剧集选源** · 同一集播放时只询问一次，避免重复弹窗。

### 更新 · 12.5.5.5

- **启动** · Kodi 图片缓存忙碌或不可用时，插件仍可继续启动。
- **分库** · 列表为空时自动重试一次，跳过资料不全的项目，无可选分库时提示原因。
- **Video Helper** · 自动检查是否缺失或停用，缺失时可按提示从已启用的仓库安装。
- **HTTP STRM** · 自动识别视频扩展名，可选用片名或剧集名作为文件名。
- **ISO 原盘** · 插件模式下，Kodi 找不到服务器本地路径时可改用 Emby 原始串流，保留直连及共享路径。感谢 quickmic 和 forbxy。
- **多版本选源** · 兼容缺少音视频流信息的原盘，避免选源报错。

**界面语言** · 英语、繁体中文、简体中文

上游项目为 [Emby for Kodi Next Gen](https://github.com/MediaBrowser/plugin.video.emby)。

---

Maintained by **JK0666** · 维护者 **JK0666**
