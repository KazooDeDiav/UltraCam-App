
UltraCam
Capture Every Moment. Shape Every Frame.
A modern mobile camera experience focused on creative control, cinematic color, flexible capture settings, and a clean interface.
Camera · Video · LUT Color · Pro Controls · Gallery · Performance Tools

Overview
UltraCam brings essential camera controls and creative tools into one focused application. It combines a live camera preview, multiple shooting modes, color filters, embedded 3D LUT presets, video recording, an integrated media gallery, and a wide range of customization options.
The interface is designed around quick access: frequently used controls stay close to the viewfinder, while advanced tools and detailed preferences are organized in dedicated panels.
Highlights
Six dedicated shooting modes for different capture scenarios.
Live color processing with built-in 3D LUT presets.
Photo and video capture with configurable output preferences.
Manual camera controls when supported by the device.
Integrated gallery with preview, save, share, and delete actions.
Performance profiles and live diagnostics.
Customizable interface styles, controls, and capture profiles.
Camera Modes
Mode
Description
Photo
Capture still images in JPEG format with configurable image quality.
Video
Record video with selectable resolution, frame-rate settings, and quality priorities.
Cinematic
A widescreen 16:9 look with a 24 FPS target and a film-style image treatment.
Portrait
Adds a simulated background-blur effect for a portrait-style look.
Night
Uses a multi-frame capture approach. Keep the device steady while taking a shot.
Pro
Exposes manual controls such as ISO, shutter time, color temperature, and focus distance when the camera makes them available.
Creative Controls
Color Filters
Choose from the built-in looks:
Original
Vivid
Dramatic
Mono
Noir
Warm
Cool
Ultra
3D LUT Color
UltraCam includes 17 embedded LUT presets for creative color grading. LUT intensity can be adjusted directly from the camera tools panel.
Available presets include:
Apple Log 2 Restore · Blue HD · BM4 · Clean GV · Green 2 · Long Beach Morning · Kodachrome 64 · VID JHK4 · Water HD · 4K Colour · Action Movie · Blue Colour · Blue Hill · Canon V1 (Log) · Cinematic Film · Cinematic for Log · Cinematic V2 (Rec.709)
LUT processing requires compatible WebGL 2 support. If the device does not provide it, LUT features may be unavailable while other camera functions can remain usable.
Exposure & Composition
Exposure compensation control.
Flash/torch toggle when supported.
Capture timer: off, 3, 5, or 10 seconds.
Aspect ratios: 3:4, 9:16, 1:1, 16:9, and full view.
Composition grid and crosshair guide.
Golden-ratio guides, diagonal guides, center marker, and 90% safe-frame overlay.
Horizon level using the device's motion sensors when available.
Histogram and highlight-clipping warning.
Zoom & Focus
On-screen zoom steps up to the configured limit.
Pinch-to-zoom with adjustable sensitivity.
Tap-to-focus where supported by the camera.
Optional front-camera mirror preview.
Select the starting camera and preferred zoom level.
Zoom beyond the device's optical capability is digital zoom (cropping), not optical magnification. Available focus, exposure, flash, and manual controls vary by device.
Photo & Video Capture
Photos
JPEG output.
Adjustable JPEG quality.
Optional date-and-time stamp.
Optional shutter sound.
Configurable file-name prefix.
Optional automatic download to the device after capture.
Video
Resolution choices: 720p, 1080p, and 4K.
Adjustable frame-rate target up to 30 FPS; Cinematic mode targets 24 FPS.
Video quality priorities: Compact, Standard, and High.
Audio capture when microphone access and device support are available.
Optional recording time limit.
Low-storage warning.
Actual resolution, frame rate, encoder, file format, and recording quality depend on the camera, device hardware, operating environment, and available storage. The application selects a compatible recording format where possible.
Built-in Gallery
Captured media is organized in the UltraCam Gallery. From the gallery, you can:
Browse saved photos and videos.
Open media in a larger preview.
Save media to the device.
Share media using the device's available sharing options.
Delete individual items.
An automatic-save preference can download new captures to the device after they are saved in the in-app gallery.
Performance & Diagnostics
UltraCam includes controls intended to help balance visual quality and responsiveness across different devices.
Performance Profiles
Profile
Purpose
AUTO
Adjusts performance behavior based on measured camera and recording results.
QUALITY
Prioritizes visual quality and avoids automatic recording-quality reduction.
SMOOTH
Prioritizes recording stability and a lighter interface.
Additional performance tools include:
Preview graphics selection: 720p, 1080p, and 4K targets.
Recording frame-rate target adjustment.
Live performance monitor for camera frames, LUT rendering, processing time, and recording statistics.
Device capability and compatibility report.
Application error log.
Storage usage check and persistent-storage request where supported.
Screen wake lock option to help prevent the display from sleeping during use.
Performance and graphics options are targets, not guarantees. The device and its camera/encoder determine the final result.
Personalization & Settings
UltraCam provides detailed preferences, including:
Interface styles: Glass Morphism, Liquid Glass, Aurora, Dark, and White.
Interface animation toggle and lightweight UI mode.
Interface scale and touch-feedback settings.
Automatic control hiding and configurable accent color.
Default camera, zoom, aspect ratio, filter, timer, and grid.
Pinch-zoom sensitivity and remembered zoom.
Photo quality and video bitrate priority.
Volume buttons as a shutter, when the host application supports it.
Capture profiles to save and reuse a group of shooting preferences.
Searchable settings with category navigation.
Preference backup and restore using text.
Preference backups contain settings only. They do not include gallery photos or videos.
Getting Started
Open UltraCam on a supported device or in a compatible mobile environment.
Grant camera and microphone access when prompted.
Choose a shooting mode from the mode selector.
Adjust zoom, timer, aspect ratio, exposure, filters, or LUT settings as needed.
Press the shutter to take a photo or start/stop video recording.
Open the thumbnail beside the shutter to browse your captures.
Open Tools and Settings to access advanced controls and personalization.
Permissions
Permission
Why it is needed
Camera
Live preview, photos, and video recording.
Microphone
Audio in video recordings.
The application stores captured media in its on-device gallery storage. Saving or sharing media with other device applications may also invoke the operating system's download or sharing interface.
For an installed package, the application container must correctly pass camera and microphone permission requests to UltraCam. If camera access does not start, check the device's app permissions and the container's permission settings.
Compatibility Notes
Designed with mobile use in mind.
Camera access requires a supported device and a secure application context.
Some camera controls are shown only when the device exposes the corresponding capability.
LUT processing requires WebGL 2.
Sensor-based horizon leveling requires motion-sensor access.
Automatic downloads, sharing, screen wake lock, and volume-button capture depend on operating-system and container support.
4K capture and high-bitrate recording require compatible camera hardware, encoders, and sufficient storage.
Troubleshooting
Issue
What to check
Camera preview does not start
Confirm camera permission, close other apps using the camera, and reopen UltraCam.
Microphone audio is missing
Confirm microphone permission and check whether the recording environment provides an audio input.
LUT options cannot be enabled
Check whether WebGL 2 is available on the device.
Manual controls are missing
The camera may not expose those controls to the application.
Recording stutters
Try AUTO or SMOOTH, lower the recording resolution, and close other camera-intensive apps.
A saved video does not play in the in-app preview
Save it to the device and open it with a compatible media player.
Automatic download does not occur
Check download permissions and the behavior of the browser or installed application container.
Project Notes
UltraCam is built around a mobile-first camera workflow: fast access to everyday capture controls, optional advanced color tools, and detailed settings for users who want more control over their shots.
The availability of advanced features is intentionally capability-aware. A setting may be unavailable or behave differently depending on the camera hardware, operating system, browser, or installed application environment.

UltraCam
Capture with control. Create with color.
