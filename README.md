
ULTRACAM
Capture your perspective.
A modern, mobile-first camera experience powered by Web APIs, WebGL 2, and a custom Liquid Glass interface.

￼ ￼ ￼ ￼ 

A camera project built for people who love control, color, and a clean shooting experience.

✨ About UltraCam
UltraCam is a mobile-first camera application built in a single HTML project. It combines a live camera preview, photo and video capture, embedded color LUTs, creative filters, composition tools, a built-in media gallery, and deeply customizable settings.
The interface uses a refined Liquid Glass visual language: translucent surfaces, soft highlights, fluid interactions, and a minimal dark camera workspace. The camera experience stays front and center while the tools remain easy to reach.
More than a camera layout — UltraCam brings camera controls, creative color, and device diagnostics into one compact experience.
🚀 Highlights
📷 Six shooting modes
Switch between six dedicated shooting modes:
Mode
What it does
PHOTO
Capture still photos.
VIDEO
Record video with microphone audio when permitted.
CINEMATIC
Uses a 16:9 framing preset and a 24 FPS target.
PORTRAIT
Adds a simulated background-blur preview effect.
NIGHT
Applies a brighter preview treatment for night scenes.
PRO
Exposes manual controls such as ISO, shutter speed, color temperature, and focus distance when the device supports them.
🎨 Built-in color lab
17 embedded 3D LUT presets — stored directly inside the HTML project, with no separate LUT download required.
WebGL 2 color processing for the live LUT preview and supported capture paths.
Adjustable LUT intensity for dialing in the look.
Creative filters: Original, Vivid, Dramatic, Mono, Noir, Warm, Cool, and Ultra.
LUT examples include Apple Log 2 Restore, Canon V1 (Log), Kodak 64, Cinematic Film, and Blue HD.
🎛️ Camera controls
Front and rear camera switching.
Hardware zoom when exposed by the device, with digital crop zoom as a fallback.
Pinch-to-zoom and tap-to-focus options.
Exposure compensation and torch/flash controls when supported.
Multiple framing ratios: 9:16, 3:4, 1:1, 16:9, and full screen.
Shutter timer presets and composition grid controls.
Front-camera mirror preview option.
🎯 Composition & exposure tools
Golden-ratio guide lines.
Diagonal composition guides.
Center crosshair.
90% safe-frame guide.
Horizon level using the phone's motion sensors, when available.
Live histogram and exposure-warning overlay.
🗂️ Built-in gallery & media handling
Internal gallery for captured photos and videos.
Media stored locally through IndexedDB in the app's browser/WebView storage.
Preview, share, download to the device, and delete individual media items.
Optional automatic download after capture.
JPEG photo-quality presets and customizable filename prefixes.
⚡ Performance controls
AUTO, QUALITY, and SMOOTH performance modes.
Preview graphics and frame-rate controls.
Optional performance monitor for camera frames, LUT rendering, and recording-frame measurements.
Lightweight UI option to reduce blur and shadows without intentionally lowering photo/video output quality.
Adaptive LUT-preview scaling when the device is under load.
Optional screen wake lock to help prevent the screen from sleeping during use.
🧊 A customizable interface
Choose a visual style that fits your setup:
Glass Morphism
Liquid Glass
Aurora
Dark
White
Additional interface options include adjustable control size, accent colors, haptic feedback, motion/animation controls, and automatic control hiding. A settings search field helps you jump to a setting without manually browsing every section.
🧰 Profiles, diagnostics & maintenance
Save and reuse shooting profiles with camera preferences, filters, ratios, timer, grid, and other options.
Generate and copy a device capability report.
Inspect supported browser features such as camera access, MediaRecorder, WebGL 2, IndexedDB, and Wake Lock.
View and clear the app's locally stored JavaScript error log.
Back up and restore app preferences using text.
Reset preferences without intentionally deleting the media gallery or embedded LUT data.
📥 Download UltraCam
You can get the project directly from this GitHub repository:
Option 1 — Download the HTML file
Open UltraCam-Tools-Settings.html in the repository.
Select Raw (or the download icon, if shown).
Save the HTML file to your device.
Option 2 — Download the whole project
Open the repository's main page.
Tap Code.
Select Download ZIP.
Extract the ZIP file and open UltraCam-Tools-Settings.html.
The main app file is UltraCam-Tools-Settings.html. If you rename it to index.html for web hosting, update the filename wherever your project or packaging setup expects the original name.
📱 Running on Android
UltraCam is an HTML-based camera project and can be used in a compatible mobile browser or packaged inside an Android WebView.
Open UltraCam from a secure web origin (HTTPS is recommended) or a correctly configured Android WebView.
Allow Camera and Microphone permissions when prompted.
Tap Izinkan & Mulai to start the camera.
Open Tools → Pengaturan to customize the camera and interface.
For an Android WebView wrapper, the host app must correctly handle camera/microphone permission requests and enable the web features required by the project, including JavaScript, media capture, WebGL 2, and local web storage.
🧩 Technology
Technology
Role in UltraCam
HTML5
App structure and camera interface
CSS
Responsive layout, Liquid Glass styling, and animations
JavaScript
Camera controls, capture workflow, gallery, and settings
getUserMedia()
Live camera and microphone streams
MediaRecorder
Video recording where supported
WebGL 2
GPU-accelerated LUT preview and color processing
IndexedDB
Local photo/video gallery storage
Screen Wake Lock API
Optional keep-screen-awake behavior
Device sensor APIs
Optional horizon-level information
⚠️ Compatibility notes
UltraCam uses browser and device APIs. The features available can vary by Android version, browser, WebView implementation, camera hardware, and permissions.
Manual ISO, shutter, focus, white balance, torch, and hardware zoom controls appear only when the device exposes the required capabilities.
LUT processing requires WebGL 2. Devices without WebGL 2 can still use the camera's other supported features, but LUT processing will not be available.
Video recording depends on MediaRecorder and the formats supported by the current browser/WebView.
Digital zoom is a crop, not optical magnification. Hardware zoom is used only when the camera exposes it.
Automatic download behavior depends on the browser or WebView's download handling.
Performance and output results depend on the device's camera, GPU, encoder, memory, and available storage.
🔐 Permissions & local media
UltraCam requests camera access for photo/video capture and microphone access for video audio. Captured media is stored in the app's local IndexedDB gallery. The optional automatic-save setting also triggers a device download; actual download handling depends on the browser or Android WebView wrapper.
🛠️ Project structure
.
├── README.md
└── UltraCam-Tools-Settings.html
The main application, styling, JavaScript logic, and embedded LUT data are contained in the HTML file.

ULTRACAM  ·  Create. Capture. Keep the moment.
