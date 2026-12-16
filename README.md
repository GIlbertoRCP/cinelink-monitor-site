<p align="center">
  <img src="assets/banner.png" alt="CineLink Monitor — USB-C Field Monitor for Android" width="100%" />
</p>

<h1 align="center">CineLink Monitor</h1>

<p align="center">
  Turn your Android phone into a low-latency USB-C field monitor for Fujifilm and UVC cameras.
</p>

<p align="center">
  <a href="https://gilbertorcp.github.io/cinelink-monitor-site/"><strong>Website</strong></a> ·
  <a href="https://github.com/GIlbertoRCP/cinelink-monitor-site/releases/download/v1.0.0/CineLinkMonitor-v1.0.0.apk"><strong>Download APK (v1.0.0)</strong></a> ·
  <a href="https://github.com/GIlbertoRCP/cinelink-monitor-site/releases"><strong>All Releases</strong></a> ·
  <a href="https://gilbertorcp.github.io/cinelink-monitor-site/privacy.html"><strong>Privacy Policy</strong></a>
</p>

---

## Download

| Release | File | Size | Android | SHA-256 |
| --- | --- | --- | --- | --- |
| **v1.0.0** | [CineLinkMonitor-v1.0.0.apk](https://github.com/GIlbertoRCP/cinelink-monitor-site/releases/download/v1.0.0/CineLinkMonitor-v1.0.0.apk) | 6.2 MB | Android 11+ (`arm64-v8a` / `x86_64`) | `5e8fec0c11015f340e276788ae234b602082791011a52cae6025f426cb4a19ea` |

### Quick Install on Android
1. Download [`CineLinkMonitor-v1.0.0.apk`](https://github.com/GIlbertoRCP/cinelink-monitor-site/releases/download/v1.0.0/CineLinkMonitor-v1.0.0.apk) on your phone.
2. Tap the downloaded APK in your browser or Files app. If prompted, allow **Install unknown apps** for that app.
3. Plug your camera into your phone with a **data-capable USB-C cable** and accept the USB permission prompt.

---

## Features

- **Low-Latency USB-C UVC Pipeline** — Native C++20 engine powered by `libuvc`, `libusb`, ARM64 NEON `libjpeg-turbo`, and single-pass OpenGL ES 3.0 shaders.
- **Focus Assist** — Real-time Sobel edge focus peaking with customizable color and threshold, plus pinch-to-zoom and pan.
- **Exposure Tools** — Animated zebras (custom IRE threshold), cinema False Color with IRE legend, and live **Luma / RGB Histogram** & **Luma Waveform** scopes.
- **3D LUT Monitoring** — Built-in **F-Log** and **F-Log2** monitoring presets, custom `.cube` 3D LUT import, intensity slider, and 50/50 split-screen preview.
- **Framing & Desqueeze** — Aspect-ratio mattes (`2.39:1`, `1.85:1`, `16:9`, `4:3`, `1:1`), rule of thirds, center crosshair, safe areas, H/V flip, and anamorphic desqueeze (`1.33x`, `1.5x`, `1.8x`, `2.0x`).
- **Clean Field HUD** — Auto-hiding instrument rail, customizable tool dock, battery/thermal telemetry, and 100% offline operation (no ads, no analytics, no internet permission).

---

## Camera Setup (Fujifilm)

1. On your Fujifilm body (e.g., X-T5, X-H2, X-H2S, X-S20, X-T4, X100VI), go to **Connection Setting → USB Mode** and select **USB Webcam** (or UVC output).
2. Connect directly to your Android phone using a **USB-C data cable** (charge-only cables will not enumerate).
3. On phones with a manual OTG toggle (OnePlus, OPPO, Realme, etc.), enable **OTG Connection** in Android Settings.
4. Open **CineLink Monitor** and grant USB access when prompted.

> Works with most standard **USB Video Class (UVC)** cameras and HDMI-to-USB-C capture cards as well.

---

## Privacy & Open-Source Notices

- **Zero data collection:** CineLink Monitor runs completely offline and does not collect, store, or transmit any user data. See the [Privacy Policy](https://gilbertorcp.github.io/cinelink-monitor-site/privacy.html).
- **Repository scope:** This repository hosts the official CineLink Monitor website, privacy policy, and signed release APKs. The Android application source code is maintained privately.
- **Third-party libraries:** Uses `libusb` (LGPL-2.1, dynamically linked), `libuvc` (BSD-3-Clause), and `libjpeg-turbo` (IJG / BSD-3-Clause / Zlib).

---

## Support & Disclaimer

- **Support / Feedback:** [gilbertorcp712@gmail.com](mailto:gilbertorcp712@gmail.com)
- *CineLink Monitor is an independent project and is not affiliated with, endorsed by, or sponsored by FUJIFILM Corporation.*
