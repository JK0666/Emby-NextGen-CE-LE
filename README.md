# Emby NextGen for CoreELEC and LibreELEC

**v12.5.5.8 · CoreELEC / LibreELEC**

Sync Emby libraries, browse dynamic nodes and play ISO images. This unofficial edition builds on quickmic’s Emby NextGen 12.5.5.

⚠️ 115 limits simultaneous connections. Downloads and streams on the same account can compete for available connections.

[Overview](https://jk0666.github.io/repository.jk0666/Emby-NextGen-CE-LE.html) · [Add-ons](https://jk0666.github.io/repository.jk0666/) · [Previous versions](https://jk0666.github.io/repository.jk0666/Emby-NextGen-CE-LE.html#history)

## Download · 12.5.5.8

**[1. NextGen service ↓](https://jk0666.github.io/repository.jk0666/plugin.service.emby-next-gen/plugin.service.emby-next-gen-12.5.5.8.zip)**

**[2. Video Helper ↓](https://jk0666.github.io/repository.jk0666/plugin.video.emby-next-gen/plugin.video.emby-next-gen-10.1.2.1.zip)** · v10.1.2.1

<details>
<summary><strong>简体中文</strong></summary>

先安装主服务，再手动安装 Video Helper 以浏览动态分库。与官方插件共用 ID，切换前请备份设置并核对更新来源。

基于官方 Emby NextGen 12.5.5 的非官方 CE／LE 增强版。

⚠️ 留意 115 网盘并发连接上限，同一账户同时进行多项下载或播放可能互相占线。

### 12.5.5.8 更新

- 同一 Emby 项目的多个版本共用播放进度。ISO 另核对版本、碟号及蓝光标题。离线或无法确认片源时保留本机进度。开启后会关闭明斯克修复版续播，避免重复跳转。关闭后沿用 12.5.5 原有的 Emby 续播。
- 改善剧集续播、跳片头与自动下一集的衔接。智能双线程按速度、码率及缓冲调节，连接不稳时优先保留可用的一线。
- ISO 播放后如文件编号改变，会先核对来源。无法确认时暂缓更新，保留原有记录。
- 智能双线程默认关闭，由 Kodi 直接读取。HTTP MKV 或 ISO 支持分段读取时可开启，挂载工具已提供多线下载时建议保持关闭。
- 保留智能直读、动态分库及多版本选源，兼容 Hades 3.0.1 的海报、背景、Logo 和人物图。
- 适用于 CoreELEC 和 LibreELEC。已在 CE AM6B+ 验证剧集连播，LE 本版只做离线验证。跨设备 ISO 续播及第三方播放器互通仍待实机确认。

### 功能

- **分库封面** · 启动同步后在后台更新，播放时暂缓，保留自定义封面。
- **剧集标志** · 兼容旧版 ClearLogo 链接，保留 PNG 透明背景。
- **LE 剧集选源** · 同一集播放时只询问一次，避免重复弹窗。

</details>

<details>
<summary><strong>繁體中文</strong></summary>

同步 Emby 媒體庫、瀏覽動態分庫及播放 ISO 原盤。這是以 quickmic 12.5.5 為基礎的非官方增強版。

⚠️ 留意 115 網盤並發連線上限，同一帳戶同時進行多項下載或播放可能互相佔線。

先安裝主服務，再手動安裝 Video Helper，便可瀏覽動態分庫。與官方插件共用 ID，切換來源前請備份設定並核對更新來源。

### 12.5.5.8 更新

- 同一 Emby 項目的多個版本共用播放進度。ISO 另核對版本、碟號及藍光標題。離線或無法確認片源時保留本機進度。開啟後會關閉明斯克修復版續播，避免重複跳轉。關閉後沿用 12.5.5 原有的 Emby 續播。
- 改善劇集續播、跳片頭與自動下一集的銜接。智能雙線程按速度、碼率及緩衝調節，連線不穩時優先保留可用的一線。
- ISO 播放後如檔案編號改變，會先核對來源。無法確認時暫緩更新，保留原有記錄。
- 智能雙線程預設關閉，由 Kodi 直接讀取。HTTP MKV 或 ISO 支援分段讀取時可開啟，掛載工具已提供多線下載時建議保持關閉。
- 保留智能直讀、動態分庫及多版本選源，兼容 Hades 3.0.1 的海報、背景、Logo 和人物圖。
- 適用於 CoreELEC 和 LibreELEC。已在 CE AM6B+ 驗證劇集連播，LE 本版只做離線驗證。跨機 ISO 續播及第三方播放器互通仍待實機確認。

### 功能

- 啟動同步後在背景更新分庫封面，播放時暫停，保留自訂封面。
- 兼容舊 ClearLogo 連結及透明 PNG。
- LibreELEC 播放同一集只詢問一次片源。

</details>

## Setup

Install the NextGen service first. Install Video Helper separately to browse dynamic libraries. This unofficial build shares the upstream ID. Back up settings and check your update source before switching.

## What’s new in 12.5.5.8

- Versions of the same Emby item share playback progress. ISO resume also checks the edition, disc and Blu-ray title. Progress stays local when offline or the source is uncertain. Enabling this turns off the Minsk resume fix to avoid duplicate seeks. Disable it to restore original Emby resume (12.5.5).
- Improved episode resume, intro skipping and autoplay. Smart dual connections adapt to throughput, bitrate and available buffer, keeping a working connection when the other stalls.
- If the file ID changes after ISO playback, the add-on checks the source before updating. Uncertain matches are left untouched.
- Smart dual connections are off by default. Kodi reads directly. Enable for HTTP MKV or ISO sources supporting byte ranges. Leave off if the mount already downloads in parallel.
- Includes smart direct play, dynamic libraries, version selection and artwork fixes for Hades 3.0.1.
- For CoreELEC and LibreELEC. Episode transitions tested on CE AM6B+. Offline checks only for this LE build. Cross-device ISO resume and third-party players still need device testing.

## Features

- **Library covers** refresh in the background after startup sync, wait during playback and preserve custom images.
- **Series logos** retain support for older ClearLogo links and transparent PNGs.
- **LibreELEC** asks for a source only once per episode playback.

**Interface languages** · English, Traditional Chinese and Simplified Chinese

---

[All add-ons](https://jk0666.github.io/repository.jk0666/) · [Project index](https://jk0666.github.io/repository.jk0666/Profile.html)

Unofficial CE/LE edition by JK0666, based on [quickmic’s Emby NextGen 12.5.5](https://github.com/MediaBrowser/plugin.video.emby/tree/plugin.service.emby-next-gen_12.5.5). Thanks to quickmic and forbxy for their work on ISO streaming. [Upstream project](https://github.com/MediaBrowser/plugin.video.emby).

Maintained by **JK0666**
