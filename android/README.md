# OmniFetch for Android — v1.2.0

## What's New in v1.2.0

- **Playlist & Multi-Video Download Selector:** Sharing or pasting a YouTube playlist, Facebook playlist/videos/reels collection, or Instagram reels/videos collection now opens a dedicated full-screen **Playlist download** picker first:
  - **Select all** toggle + individual circular yellow checkboxes for each video
  - Rounded thumbnails with duration badges and titles
  - Sticky bottom **`Download (N)`** button that opens the **Quality / Resolution selector** (`Best`, `1080p`, `720p`, `480p`, `Audio MP3`) before queuing all selected videos
  - Single-video links continue opening the fast single-video sheet immediately

---

## Key Features

- **Multi-Platform Downloading:** YouTube (`NewPipeExtractor` fast native pipeline + `yt-dlp` fallback), Facebook, Instagram, and other `yt-dlp`-supported sites.
- **Playlist & Batch Downloads:** Fast pure-JVM YouTube playlist extraction (`NewPipeExtractor`) plus `yt-dlp --flat-playlist` fallback for Facebook/Instagram multi-video collections.
- **High-Speed Parallel Engine:** 4–6 parallel HTTP Range streams (`256 KB` buffers) with resume, automatic retries, byte-completeness checks, atomic FFmpeg mux/MP3 (ID3v2.3 + Xing), and H.264 preference over AV1 for smooth hardware playback.
- **Quality & Audio Options:** Choose **Best**, **4K / 1440p / 1080p / 720p / 480p / 360p**, or **Audio MP3**.
- **Clipboard & Share Integration:** Share links directly from any app to OmniFetch or tap **Add Link** to auto-load and fetch your latest copied URL.
- **4-Tab Navigation:** **Download | Video | Audio | Settings**.
- **Built-in Video Player:** Pinch-to-zoom (`1.0x`–`5.0x`) & pan, horizontal hold-and-swipe live seeking, vertical brightness/volume swipes, double-tap `±10s`, rotate portrait/landscape, auto-hide title bar, Single Loop / Repeat All, and remembered mute preference.
- **Built-in Local Audio Player:** Scans device audio folders, plays continuously across tabs with mini-player bar, full-screen Now Playing UI (`Cover | Lyric` toggle, album art gradient, slim dot seek bar, queue sheet), custom lock-screen notification with top-right `✕` close button, Repeat All / Single Loop / Shuffle, and resume-where-you-left-off across app restarts.
- **Auto-Cleanup & Notifications:** Removes completed entries deleted outside the app and displays lock-screen-visible download progress & status notifications.
- **Optional Private `cookies.txt` & In-App Updates:** Import your own Netscape `cookies.txt` for login-gated Instagram/Facebook/YouTube videos, update `yt-dlp` in-app, and receive automatic GitHub APK update notifications under **Settings → App updates**.
- **Privacy First:** No ads, no analytics, no tracking.

---

## How to Install / Update

- **In-app update (recommended):** Open **OmniFetch → Settings → App updates → Update & Install v1.2.0**.
- **Manual install:** Download **`OmniFetch-v1.2.0-arm64-v8a.apk`** from this folder and open it on your Android device (Android 7.0+ / API 24+).
