# OmniFetch for Android — v1.10.18

## What's New in v1.10.18

- **Music Cover Artwork in Both In-App & Private Safe Players:** Added a shared cached `TrackArtworkLoader` that resolves album/cover artwork from embedded ID3/MP4 tags, direct download thumbnails, and matching entries in your Downloads database (by URI or normalized title/filename). Cover art now displays across the full-screen **Now Playing** screen (with matching dynamic gradient), the **Audio** tab docked player bar, **Audio** list rows, the floating mini-player bar on other tabs, and lock-screen media notifications.
- **Private Safe Thumbnail Preservation:** Upgraded `PrivateVaultManager.saveEncryptedThumbnailFromUrl` to support `http(s)://`, `file://`, and `content://` thumbnails with a browser `User-Agent` and empty-write cleanup so encrypted sidecar artwork stays intact in **Private Safe** audio rows, mini-player bar, and full-screen player.

---

## Key Features

- **Multi-Platform Downloading:** YouTube (`NewPipeExtractor` fast native pipeline + `yt-dlp` fallback), Facebook, Instagram, and other `yt-dlp`-supported sites.
- **Single & Multi-Image Downloading:** Download single or multiple Facebook & Instagram images directly from the **Add Link** sheet in best quality `.jpg` or `.png` (configurable in Settings).
- **Playlist & Batch Downloads:** Full-screen **Playlist download** selector (`Select all`, checkboxes, thumbnails, duration badges) with a two-step quality picker for YouTube, Facebook, and Instagram collections.
- **High-Speed Parallel Engine:** 4–6 parallel HTTP Range streams (`256 KB` buffers) with resume, automatic retries, byte-completeness checks, atomic FFmpeg mux/MP3 (ID3v2.3 + Xing), and H.264 preference over AV1 for smooth hardware playback.
- **Quality & Audio Options:** Choose **Best**, **4K / 1440p / 1080p / 720p / 480p / 360p**, **Audio MP3**, or **Image (JPG/PNG)**.
- **Clipboard & Share Integration:** Share links directly from any app to OmniFetch or tap **Add Link** to auto-load and fetch your latest copied URL.
- **4-Tab Navigation:** **Download | Video | Audio | Settings**.
- **Built-in Video Player:** Bottom-docked controls (Previous / -10s / Play-Pause / +10s / Next), pinch-to-zoom (`1.0x`–`5.0x`) & pan, horizontal hold-and-swipe live seeking, vertical brightness/volume swipes, double-tap `±10s`, rotate portrait/landscape, auto-hide title bar, Single Loop / Repeat All, remembered mute preference, and automatic keep-screen-on during playback.
- **Built-in Local Audio Player:** Scans device audio folders, displays downloaded & embedded cover artwork everywhere, plays continuously across tabs with mini-player bar, full-screen Now Playing UI (`Cover | Lyric` toggle, album art gradient, slim dot seek bar, queue sheet), custom lock-screen notification with top-right `✕` close button, Repeat All / Single Loop / Shuffle, and reliable resume-where-you-left-off across app restarts.
- **Auto-Cleanup & Notifications:** Removes completed entries deleted outside the app and displays lock-screen-visible download progress & status notifications.
- **Optional Private `cookies.txt` & In-App Updates:** Import your own Netscape `cookies.txt` for login-gated Instagram/Facebook/YouTube media, update `yt-dlp` in-app, and receive automatic APK update notifications under **Settings → App updates**.
- **Privacy First:** No ads, no analytics, no tracking.

---

## How to Install / Update

- **In-app update (recommended):** Open **OmniFetch → Settings → App updates → Update & Install v1.10.18**.
- **Manual install:** Download **`OmniFetch-v1.10.18-arm64-v8a.apk`** from the [v1.10.18 GitHub Release](https://github.com/AkashuKarmakar/DownloadManager/releases/tag/v1.10.18) and open it on your Android device (Android 7.0+ / API 24+).
- **Direct APK link:** `https://github.com/AkashuKarmakar/DownloadManager/releases/download/v1.10.18/OmniFetch-v1.10.18-arm64-v8a.apk`
