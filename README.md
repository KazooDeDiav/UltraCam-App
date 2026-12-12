UltraCam

GPU color grading for the mobile web camera. One HTML file.

A web-based camera application with real-time 3D LUT processing, WebGL 2 video recording, adaptive performance control, and an on-device media gallery.

About · Features · Technology · Usage · Status · Roadmap

[!NOTE]
The application's user interface is currently in Indonesian. Control names in this document are given in English.

About UltraCam

UltraCam turns a browser's camera stream into a configurable photo and video tool. Its core is a WebGL 2 pipeline that applies 3D lookup tables (LUTs) to the live preview, still photos, and recorded video.

The whole application (markup, styles, logic, and 17 LUTs) ships as a single HTML file of about 7.9 MB. It uses no frameworks, no external libraries, and no build step.

Design goals reflected in the code

• Keep color processing on the GPU.
• Degrade gracefully when a device or WebView lacks a feature.
• React to measured frame rates instead of assuming device performance.
• Keep captured media on the device.

Screenshots

Camera	Tools Menu	Settings	Gallery
Screenshot	Screenshot	Screenshot	Screenshot

Feature Highlights

• 17 embedded 3D LUTs with adjustable intensity and CRC32 integrity checks.
• Single-pass GPU recording: crop, mirror, LUT, and color filter in one shader.
• Adaptive performance governor driven by measured camera and render frame rates.
• Built-in diagnostics: performance monitor, capability report, and error log.

Key Features

1. Camera System

Feature	Implementation	Benefit
Capture modes	Cinematic, Video, Photo, Portrait, Night, Pro	One-swipe switching
Camera selection	Front/rear flip and device picker via enumerateDevices()	Use any camera the browser exposes
Resolution and FPS	Requests 720p, 1080p, or 4K at 20–30 FPS, with fallback constraints	Starts even if the preferred mode is unavailable
Zoom up to 15×	Hardware zoom where supported, digital crop beyond it; pinch, presets, hold-and-drag	Fast, continuous framing
0.5× lens access	Cycles through additional rear cameras by device ID and label	Reaches ultra-wide lenses when exposed to the web
Lifecycle handling	Releases the camera in the background and reopens on return	Fewer stuck camera sessions
Native camera fallback	File input with capture attribute	Capture remains possible if getUserMedia fails

2. Image Processing

Feature	Implementation	Benefit
Still capture	ImageCapture.takePhoto() when available, otherwise a video frame	Higher-resolution photos on supported devices
JPEG output	Quality presets 82%, 92%, 97%	Control size versus compression
Portrait	Simulated bokeh using a fixed radial mask and Canvas blur (no subject segmentation)	Quick soft-background look for centered subjects
Night	Averages 6 frames captured about 280 ms apart (no frame alignment)	Less noise when the device is held still
Cinematic	16:9 framing, 24 FPS recording target, subtle contrast and saturation	One-tap film-style preset
Date stamp	Draws date and time onto the photo canvas	Permanent capture timestamp

3. LUT & Color Engine

Feature	Implementation	Benefit
Embedded 3D LUTs	Base64-encoded float32 data, grid sizes 16, 17, 32, and 33	No external file loading
Integrity check	Byte length and CRC32 verified on first decode	Corrupted data is rejected
GPU sampling	3D texture with trilinear interpolation and DOMAIN_MIN / DOMAIN_MAX	Real-time grading
Precision	RGBA32F when float linear filtering is supported, else RGBA16F	Best format the GPU accepts
Intensity	0–100% blend between source and graded color	Subtle or full-strength looks
Color filters	Vivid, Dramatic, Mono, Noir, Warm, Cool, Ultra; converted to color matrices when a LUT is active	Combine a filter with a LUT in one pass
Included LUTs

Apple Log 2 Restore · Blue HD · BM4 · Clean GV · Green 2 · Long Beach Morning · Kodachrome 64 · VID JHK4 · Water HD · 4K Colour · Action Movie · Blue Colour · Blue Hill · Canon V1 (Log) · Cinematic Film · Cinematic for Log · Cinematic V2 (Rec.709)

On first launch, Apple Log 2 Restore is enabled at 25% intensity. Select Off in the LUT panel for an ungraded image.

