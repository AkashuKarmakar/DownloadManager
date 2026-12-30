# OmniFetch for Android — v1.1.0

## What's New in v1.1.0

- **GitHub In-App Updates:** Automatically checks this repository for new APK versions on launch (when online), displays a **New version available** section in **Settings**, and downloads + verifies (SHA-256) + installs updates directly.
- **Video Player Loop & Persistent Mute:** Added a single cycling **Repeat All / Single Loop** button in the video player top bar and remembered your last **Mute / Unmute** preference across reopens.
- **Fast Facebook & Instagram Extraction:** Added pure-Kotlin `SocialMediaExtractor` with `/share/` redirect resolution and dual public embed support, plus automatic clipboard URL loading and fetching when tapping **Add Link**.
- **Optional Private `cookies.txt` Support:** Import a Netscape `cookies.txt` from your own logged-in browser in **Settings** so `yt-dlp` can download login-gated Instagram/Facebook/YouTube videos your account can view.
- **Now Playing Audio UI & Resume:** Full-screen gradient music player (`Cover | Lyric` toggle, album art, queue sheet, slim dot seek bar, single **Repeat All / Single Loop / Shuffle** button) that remembers the last played track and exact resume timestamp after closing and reopening the app.
- **Custom Lock-Screen Notification:** Added a top-right **Cross (`✕`)** close button on both the lock screen and notification shade to close the notification and stop playback immediately, plus automatic stop when swiped away from Recents.
- **Faster & More Reliable Downloads:** Upgraded to 4–6 parallel HTTP Range streams (`256 KB` buffers), H.264 codec preference over AV1, strict byte-completeness validation, atomic FFmpeg mux/MP3 (ID3v2.3 + Xing), and lock-screen-visible download progress/status notifications.
- **Auto-Cleanup of Deleted Files:** Automatically removes completed items from the **Download** list if the file is deleted outside the app.

---

## Key Features

- **Multi-Platform Downloading:** YouTube (`NewPipeExtractor` fast native pipeline + `yt-dlp` fallback), Facebook, Instagram, and other `yt-dlp`-supported sites.
- **High-Speed Parallel Engine:** Multi-stream HTTP Range downloading with resume, automatic retries, completeness verification, and H.264 MP4 preference for smooth hardware playback on Android devices.
- **Quality & Audio Options:** Choose **Best**, **4K / 1440p / 1080p / 720p / 480p / 360p**, or **Audio MP3**.
- **Clipboard & Share Integration:** Share links directly from any app to OmniFetch or tap **Add Link** to auto-load and fetch your latest copied URL.
- **4-Tab Navigation:** **Download | Video | Audio | Settings**.
- **Built-in Video Player:** Pinch-to-zoom (`1.0x`–`5.0x`) & pan, horizontal hold-and-swipe live seeking, vertical brightness/volume swipes, double-tap `±10s`, rotate portrait/landscape, auto-hide title bar, Single Loop / Repeat All, and remembered mute preference.
- **Built-in Local Audio Player:** Scans device audio folders, continues playing across tabs with a mini-player bar, full-screen Now Playing UI, custom lock-screen controls with top-right `✕` close, Repeat All / Single Loop / Shuffle, and resume-where-you-left-off across app restarts.
- **Flexible Storage & Settings:** Save to `Downloads/OmniFetch` or pick a custom folder via SAF, Wi-Fi-only mode, Dark/Light/System theme, optional private `cookies.txt`, in-app `yt-dlp` updater, and GitHub in-app app updates.
- **Privacy First:** No ads, no analytics, no tracking.

---

## How to Install

1. Download **`OmniFetch-v1.1.0-arm64-v8a.apk`** from this folder.
2. Open the APK on your Android phone (Android 7.0+ / API 24+).
3. Allow **Install unknown apps** if prompted and tap **Install**.

*(Future updates can be installed directly inside the app via **Settings → App updates**.)*
