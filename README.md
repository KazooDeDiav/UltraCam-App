 <h1 align="center"> UltraCam </h1><p align="center">
  <b>A Modern, Lightweight & Powerful Cinematic Photo</b>
</p><p align="center">
</p><p align="center">
  <img src="https://img.shields.io/badge/single--file-HTML-e34f26?style=flat-square&logo=html5&logoColor=white" />
 <img src="https://img.shields.io/badge/WebGL-2-990000?style=flat-square&logo=webgl&logoColor=white" />
  <img src="https://img.shields.io/badge/Platform-Android-brightgreen?style=for-the-badge&logo=android" />
  <img src="https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge" />
</p>

A professional, single-file camera application for modern web browsers and WebView-based Android wrappers.

UltraCam is delivered as one self-contained HTML file. It has no build step, no external JavaScript libraries, no remote assets, and no runtime network dependency. The camera preview, color pipeline, recording path, gallery, settings system, diagnostics, and UI are all implemented inside the same document.

The project is designed for people who want a capable camera interface that can be hosted on a static server, opened directly from local storage, or wrapped into an APK using a WebView converter. It is especially useful when a lightweight but advanced camera UI is needed without a framework, a package manager, or a backend.

---

## Table of Contents

- [Overview](#overview)
- [Why UltraCam Exists](#why-ultracam-exists)
- [Cool Features Explained](#cool-features-explained)
  - [Embedded 3D LUT With CRC32 Validation](#embedded-3d-lut-with-crc32-validation)
  - [WebGL 2 Live LUT Preview](#webgl-2-live-lut-preview)
  - [Single-Pass GPU Recording Path](#single-pass-gpu-recording-path)
  - [Baked LUT Into Final Photos](#baked-lut-into-final-photos)
  - [Liquid Glass UI With Five Themes](#liquid-glass-ui-with-five-themes)
  - [Performance-Aware UI Behavior](#performance-aware-ui-behavior)
  - [Advanced Framing Overlays](#advanced-framing-overlays)
  - [Settings Search, Categories, and Profiles](#settings-search-categories-and-profiles)
  - [Local Gallery With IndexedDB](#local-gallery-with-indexeddb)
  - [Device Capability Diagnostics](#device-capability-diagnostics)
  - [Privacy-First Architecture](#privacy-first-architecture)
- [Camera Modes and Controls](#camera-modes-and-controls)
- [Technical Architecture](#technical-architecture)
- [Performance Notes](#performance-notes)
- [Compatibility](#compatibility)
- [Installation](#installation)
- [Usage Guide](#usage-guide)
- [Settings Reference](#settings-reference)
- [Privacy and Data Handling](#privacy-and-data-handling)
- [Known Limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

UltraCam is a browser-based camera application built around a single HTML document. It uses native browser APIs for camera access, recording, storage, sensors, and GPU rendering. The color pipeline is based on a real 3D LUT embedded directly in the file, not a CSS approximation and not a remote lookup table.

The application is mobile-first. It respects safe-area insets, handles touch gestures, supports pinch zoom, provides tap-to-focus where the browser exposes it, and includes a recording flow based on `MediaRecorder` and `canvas.captureStream`. The interface uses layered translucent surfaces, custom properties, and GPU-backed blur effects to create a modern glass-like appearance while keeping the camera frame itself untouched.

The project is intentionally dependency-free. There is no React, no Vue, no Tailwind, no bundler, and no asset pipeline. The entire application is readable, editable, and deployable as a single file.

---

## Why UltraCam Exists

Most browser camera demos stop at showing a video element and a capture button. UltraCam goes further. It demonstrates that a single HTML file can include a real 3D LUT color pipeline, a WebGL 2 preview renderer, a GPU-aware recording path that avoids duplicate color processing, a full settings system with search and profiles, a local media gallery backed by IndexedDB, device diagnostics, a theme system with performance-aware visuals, and privacy-preserving behavior with no analytics and no network calls.

The goal is not to replace a native camera app in every scenario. The goal is to provide a highly capable, portable, inspectable camera interface that works in constrained environments and can be adapted easily.

---

## Cool Features Explained

### Embedded 3D LUT With CRC32 Validation

UltraCam embeds a real 3D LUT directly inside the HTML file. The LUT is stored as Base64-encoded float32 little-endian data. It includes a declared grid size, domain minimum, domain maximum, and a CRC32 checksum.

At load time, the application decodes the Base64 payload, validates the CRC32 value, and uploads the data into a WebGL 2 3D texture. If the checksum fails or the data is malformed, the application can fall back safely instead of rendering corrupted colors.

This design has several advantages. No external `.cube` file is required. No `fetch()` call is needed. The LUT travels with the application file. Corruption can be detected before rendering. The color pipeline remains fully offline. The embedded LUT is not a placeholder. It is used in the live preview and in the final photo export path.

### WebGL 2 Live LUT Preview

The live preview uses WebGL 2 with a `sampler3D` texture. The fragment shader samples the 3D LUT with trilinear interpolation, which produces smooth color transitions between LUT grid points.

The preview canvas sits above the raw video element when the LUT is active. The raw video is still present underneath, but its opacity is reduced so the processed canvas becomes the visible preview. This approach allows the application to render the LUT in real time without modifying the original video stream.

The LUT preview is not a CSS filter. It is a shader-based color transform. That distinction matters when the goal is accurate color grading rather than a decorative tint.

### Single-Pass GPU Recording Path

Recording is one of the more interesting parts of UltraCam. A naive implementation would render the LUT preview, then render the LUT again into a recording canvas, which doubles GPU work and increases battery usage.

UltraCam uses a dedicated recording canvas. When recording starts, that canvas becomes both the recorded surface and the visible preview. The application hides the separate LUT preview canvas and shows the recording canvas instead. This means the frame that is recorded is the same frame that is displayed.

The result is a single-pass GPU recording path. The camera frame is drawn into the recording canvas. The LUT shader is applied once. The canvas is captured with `canvas.captureStream`. `MediaRecorder` encodes the stream. This reduces redundant processing and keeps the preview consistent with the output.

### Baked LUT Into Final Photos

For still photos, the LUT is applied to the captured frame before the JPEG is produced. The photo is not saved as a raw camera frame with a separate preview-only LUT. The color transform is baked into the final image.

This matters because users expect the saved photo to match what they saw in the preview. UltraCam draws the camera frame into a canvas, applies the LUT through the WebGL pipeline, optionally adds a date stamp, and then exports the result as a JPEG at the selected quality level. The final file therefore contains the graded image, not an ungraded frame with metadata that another application might ignore.

### Liquid Glass UI With Five Themes

The interface uses layered translucent surfaces, soft borders, inset highlights, and backdrop blur to create a glass-like visual system. The project includes five selectable themes.

Morphism is a soft glassmorphism treatment with reduced saturation and subtle highlights. Liquid Glass is a brighter, more reflective treatment with animated glints on UI chrome. Aurora is a teal and blue gradient treatment with animated background movement. Dark is a high-contrast dark interface designed for low-light use. White is a light interface with reduced visual noise and clearer text contrast.

The theme system is implemented through CSS custom properties and scoped selectors. It changes the appearance of controls, panels, settings cards, and overlays without modifying the camera frame.

The UI also supports UI scale from 85 percent to 115 percent, a configurable accent color for switches and active choices, a lite UI mode that disables backdrop filters and heavy shadows, a no-animations mode that disables transitions and animations, and automatic pause of decorative glints during recording.

The important design decision is that visual effects are applied to UI chrome, not to the camera pixels. The camera preview remains clear and unprocessed except for the intentional LUT pipeline.

### Performance-Aware UI Behavior

UltraCam is designed with performance in mind. The interface can detect or be configured into lighter modes. In lite UI mode, backdrop filters and heavy shadows are removed. In no-animations mode, transitions and animations are disabled. During recording, decorative glints are paused.

These behaviors matter on mobile devices and WebView wrappers, where continuous blur and animation can compete with camera capture and encoding. The application keeps the visual identity but reduces unnecessary GPU work when needed.

The performance monitor can display incoming camera frame rate, LUT render activity, and recorded frame counts. This gives developers and advanced users a way to inspect behavior without opening developer tools.

### Advanced Framing Overlays

UltraCam includes a set of framing aids that can be toggled independently. Golden ratio lines are drawn at 38.2 percent and 61.8 percent. Diagonal composition lines are available. A center cross marker can be enabled. A safe area frame at 90 percent helps keep subjects away from edges. A horizon level indicator uses device orientation data. A histogram and exposure warning are derived from the raw camera feed.

The overlays are rendered as scalable vector graphics or lightweight canvases above the preview. They do not alter the recorded output. The histogram is computed from the raw camera feed before the LUT, which makes it useful for exposure decisions rather than color decisions.

The horizon level uses device orientation events when available. If the browser or WebView does not provide sensor data, the level can be disabled automatically.

### Settings Search, Categories, and Profiles

The settings panel is more than a list of switches. It includes a search field, category chips, sticky search controls, and scroll-aware highlighting. Searching for terms such as "zoom", "fps", "grid", "lut", or "theme" filters the available settings and highlights matches.

Settings are grouped into categories for display and experience, camera and output, camera and touch controls, video recording, system and performance, zoom, photo and file naming, gallery and storage, privacy and permissions, overlays and framing aids, advanced output, advanced interface, shooting profiles, diagnostics and backup, and maintenance.

The profile system allows a user to save a combination of photo quality, filter, aspect ratio, timer, grid, overlays, and other options as a reusable profile. This is useful when the same camera is used for different workflows, such as casual photos, video, and graded cinematic shots.

Backup and restore are text-based. The application can export preferences as text, and the user can paste that text back to restore them. Media files are not included in the backup.

### Local Gallery With IndexedDB

Photos and videos are stored in the browser's IndexedDB storage. The gallery reads from that local database and displays thumbnails in a grid. Each item can be opened in a preview, saved to the device, shared through the Web Share API when available, or deleted.

The gallery is local-first. There is no upload step and no remote gallery service. The application does not require a server to store media. This makes it suitable for offline use and privacy-sensitive environments.

The application also includes storage-related utilities such as storage estimate checks, persistent storage request, low-space warning, and media count and size summary. Deletion is intentionally not a bulk action in the settings panel. Media deletion happens per item from the gallery preview.

### Device Capability Diagnostics

The diagnostics section can generate a device capability report. The report covers browser and WebView information, WebGL 2 availability, camera capabilities, zoom support, focus support, and exposure support.

This is useful when deploying the application through different WebView converters, because support for camera controls and media APIs varies significantly between wrappers.

The application also maintains a local error log with a limited number of JavaScript error entries. The log is stored on the device and can be cleared by the user.

### Privacy-First Architecture

UltraCam does not include analytics, trackers, or telemetry. It does not send camera frames, photos, videos, settings, or diagnostics to a server. The LUT is embedded, so there is no remote lookup table request.

The application only uses permissions needed for camera access, microphone access for video audio, and local storage for media and preferences. Photos and videos are processed on the device and stored in IndexedDB.

This is a deliberate design choice. The application is meant to be inspectable. A user can open the HTML file, read the code, and verify that there are no hidden network calls.

---

## Camera Modes and Controls

UltraCam provides six shooting modes. Cinematic is intended for graded video and stylized framing. Video is standard video recording. Photo is still image capture. Portrait uses portrait-oriented composition and preview masking. Night is a low-light-oriented mode. Pro exposes additional manual-style controls and overlays.

The interface includes a lens selector with multiple camera devices, pinch-to-zoom with configurable sensitivity, tap-to-focus where supported by the browser, mirror preview for the front camera, timer options, flash control, grid control, filter and LUT toggle, aspect ratio selection, a shutter button with photo and video behavior, and volume-key shutter support when the WebView forwards key events.

The camera controls are designed to remain reachable on small screens while respecting safe-area insets.

---

## Technical Architecture

The application is a single HTML document with embedded CSS and JavaScript. It uses `MediaDevices.getUserMedia` for camera and microphone access, `MediaRecorder` for video encoding, `canvas.captureStream` for recording the processed canvas, WebGL 2 for 3D LUT rendering, IndexedDB for local media storage, localStorage for preferences, `DeviceOrientationEvent` for the horizon level, the Screen Wake Lock API for keeping the screen awake, the Web Share API for sharing media, WebAudio for the shutter sound, and the Vibration API for haptic feedback.

The document is organized into several logical areas. These include the camera stage and preview canvases, the top control bar, the bottom control dock, the nine-dot tools menu, the settings overlay, the gallery overlay, the media preview overlay, the permission overlay, the embedded LUT data and loader, the camera and recording logic, and the settings, profiles, diagnostics, and storage logic.

There is no build process. The file can be edited directly.

---

## Performance Notes

UltraCam uses GPU rendering for the LUT preview and for the recording canvas. The recording path is designed to avoid rendering the LUT twice. The UI uses backdrop filters and layered highlights, but these can be reduced or disabled.

Performance-related options include lite UI mode, no-animations mode, preview frame rate control, performance mode selection, video quality target, recording duration limit, and the performance monitor.

The application is not a benchmark tool, but it gives enough visibility to understand whether the device is struggling with camera capture, LUT rendering, or UI effects.

---

## Compatibility

Chrome and Edge on desktop and Android are fully supported. Safari on iOS 17 and newer is fully supported, including WebGL 2 and LUT. Samsung Internet is fully supported. Firefox on desktop has working LUT but limited backdrop-filter support. Older Android WebView is not recommended. WebView wrappers with limited media APIs vary by wrapper.

Camera access requires a secure context. Use HTTPS or localhost. Opening the file directly with `file://` may work in some browsers for testing, but camera permissions are often restricted. A local server is recommended.

Volume-key shutter support depends on whether the WebView wrapper forwards key events to the web page. Many wrappers do not. The application documents this limitation in the settings panel.

Device orientation data may be unavailable in some WebViews. The horizon level can be disabled automatically if sensor data is not provided.

---

## Installation

To open directly, clone the repository and open the HTML file in a modern browser.

```bash
git clone https://github.com/USERNAME/ultracam.git
cd ultracam
open index.html
```

On Windows, use `start index.html`. On Linux, use `xdg-open index.html`. If camera permissions are blocked, use the local server option below.

To serve locally, run a simple HTTP server so the page is served from localhost.

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

To wrap into an APK, use a WebView wrapper, Capacitor, or a WebView-to-APK converter. Configure the wrapper with JavaScript enabled, media playback not requiring a user gesture, camera permission, microphone permission, storage permission if the wrapper saves files externally, and file chooser support for saving and sharing.

The application itself does not require native code, but the wrapper determines which browser APIs are available.

To host on a static platform, upload the HTML file to GitHub Pages, Netlify, Vercel, Cloudflare Pages, or any static host. No server-side runtime is required.

---

## Usage Guide

Tap the preview to request focus at the tapped point when supported. Pinch with two fingers to zoom in or out. Swipe the lens pill to switch between camera devices. Tap the filter icon to enable or disable the LUT preview. Tap the nine-dot tools button to open the tools menu. Tap the settings tile in the tools menu to open the full settings panel. Tap the shutter button to take a photo, or start recording in video mode. Long-press the shutter button to trigger the quick capture behavior where implemented. Open the thumbnail to open the gallery. Open a gallery item to preview, save, share, or delete the media.

The interface is designed for one-handed use where possible, but the settings panel is scrollable and searchable for longer sessions.

---

## Settings Reference

The settings panel includes the following groups.

Display and experience covers UI style, UI animations, lite UI mode, haptic feedback, and UI scale.

Camera and output covers auto-save to device, default timer, and default grid.

Camera and touch controls covers initial camera, maximum zoom limit, initial zoom, default aspect ratio, default filter, tap to focus, pinch to zoom, and mirror front camera preview.

Video recording covers video quality priority: economy, standard, or high.

System and performance covers the performance monitor, screen wake lock, compatibility status, storage check, and persistent storage request.

Zoom covers remembering the last zoom and pinch zoom sensitivity.

Photo and file naming covers JPEG quality, file name prefix, volume-key shutter, shutter sound, and date and time stamp.

Gallery and storage covers media count and size summary, and refresh media count.

Privacy and permissions covers permission status and permission refresh.

Overlays and framing aids covers golden ratio lines, diagonal lines, center cross, safe area frame, horizon level, and histogram and exposure warning.

Advanced output covers recording duration limit and low-space warning.

Advanced interface covers auto-hide controls, accent color, and confirm before deleting media.

Shooting profiles covers saving and applying reusable profiles.

Diagnostics and backup covers the device capability report, error log, and preference backup and restore.

Maintenance covers resetting preferences. Reset preferences does not delete gallery media, LUT data, or exported files.

---

## Privacy and Data Handling

UltraCam does not send data to a server. It does not include analytics or tracking scripts. Camera frames, photos, videos, settings, and diagnostics remain on the device.

Photos and videos are stored in IndexedDB. Preferences are stored in localStorage. The application may request persistent storage so the browser is less likely to evict media. The user can clear media from the gallery and reset preferences from the settings panel.

The application uses camera and microphone permissions only when needed for preview and recording. It does not request location, contacts, or other unrelated permissions.

---

## Known Limitations

Camera access requires a secure context. Use HTTPS or localhost. WebGL 2 is required for the live LUT preview, and devices without WebGL 2 may not render the LUT preview correctly. Backdrop-filter support varies, and the lite UI mode reduces reliance on it. Volume-key shutter support depends on the WebView wrapper. Device orientation data may be unavailable in some WebViews. Recording format and codec support depend on the browser and device. IndexedDB storage limits depend on the browser and available disk space. The application is a single HTML file by design, and large additions may make the file harder to maintain.

---

## Roadmap

Future work includes adding a drag-and-drop `.cube` LUT loader for custom LUTs, multi-LUT management with names and thumbnails, RAW or DNG export where WebCodecs and browser support allow, a real-time audio meter for video recording, log profile import and conversion, batch export from the gallery, more detailed recording diagnostics, and optional histogram smoothing and zebra threshold control.

---

## Contributing

Contributions are welcome. Keep the single-file architecture in mind. Prefer small, focused changes that do not introduce external dependencies.

```bash
git checkout -b feat/your-feature
git commit -m "feat: add your feature"
git push origin feat/your-feature
```

Open a pull request with a clear description of the change, the motivation, and any compatibility considerations. For large features, open an issue first to discuss the approach. When reporting bugs, include the device, browser or WebView version, and the diagnostics report from the settings panel if possible.

---

## License

MIT License.

Copyright (c) 2025 UltraCam Contributors.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files, to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, subject to the conditions of the MIT License.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement.