LUTs intended for log footage may look different when applied to a standard camera feed.

4. Video Recording

Feature	Implementation	Benefit
GPU recording	WebGL 2 canvas → captureStream() → MediaRecorder	LUT and filters are baked into the file
Canvas 2D fallback	Used if the WebGL recorder cannot be created	Recording still works on more devices
Format negotiation	Prefers MP4/H.264, falls back to WebM (H.264 or VP8)	Adapts to the available encoder
Bitrate presets	Scaled by pixels × FPS, clamped to 2.5–25 Mbps	Choose file size or detail
Frame pacing	requestVideoFrameCallback, with a requestAnimationFrame fallback	Renders on new camera frames
Audio	Microphone track, 128 kbps target	Records sound when permitted
Duration limit	Off, 1, 5, 10, or 30 minutes	Prevents oversized files

5. Camera Tools

Feature	Implementation	Benefit
Aspect ratios	3:4, 9:16, 1:1, 16:9, Full	Compose for the target format
Timer and flash	3 / 5 / 10 s countdown; torch via track constraints	Hands-free and low-light shooting
Exposure	Hardware exposure compensation, or a brightness filter fallback	Quick brightness correction
Pro controls	ISO, shutter, color temperature, focus, only if reported by the camera	Manual control on capable devices
Composition overlays	Golden ratio, diagonals, center mark, 90% safe area, cross grid	Better alignment
Histogram	Luminance analysis of the raw feed (before LUT and filters), with clipping warning	Spot exposure problems
Horizon level	DeviceOrientationEvent	Straighter shots
Volume-key shutter	Keyboard events forwarded by the host WebView	Physical shutter where supported

6. Performance Optimization

Feature	Implementation	Benefit
Performance modes	Auto, Quality, Smooth	Choose detail or fluidity
Preview scaling	LUT canvas scales from 100% down to 45% under load	Lighter preview without changing photo resolution
Recording tiers	Auto mode lowers the next recording to 1080p or 720p after heavy frame loss	Learns from real sessions
Live governor	Can lighten the preview or cap recording at 24 FPS	Responds during recording
Performance monitor	Camera FPS, render time, missed frames, recorder statistics, GPU timer when available	Data for debugging

7. Customization & Settings

Feature	Implementation	Benefit
Interface styles	Glass Morphism, Liquid Glass, Aurora, Dark, White	Personal appearance
UI controls	Size 85–115%, lightweight mode, animation toggle, accent color, auto-hide	Comfort and performance
Defaults	Camera, zoom, ratio, filter, timer, grid	Consistent startup
Shooting profiles	3 saved slots	Reapply a setup in one tap
Backup and restore	Preferences exported as JSON text	Move or recover settings (media excluded)
Settings search	Keyword search and category shortcuts	Find options quickly
Feedback	Optional haptics and WebAudio shutter sound	Confirms actions

8. Gallery & Media Management

Feature	Implementation	Benefit
Local gallery	Photos and videos stored as Blobs in IndexedDB	Media persists between sessions
Viewer	Built-in image and video preview	Review without leaving the app
Export	Manual download, or automatic download (on by default)	Copy media to the device
Sharing	Web Share API with files	Send media to other apps
Delete protection	Two-tap confirmation	Fewer accidental deletions
Storage tools	Usage estimate, persistence request, low-space warning, media totals	Visibility into storage

Technical Highlights

WebGL 2 LUT rendering

camera frame → 2D texture → 3D LUT sample → intensity mix → color matrices → canvas

A full-screen triangle drives the fragment shader. Each LUT is decoded once per session and reused by preview, recording, and still capture.

GPU recording pipeline

<video> → crop / digital zoom → mirror → LUT → filter → canvas → captureStream → MediaRecorder

While GPU recording is active, the recording canvas is also the preview. This avoids a second LUT render pass.

When the frame is resampled (zoom or scaling), the shader grades the four neighboring texels before interpolating. When pixels map 1:1, it uses a single fetch.

Encoder configuration

The H.264 level is selected from the output resolution and frame rate, rather than requesting a fixed low level.

Resilience

