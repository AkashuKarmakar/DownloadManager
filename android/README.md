# OmniFetch for Android — v1.10.21

## What's New in v1.10.21

- **Moved-Out Files No Longer Appear in Download Tab:** Using **Move out of Private Safe** on audio, video, images, or documents now restores the file cleanly to its original folder and position in **Audio** / **Video** / **Gallery** without inserting an extra entry in the **Download** section.
- **Direct Streaming Video Export & Move Out:** Eliminated the double-write temporary copy in `cacheDir` via direct `MediaSaver.saveStreamToDownloads` decryption (half the storage and much faster for large videos), increased the AES-CTR stream buffer to `256 KB`, and added a live **`Exporting...` / `Moving ... out of Private Safe...`** progress indicator inside Private Safe.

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
- **Private Safe Vault:** Encrypted in-app storage for audio, video, images, and documents with PIN/biometric lock, direct streaming export & move out (restoring original folder & order without cluttering the Download tab), recovery options, and zero-leak playback.
- **Auto-Cleanup & Notifications:** Removes completed entries deleted outside the app and displays lock-screen-visible download progress & status notifications.
- **Optional Private `cookies.txt` & In-App Updates:** Import your own Netscape `cookies.txt` for login-gated Instagram/Facebook/YouTube media, update `yt-dlp` in-app, and receive automatic APK update notifications under **Settings → App updates**.
- **Privacy First:** No ads, no analytics, no tracking.

---

## How to Install / Update

- **In-app update (recommended):** Open **OmniFetch → Settings → App updates → Update & Install v1.10.21**.
- **Manual install:** Download **`OmniFetch-v1.10.21-arm64-v8a.apk`** from the [v1.10.21 GitHub Release](https://github.com/AkashuKarmakar/DownloadManager/releases/tag/v1.10.21) and open it on your Android device (Android 7.0+ / API 24+).
- **Direct APK link:** `https://github.com/AkashuKarmakar/DownloadManager/releases/download/v1.10.21/OmniFetch-v1.10.21-arm64-v8a.apk`
