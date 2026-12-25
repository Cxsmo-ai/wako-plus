<p align="center">
  <img src="assets/wako-plus-banner-v2.png" alt="wako + for Android TV" width="680" />
</p>

<h1 align="center">wako + for Android TV</h1>

<p align="center">
  <strong>Unofficial Plus Edition of wako for Android TV</strong>, built on <code>wako beta 12.1.29-beta.3</code>.<br/>
  Installs cleanly side-by-side next to stock <strong>wako</strong> (<code>app.wako.plus</code>) and signs in to the same wako account.
</p>

<p align="center">
  <a href="https://github.com/Cxsmo-ai/wako-plus/releases/latest">
    <img src="https://img.shields.io/github/v/release/Cxsmo-ai/wako-plus?include_prereleases&style=for-the-badge&color=eab308&label=Latest%20Release" alt="Latest Release" />
  </a>
  <a href="https://github.com/Cxsmo-ai/wako-plus/releases">
    <img src="https://img.shields.io/github/downloads/Cxsmo-ai/wako-plus/total?style=for-the-badge&color=38bdf8&label=Downloads" alt="Total Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Android%20TV-API%2026%2B-3ddc84?style=for-the-badge&logo=android&logoColor=white" alt="Android TV" />
  <img src="https://img.shields.io/badge/Package-app.wako.plus-f97316?style=for-the-badge" alt="Package ID" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge" alt="License: GPLv3" />
  </a>
</p>

---

## Download & Install