• WebGL context loss is handled; an active recording is stopped and saved up to that point.
• LUT preview is rebuilt when the context is restored.
• Camera errors produce a diagnostic panel explaining likely causes.

Performance & Optimization

Implemented

• LUT processing on the GPU, synchronized to new video frames.
• Cached LUT decoding and RGBA conversion.
• Adaptive preview resolution and recording tiers.
• Reduced blur and UI animation under load or while recording.
• The blurred secondary video is attached only in Portrait mode.

Device-dependent

• Actual resolution, frame rate, and encoder codec.
• Hardware zoom, torch, focus, and manual controls.
• ImageCapture, GPU timer queries, and float texture filtering.
• Thermal throttling and available memory.

Potential improvements

• Stream recording chunks to storage; they are currently held in memory until recording stops.
• Load LUTs on demand to reduce initial file size and parse time.
• Move heavy work off the main thread where browser support allows.

No benchmark results are published. Requested settings such as 4K or 30 FPS are targets, not guarantees.

User Interface & Experience

• Camera-first layout: top toolbar, lens selector, mode carousel, shutter, gallery thumbnail, and Tools menu.
• Glass-style surfaces: translucent panels using backdrop-filter, gradients, and highlights.
• Five themes, including dedicated dark and white styles.
• Touch interactions: pinch zoom, tap-to-focus indicator, mode swiping, hold-and-drag zoom.
• Responsive sizing with safe-area insets and small-screen breakpoints.
• Reduced motion: several animations respect prefers-reduced-motion.

Technology Stack

Technology	Purpose	Implementation
HTML5	Structure	Single document
CSS3	Interface and themes	Custom properties, Grid, Flexbox, keyframes
JavaScript	Application logic	Vanilla, no dependencies
WebGL 2	LUT and recording shaders	GLSL ES 3.00, 3D textures
Canvas 2D	Stills, fallbacks, histogram	drawImage, compositing
MediaDevices	Camera and microphone	getUserMedia, applyConstraints
ImageCapture	Still photos	Optional, with fallback
MediaRecorder	Video encoding	canvas.captureStream()
IndexedDB	Media storage	uvcam database
localStorage	Preferences, profiles, error log	JSON
Web platform APIs	Device integration	Web Share, Wake Lock, Vibration, Web Audio, Permissions, Storage Manager

Project Architecture

All modules live inside one HTML file.

flowchart LR
    A[Camera + Microphone] --> B[video element]
    B --> C[WebGL 2 LUT preview]
    B --> D[Still capture]
    B --> E[WebGL 2 recorder]
    L[Embedded LUT data] --> C
    L --> D
    L --> E
    E --> F[MediaRecorder]
    D --> G[(IndexedDB)]
    F --> G
    G --> H[Gallery / Share / Download]
    S[Settings in localStorage] --> C
    S --> D
    S --> E
    P[Performance governor] --> C
    P --> E

Installation & Usage

Requirements

• A browser with camera access (WebGL 2 for LUTs).
• A secure context: https:// or http://localhost.
• Camera permission. Microphone permission is optional.

Run locally

git clone <YOUR_REPOSITORY_URL>
cd <YOUR_REPOSITORY_FOLDER>
python -m http.server 8000

Open http://localhost:8000/UltraCam-Tools-Settings.html.

Opening the page from another device through a plain http:// LAN address is not a secure context, so camera access will be blocked.

Deploy

Host the HTML file on any HTTPS static host, such as GitHub Pages.

Basic workflow

1. Tap Allow & Start if prompted, and grant permissions.
2. Swipe to select a mode.
3. Open Tools to choose a LUT, filter, ratio, or overlay.
4. Press the shutter.
5. Open the thumbnail to view, share, export, or delete media.

Android WebView

UltraCam can be wrapped in an Android app, but behavior depends on the host application:

• CAMERA and RECORD_AUDIO permissions, requested at runtime.
• WebChromeClient.onPermissionRequest handling.
• JavaScript and DOM storage enabled.
• Content served from a secure origin (for example, WebViewAssetLoader).
• Handling for blob: downloads and the file chooser used by fallback mode.
• Device and WebView support for the APIs above.

HTML-to-APK converters differ in which of these they support.

Browser Compatibility

