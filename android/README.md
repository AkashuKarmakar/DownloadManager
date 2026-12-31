# OmniFetch for Android — v1.10.6

## What's New in v1.10.6

- **Standard CMS Player URL Resolver:** Added deterministic `license_code` URL token decoding for embedded `function/0/` player configs, turning previously broken 404/HTML responses into direct parallel MP4 downloads.
- **Single-Pass Redirect & Range Probing:** Resolved CDN redirects and Range support in a single request (omitting `Origin` on media GETs) so redirector endpoints never hit duplicate probes or stall.
- **Fallback & Title Fixes:** Direct progressive download failures now fall back to `yt-dlp` using the original page URL instead of the failed direct stream URL, and OpenGraph title parsing no longer truncates at apostrophes (e.g., `'s`).

---

## Key Features

- **Multi-Platform Downloading:** YouTube (`NewPipeExtractor` fast native pipeline + `yt-dlp` fallback), Facebook, Instagram, and other `yt-dlp`-supported sites.
- **Single & Multi-Image Downloading:** Download single or multiple Facebook & Instagram images directly from the **Add Link** sheet in best quality `.jpg` or `.png` (configurable in Settings).
- **Playlist & Batch Downloads:** Full-screen **Playlist download** selector (`Select all`, checkboxes, thumbnails, duration badges) with a two-step quality picker for YouTube, Facebook, and Instagram collections.
- **High-Speed Parallel Engine:** 4–6 parallel HTTP Range streams (`256 KB` buffers) with resume, automatic retries, byte-completeness checks, atomic FFmpeg mux/MP3 (ID3v2.3 + Xing), and H.264 preference over AV1 for smooth hardware playback.
- **Quality & Audio Options:** Choose **Best**, **4K / 1440p / 1080p / 720p / 480p / 360p**, **Audio MP3**, or **Image (JPG/PNG)**.
- **Clipboard & Share Integration:** Share links directly from any app to OmniFetch or tap **Add Link** to auto-load and fetch your latest copied URL.
- **4-Tab Navigation:** **Download | Video | Audio | Settings**.
- **Built-in Video Player:** Pinch-to-zoom (`1.0x`–`5.0x`) & pan, horizontal hold-and-swipe live seeking, vertical brightness/volume swipes, double-tap `±10s`, rotate portrait/landscape, auto-hide title bar, Single Loop / Repeat All, and remembered mute preference.
- **Built-in Local Audio Player:** Scans device audio folders, plays continuously across tabs with mini-player bar, full-screen Now Playing UI (`Cover | Lyric` toggle, album art gradient, slim dot seek bar, queue sheet), custom lock-screen notification with top-right `✕` close button, Repeat All / Single Loop / Shuffle, and resume-where-you-left-off across app restarts.
- **Auto-Cleanup & Notifications:** Removes completed entries deleted outside the app and displays lock-screen-visible download progress & status notifications.
- **Optional Private `cookies.txt` & In-App Updates:** Import your own Netscape `cookies.txt` for login-gated Instagram/Facebook/YouTube media, update `yt-dlp` in-app, and receive automatic GitHub APK update notifications under **Settings → App updates**.
- **Privacy First:** No ads, no analytics, no tracking.

---

## How to Install / Update

- **In-app update (recommended):** Open **OmniFetch → Settings → App updates → Update & Install v1.10.6**.
- **Manual install:** Download **`OmniFetch-v1.10.6-arm64-v8a.apk`** from this folder and open it on your Android device (Android 7.0+ / API 24+).