Download the APK for your device from [**the latest release**](https://github.com/Cxsmo-ai/wako-plus/releases/latest).
Once installed, **wako + updates itself natively from inside the app** (`Settings → About → Software Update`) with live download telemetry, release notes, and SHA-256 verification.

### Which APK should I download?

| Your device | Download |
|---|---|
| **Nvidia Shield TV**, modern 64-bit Android TV / Google TV boxes | [**`wako-plus-arm64-v8a.apk`**](https://wako-plus-updates.cxsmo.workers.dev/dl/latest/arm64-v8a) *(recommended for 64-bit)* |
| **Fire TV**, Chromecast with Google TV, onn. box, 32-bit TV devices | [**`wako-plus-armeabi-v7a.apk`**](https://wako-plus-updates.cxsmo.workers.dev/dl/latest/armeabi-v7a) *(smallest — installs on most devices)* |
| **Not sure** / x86_64 emulator / universal | [**`wako-plus-universal.apk`**](https://wako-plus-updates.cxsmo.workers.dev/dl/latest/universal) *(works on every device, larger download)* |

> **Tip:** If an update fails with **"App not installed"**, your device may be low on storage (Android temporarily needs space for both the old and new APK). Free up space or install the architecture-specific APK (`arm64-v8a` or `armeabi-v7a`) instead of the universal build.
>
> `wako-plus.json` in each release is used by the in-app updater — you do not need to download it manually.

---

## What's Inside wako +

### 🎞️ Seek Previews & Pre-Generation
- On-device thumbnail previews while scrubbing, with **single-card** or **multi-card** modes.
- Optional **pre-generation** on the native source-loading backdrop before playback starts (with live progress, ETA, and instant *"Start watching now"*).
- Unified minimal seek bar with chapter names.

### 🎧 Spatial Audio (`15.1.12` Binaural & Passthrough)
- **15.1.12 Binaural Headphones** mode powered by **Meta XR Audio** & **32-bit float audio output** (ExoPlayer + MPV) with a **live interactive 3D virtual room** (customizable room acoustics, dimensions, panning & ear calibration, zero-restart live tuning).
- Native decoding for **Dolby Atmos** (TrueHD / E-AC-3 JOC), **Dolby AC-4**, **DTS:X / HD-MA**, **Auro-3D**, **MPEG-H**, **Audio Vivid**, and **IAMF**.
- **TV Spatial Downmix** and **Standard Passthrough** modes.

### 🎵 Detail-Screen Theme Songs
- Automatically plays movie & TV show theme music on detail screens (configurable mode, start delay, and volume).
- Prioritizes **Audio Vivid** / lossless high-res playback routed directly through Spatial Audio.

### 🈶 Next-Gen Anime & CJK Subtitles
- Native **`libass` + VSFilterMod Vmoe** extended ASS rendering in both **ExoPlayer** and **MPV** (karaoke, vector drawings, 4-corner gradients, H/V blur, Bézier movement, jitter, blend modes).
- Automatic **embedded MKV font extraction**, **CJK auto-encoding repair** (GB18030/GBK, Big5, Shift-JIS, EUC-JP, UTF-16 — zero mojibake), Noto Sans CJK fallback, and smooth **4K zero-fallback** playback.

### 📺 Native Live TV & IPTV
- Add your own **Xtream**, **M3U / M3U8**, **XMLTV**, or **Stremio** live sources with **zero channel limits** (tested with 40,000+ channels).
- Full native EPG guide, categories, favorites, recents, and ExoPlayer / MPV playback.

### ✅ Multi-Tracker Sync
- Native **PunchPlay.tv** integrated right alongside **Trakt**: watch history, scrobbling, watchlist, ratings, merged calendar, and unified comments.

### ➕ Also Included
- **Fire OS MediaCodec Bypass (VC-1 & H.264 Hi10P)** — optional toggle in Playback Settings to unlock hardware VC-1 & 10-bit H.264 decoding on Fire OS devices with automatic safe software fallback (synced via Cloud Backup).
- **Native Blu-ray Disc Menus** (BD-J & HDMV interactive menus).
- **Direct URL Playback** straight from Search.
- **Screen Brightness Control** & **Live Diagnostics Overlay**.
- **Native Wako Cloud Backup** — saves and restores all wako+ settings & trackers alongside your wako profile.
- **Built-in Wako+ Updater** — checks this repository automatically, displays full release notes, streams downloads with live speed & ETA, verifies SHA-256, and installs in-app.

---

## Screenshots

| Detail Screen & Ratings | Seek Previews | Pre-Generation |
|---|---|---|
| ![Details](assets/screenshots/1_details.jpg) | ![Seek Preview](assets/screenshots/2_seek_preview.jpg) | ![Pre-Gen](assets/screenshots/3_pregen.jpg) |

| Spatial Audio (15.1.12) | Theme Songs Settings | Anime & CJK Subtitles |
|---|---|---|
| ![Spatial Audio](assets/screenshots/4_spatial.jpg) | ![Theme Songs](assets/screenshots/7_theme_songs.jpg) | ![Subtitles](assets/screenshots/6_subtitles.jpg) |

| Live TV EPG | Native Blu-ray Menu | Built-in Software Updater |
|---|---|---|
| ![Live TV](assets/screenshots/5_live_tv.jpg) | ![Blu-ray Menu](assets/screenshots/8_bluray_menu.jpg) | ![Software Update](assets/screenshots/9_updater.jpg) |

---

## Video Demos

> **Headphones on!** All 60s theme song demos are rendered live in **`15.1.12` binaural** on Android TV.

### 🎵 Detail-Screen Theme Songs (60s)

#### The Sopranos — `12ch Audio Vivid → 15.1.12 Binaural`

https://github.com/user-attachments/assets/11fda519-0919-4990-bc85-4f9a02064bff

#### Twin Peaks — `12ch Audio Vivid → 15.1.12 Binaural`

https://github.com/user-attachments/assets/c1904260-74b6-4d34-aca9-04a45c7b5f0c

#### The X-Files — `12ch Audio Vivid → 15.1.12 Binaural`

https://github.com/user-attachments/assets/676d6a81-9aef-4405-949c-485af34b0d1b

#### Solo Leveling — `Lossless → 15.1.12 Binaural`

https://github.com/user-attachments/assets/d16a71c5-e6ac-44b8-9b27-dccf34fd4b84

### 🈶 Anime & CJK Subtitles

#### Kaguya-sama OP — `libass + VSFilterMod in ExoPlayer`

https://github.com/user-attachments/assets/a842fd99-afff-4c50-92bc-eb2736e9e669

---

## License, Attribution & Spatial Decoders (GPLv3)

The spatial audio decoders and bridges bundled in **wako +** (`15.1.12` Binaural HRTF, Audio Vivid / AVS3-P3 `av3a_bridge` & `avs3a-rust`, Sony 360RA / MPEG-H `mpegh_bridge`, Dolby `AC-4` / `AC-4 IMS` `oxideav-ac4`, Dolby Atmos / DTS:X / IAMF bridges, and Blu-ray / `mpv` spatial extensions) are built from **[Cxsmo-ai/Omniphony-EX](https://github.com/Cxsmo-ai/Omniphony-EX)** and are licensed under **GNU General Public License v3.0 (`GPL-3.0-only`)** with **GPLv3 Section 7(b)–(e) Additional Terms**.

- **License:** [`LICENSE`](LICENSE) (`GPL-3.0-only`)
- **Additional Terms & Attribution:** [`NOTICE`](NOTICE)
- **Third-Party Notices:** [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md)
- **Citation:** [`CITATION.cff`](CITATION.cff)
- **Corresponding GPLv3 Decoder Source:** [https://github.com/Cxsmo-ai/Omniphony-EX](https://github.com/Cxsmo-ai/Omniphony-EX)

Per **GPLv3 Section 7(b) and 7(c)** (see [`NOTICE`](NOTICE)), any fork, redistribution, or binary bundle **must preserve** `LICENSE`, `NOTICE`, `THIRD-PARTY-NOTICES.md`, `CITATION.cff`, and attribution crediting **Cxsmo-ai** (`https://github.com/Cxsmo-ai/Omniphony-EX`), and **must not** misrepresent the origin of these decoders or strip `Cxsmo-ai` authorship.

---

## Credits & Disclaimer

All credit for **wako** goes to its original creators ([wako-app/wako-tv-beta](https://github.com/wako-app/wako-tv-beta)).
**wako +** is an unofficial community fan mod — not an official release and not affiliated with or endorsed by the wako team.

Found a bug? Open an issue with your **Android TV device model**, **APK variant**, and **steps to reproduce**.