Compatibility is determined by capabilities, not browser name.

Capability	Needed for	If unavailable
Secure context	Live camera	Diagnostic panel and native-camera fallback
getUserMedia	Live camera	Native-camera fallback
WebGL 2	LUT processing	LUTs disabled; Canvas 2D recording path
MediaRecorder	In-app video	Live recording unavailable
canvas.captureStream	Processed video	Live recording unavailable
ImageCapture	Sensor-level stills	Video frame is captured
Canvas filter	Filters in saved photos	Filters may not appear in output
Camera capabilities	Zoom, torch, Pro controls	Hidden, rejected, or replaced by digital fallback

Use Settings → Diagnostics to generate a capability report for a specific device.

Privacy & Permissions

Permission	Purpose
Camera	Preview, photos, video
Microphone	Video audio (optional)
Motion / orientation	Horizon level (optional, where required)

Static inspection of the source found no network requests, analytics, or external resources: no fetch, XMLHttpRequest, WebSocket, or sendBeacon calls. Processing and storage happen on the device.

Keep in mind:

• Media leaves the app when you download or share it.
• Preference backup copies settings to the clipboard.
• A hosting provider or native wrapper has its own data practices, outside this code.
• Clearing site or app data deletes the gallery. Export important media.

Current Development Status

Statuses come from source code review. They do not represent device testing results.

Implemented

• Live camera, photo and video capture, mode switching.
• LUT engine for preview, stills, and recording.
• Adaptive performance modes and monitor.
• Gallery, export, sharing, and deletion.
• Themes, profiles, backup/restore, settings search, diagnostics.

Partially supported

Feature	Limitation
Portrait	Fixed center mask, not depth or subject detection
Night	No alignment; motion causes ghosting
Tap-to-focus, Pro controls, torch	Depend on camera capabilities
Ultra-wide lens	Only if the browser exposes a separate camera
Front mirror setting	Affects preview only; saved front-camera media is always mirrored
Keep screen awake	Saved preference is not re-applied immediately on launch

Known issues

• The 3×3 grid option can be selected, but no grid lines are drawn. The cross grid works.
• The Save to device option in Tools → Tools does not toggle. Use the switch in Settings.
• The Tools ratio panel omits 16:9, which is available in Settings and Cinematic mode.
• A Pro mode message refers to an exposure slider that is hidden; use Tools → Exposure.

Planned

Items in the roadmap below are not yet implemented.

Roadmap

Priority	Area	Planned work
1	Stability	Fix known issues; improve camera recovery and error handling
2	Performance	Publish a device test matrix; load LUTs on demand
3	Video recording	Chunked storage for long recordings; long-session testing
4	Android WebView	Reference wrapper with permissions and blob: download handling
5	Camera features	Better multi-lens selection; improved Night and Portrait processing
6	Media management	Multi-select, sorting, and filtering
Future	Accessibility and reach	English localization, accessibility review, installable PWA

Project Structure

.
├── UltraCam-Tools-Settings.html   # Application: UI, styles, logic, embedded LUTs
└── README.md                      # Documentation

Contributing

Contributions are welcome.

1. Fork the repository and create a branch: git checkout -b fix/short-description.
2. Keep the app dependency-free and self-contained unless a change is discussed first.
3. Avoid editing the Base64 LUT data by hand; CRC validation will reject altered bytes.
4. Test photo and video capture on a real device, with LUTs on and off.
5. Open a pull request describing the change, device, Android version, and browser or WebView version.

For bug reports, attach the in-app capability report and error log. Review them first, as they include device and browser details.

License

No license has been specified yet. Until a LICENSE file is added, default copyright applies and reuse rights are not granted.

[!IMPORTANT]
Third-party LUT rights need verification. Embedded metadata suggests that some LUTs originate from third-party tools or packs. Before public distribution, confirm redistribution rights for every LUT, add attribution where required, and remove any that cannot be cleared. A future project license will not automatically cover third-party assets.

Product and company names that appear in LUT titles belong to their respective owners. No affiliation or endorsement is implied.

UltraCam

GPU color grading for the mobile web camera.

Technology-driven camera development.

© <YEAR> <PROJECT OWNER>
