# Emby NextGen for CoreELEC and LibreELEC

**v12.5.5.5 · CoreELEC / LibreELEC**

Sync Emby libraries, browse dynamic nodes and play ISO images. This unofficial edition builds on quickmic’s Emby NextGen 12.5.5.

⚠️ 115 limits simultaneous connections. Downloads and streams on the same account can compete for available connections.

[Overview](https://jk0666.github.io/repository.jk0666/Emby-NextGen-CE-LE.html) · [Add-ons](https://jk0666.github.io/repository.jk0666/) · [Previous versions](https://jk0666.github.io/repository.jk0666/Emby-NextGen-CE-LE.html#history)

## Download

**[1. NextGen service ↓](https://jk0666.github.io/repository.jk0666/plugin.service.emby-next-gen/plugin.service.emby-next-gen-12.5.5.5.zip)**

**[2. Video Helper ↓](https://jk0666.github.io/repository.jk0666/plugin.video.emby-next-gen/plugin.video.emby-next-gen-10.1.2.1.zip)** · v10.1.2.1

<details>
<summary><strong>简体中文</strong></summary>

先安装主服务，再按 Kodi 提示安装 Video Helper。没有提示时可手动安装。与官方插件共用 ID，切换前请备份设置并核对更新来源。CoreELEC 验收及网盘挂载 ISO 实播仍待确认。

基于官方 Emby NextGen 12.5.5 的非官方 CE／LE 增强版。

⚠️ 留意 115 网盘并发连接上限，同一账户同时进行多项下载或播放可能互相占线。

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

</details>

<details>
<summary><strong>繁體中文</strong></summary>

同步 Emby 媒體庫、瀏覽動態分庫及播放 ISO 原盤。這是以 quickmic 12.5.5 為基礎的非官方增強版。

⚠️ 留意 115 網盤並發連線上限，同一帳戶同時進行多項下載或播放可能互相佔線。

先安裝主服務，再按 Kodi 提示安裝 Video Helper，便可瀏覽動態分庫。沒有提示時可手動安裝。與官方插件共用 ID，切換來源前請備份設定並核對更新來源。

### 功能及更新

- 啟動同步後在背景更新分庫封面，播放時暫停，保留自訂封面。兼容舊 ClearLogo 連結及透明 PNG。
- LibreELEC 播放同一集只詢問一次片源。多版本選擇可處理缺少串流資訊的光碟映像。
- Kodi 圖片快取忙碌或不可用時仍可啟動。分庫為空時重試一次，略過資料不完整的項目，並說明無法選擇分庫的原因。
- 檢查 Video Helper 是否缺失或停用，可從已啟用的插件庫安裝。
- HTTP STRM 自動辨識影片副檔名，可選用電影或劇集名稱作檔名。
- 插件模式下，Kodi 無法存取伺服器本機路徑時，可透過 Emby 原始串流播放 ISO。保留直連及共享路徑。

CoreELEC 驗收及網盤掛載 ISO 實播仍待確認。

</details>

## Setup

Install the NextGen service first. Follow Kodi’s prompt to install Video Helper for dynamic libraries, or install it manually. This unofficial build shares the upstream ID. Back up settings and check your update source before switching. CoreELEC validation and ISO playback on cloud mounts are pending.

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

**Interface languages** · English, Traditional Chinese and Simplified Chinese

---

[All add-ons](https://jk0666.github.io/repository.jk0666/) · [Project index](https://jk0666.github.io/repository.jk0666/Profile.html)

Unofficial CE/LE edition by JK0666, based on [quickmic’s Emby NextGen 12.5.5](https://github.com/MediaBrowser/plugin.video.emby/tree/plugin.service.emby-next-gen_12.5.5). ISO streaming adapted from quickmic and forbxy. [Upstream project](https://github.com/MediaBrowser/plugin.video.emby).

Maintained by **JK0666**
