# Research — Checkpoint 0

**Status:** Environment and source investigation complete. No capture code has been changed. The first implementation remains gated on user approval.

## Local environment verified

| Area | Observed result |
|---|---|
| Mac | Mac mini, identifier Mac18,5; Apple M6; 12 CPU cores (2 Super, 4 performance, 6 efficiency), integrated 12-core GPU; 24 GB unified memory; arm64 |
| macOS | 27.2.1, build 26B131; Darwin 27.2.0 |
| Displays | 3840×2160 at 160 Hz, and a second 1920×1080 at 144 Hz. OBS/game capture target was not established from the hardware inventory alone. HDR/VRR/HiDPI mode were not established. |
| OBS | 33.0.2, arm64, bundle build 44751735020; app minimum macOS 13.0; `libobs` compatibility version 33.0.0. User-provided active log also identifies 33.0.2 and M6; the log records OBS video output 1920×1080 at 60/1, NV12, Lanczos, and OpenGL renderer. NV12 is the OBS output setting, not proof of ScreenCaptureKit input format. The same log reports Screen Capture permission already granted and a capture source in a scene while an empty scene is later selected. |
| Installed development tools | Apple Command Line Tools at `/Library/Developer/CommandLineTools`; Apple Clang 21.0.0; Swift 6.4.2; macOS SDK 27.2. Full Xcode is not selected/available: `xcodebuild` reports that the active developer directory is the Command Line Tools instance. `cmake`, `ninja`, and `pkg-config` were not found; Homebrew 7.0.20 exists. No tools were installed. |
| OBS bundle | `/Applications/OBS.app`, signed Developer ID application; arm64. Its hardened runtime entitlements include `com.apple.security.cs.disable-library-validation`, supporting external plugin loading without changing OBS's signature. This is evidence of feasibility, not a validation that our eventual bundle loads. Do not disable security controls. |
| OBS module | Official `mac-capture.plugin` exists in the app, arm64, version 33.0.2. The app has separate libobs framework, graphics backends, and plugin bundles. The libobs framework does not contain public headers. Exact 33.0.2 source must supply headers/config for a separately compiled module. |

Sensitive `system_profiler` fields (serial, computer/account names, hardware UUIDs) were not recorded. See `INSTALLATION_LOG.md` for pre-existing tools and the explicit no-system-change audit.

## Installed OBS 33.0.2 capture implementation

Inspected the release-tagged source, not `master`:

- `plugins/mac-capture/mac-sck-video-capture.m` constructs a persistent `SCStream` in source creation and stops/destroys it when the OBS source is destroyed or reconfigured. For display/application capture, it initializes output width/height from the selected display's physical pixel mode; for a window it starts from window frame dimensions in points. It sets queue depth **8**, and `minimumFrameInterval` to 0.9× OBS's frame interval (e.g. at 60 fps, a 15 ms interval, nominally up to ~66.7 samples/s); uses OBS's preferred SCK format; and does not set `captureResolution` or `scalesToFit` in the inspected stream setup.
- The video source's `video_tick` only skips IOSurface texture updates when `obs_source_showing()` is false; the SCK stream is already running. There is no activate/deactivate callback in this `obs_source_info`. The stream remains until source destruction/reconfiguration. This is consistent with the reported possibility that a source retained in another scene continues to capture, but alone does not prove it causes the FPS penalty.
- `plugins/mac-capture/mac-sck-common.m` obtains the sample's `CVPixelBuffer` IOSurface, retains/references the current surface under a mutex, and releases the previous one. `video_tick` rebinds an existing OBS graphics texture with `gs_texture_rebind_iosurface()` or creates it with `gs_texture_create_from_iosurface()`. Rendering binds/draws that texture. The video path does not copy pixel data into a CPU frame. It does call `CVPixelBufferLockBaseAddress` around IOSurface retrieval; cost/necessity should not be assumed without measurement.
- Capture callbacks use sample buffer dimensions for non-window capture and ScreenCaptureKit frame attachments (content rect/scale factors) for window dimensions. The code updates reported source width/height from delivered frame metadata. The stream is created once and callbacks run asynchronously; `SCShareableContent` is queried to populate/rebuild content lists, not once per delivered frame.
- Official code selects 64-bit RGBA half-float (`kCVPixelFormatType_64RGBAHalf`) on arm64 at macOS 15+ and 32-bit BGRA otherwise. This observed source setting is separate from OBS's 1080p NV12 output.
- Module `mac-capture` registers standard source ID `screen_capture`; the experimental plugin must use a distinct ID and must not replace or register the same ID.

Source snapshots: [video capture](https://raw.githubusercontent.com/obsproject/obs-studio/33.0.2/plugins/mac-capture/mac-sck-video-capture.m), [common callback/IOSurface](https://raw.githubusercontent.com/obsproject/obs-studio/33.0.2/plugins/mac-capture/mac-sck-common.m), [state](https://raw.githubusercontent.com/obsproject/obs-studio/33.0.2/plugins/mac-capture/mac-sck-common.h), [registration](https://raw.githubusercontent.com/obsproject/obs-studio/33.0.2/plugins/mac-capture/plugin-main.c), [module CMake](https://raw.githubusercontent.com/obsproject/obs-studio/33.0.2/plugins/mac-capture/CMakeLists.txt).

## ScreenCaptureKit dimensions and modes

The installed SDK's `SCStream.h` documents that output `width` and `height` are pixels; screen sample buffers are IOSurface-backed and their dimensions are those configured. Those properties and `scalesToFit` have macOS 12.3 availability. `captureResolution` and `SCCaptureResolutionType` are available from macOS 14.0. Apple's enum documentation defines Automatic as system-selected quality, Best as highest available, and Nominal as one point to one pixel; the OBS #10636 maintainer response warns Nominal can trade away Retina-resolution window detail. Explicit width/height is therefore the smallest independent variable for Checkpoint 1; do not simultaneously tune capture-resolution mode.

For independent-window capture, Apple's SDK says `scalesToFit=true` scales both up and down to configured dimensions, `false` scales down only; aspect ratio is preserved by default. This is an output-size setting, not evidence that the compositor avoids high-resolution internal work. Log `CVPixelBufferGetWidth/Height` and stream configuration, then verify actual delivery.

`minimumFrameInterval` throttles output (1/60 means up to 60 FPS); OBS's inspected code uses 0.9 of this interval. Apple's current API header says the queue depth defaults to eight; the Apple capture guide says three. The inspected OBS code explicitly sets eight. This conflict makes it especially important to explicitly preserve OBS's `8` in Checkpoint 1 and not infer a better queue from documentation alone. Apple says not to exceed eight.

Potential formats in the installed SDK include BGRA, 10-bit packed RGB, NV12 video/full-range, 10-bit bi-planar YUV and 64-bit RGBA half-float. Format or HDR changes are not part of Checkpoint 1.

## Performance issue and comparative work

**OBS issue #10636** reports SCK degradation on macOS 14 and notes display/application capture and especially window capture. An Apple developer suggested `SCCaptureResolutionNominal` as a workaround; OBS's maintainer explained that it maps points to pixels and can make Retina window capture blurrier. The thread later reports macOS improvements, but continuing variability with external/high-refresh and scaled HiDPI setups; it does not establish a general fix or prove that resolution alone causes this user's result. The reported capture being in an unused scene has a concrete lifecycle lead to test separately after the resolution experiment.

**Hyperion issue #2039/PR #2047:** the issue's original implementation used per-frame screenshot capture and shareable-content enumeration. The merged PR's measured optimization uses one persistent `SCStream`, async output, target dimensions at the API, cached/reused frame state, allocation/lifecycle fixes, and stops when the grabber is inactive. PR author reports a Hyperion-specific M4 result; those numbers are not a prediction for OBS or WoW. Persistent sessions, direct dimensions and reuse transfer conceptually. The major root cause—per-frame `SCScreenshotManager`/enumeration—does not transfer: OBS 33.0.2 already uses a persistent `SCStream` and does not enumerate content every video frame. OBS already has an IOSurface GPU texture path; replacing it with a pixel-buffer/async output path is not a justified optimization.

**Third-party Mac Game Auto Capture (review only):** repository is MIT-licensed. Its implementation uses an app/window selection policy, explicit 1920×1080 output, `scalesToFit`, persistent stream, and a game-only filter; its screen callback locks the pixel buffer base address and passes a CPU-addressable `obs_source_frame` to `obs_source_output_video()`. That differs from OBS 33.0.2's IOSurface-to-graphics-texture handoff. No code, binary, or script was copied, downloaded locally, installed, or executed. The project already has an MIT license. OBS source/template is GPL-2.0; avoid copying OBS implementation code into this repo and retain license notices. Revisit licensing before distributing any binary/source combination; do not change the existing license silently.

## Standalone plugin feasibility and proposed experiment

**Assessment: a separate plugin is feasible without rebuilding OBS or touching `/Applications/OBS.app`.** OBS docs and template support dynamically loaded source modules, and this OBS app is arm64 with a separate installed libobs framework, an existing plugin folder, and the host entitlement `disable-library-validation`. Third-party plugin CMake shows the usual standalone `.plugin` model. However, the local app bundle lacks libobs headers and CMake/Ninja/pkg-config are absent. A proper build needs release-matched 33.0.2 headers/config (source/header-only fetch or clone), link to the installed `libobs.framework`, and a small native module bundle. Acquiring dependencies must be logged; no build dependency is installed before Checkpoint 0 approval.

**Smallest Checkpoint 1 plan:** create one ARM64 standalone OBS module with a unique source ID/name. Provide only a manual running-window selector backed by `SCShareableContent`; create a desktop-independent `SCContentFilter` for the selected game window, never a display/desktop fallback. Request 1920×1080 by `SCStreamConfiguration.width/height`; leave `captureResolution` unchanged/default; retain the official OBS format choice, color/effect handling, queue depth 8, OBS-derived frame interval, persistent stream behavior, and IOSurface-backed `gs_texture_create_from_iosurface` / rebind path. Log requested and actual dimensions and count delivered frames over time. Do not yet add resolution/FPS/queue controls, automatic game detection, audio, suspension, or pixel-format changes. Keep the official source installed and untouched. Build, automated checks, actual loader/source test, and user gameplay benchmark are required before presenting Checkpoint 1; then wait.

The first benchmark answers only whether the **requested/delivered smaller output dimensions** change game FPS under comparable conditions. It cannot prove WindowServer root cause, recovery on inactive scenes, or effectiveness of lifecycle/pixel-format/queue changes. If FPS does not improve, stop resolution tuning and choose the next experiment with the user based on actual metrics.

## Security, licensing, and limitations

- ScreenCaptureKit requires OBS's screen-recording permission; the supplied active log says it is already granted. No new permission is requested in this research step. The new source will use an explicit window filter and never expose desktop content on target loss.
- The OBS app's host entitlement permits external libraries; this is read-only signature inspection, not authorization to weaken security. Use local build/signing only; no quarantine stripping, Gatekeeper/SIP changes, injection, or extra permissions.
- Existing repository `LICENSE` is MIT. OBS 33.0.2 COPYING and OBS plugin template are GPL-2.0, while the reviewed third-party project is MIT. No OBS or third-party code is vendored at Checkpoint 0; distribution/licensing of a linked plugin needs careful review.
- Current environment does not have a build system installed beyond CLT. Full Xcode is absent; SDK/API declarations exist in the CLT SDK. Need obtain CMake or use an equally reproducible project-local/Make build approach only after approval and log any installation/download.
- A 1920×1080 SCK IOSurface contains one-quarter the pixels of a 3840×2160 surface. This only bounds delivered pixel count; internal display composition, downscaling, synchronization, display refresh, HDR/HiDPI and game presentation could dominate. No performance guarantee.
- Actual game capture support, background-window behavior, screen permissions, stream stability, actual frame dimensions/FPS and real gaming performance remain untested by the agent.

## Benchmark protocol

Keep WoW location, view/camera, character, graphics/internal render scale, display/mode/refresh, OBS profile/scene/output settings, power and other apps fixed. Stabilize before runs. The first experiment should compare the user-reported no-capture baseline, modern SCK capture, deprecated Display Capture, and the new game-window source with OBS not encoding; use repeated equal-duration samples if practical. Do not change global FPS, renderer, encoder, VSync, or display scaling while comparing. Record average FPS and preferably frame-time/1% low, OBS capture frame count/FPS and requested/actual dimensions, WindowServer/OBS CPU and GPU if available, presentation HUD, image quality, stutter/drop notes, scene state, and test conditions. Results remain manually measured by the user unless instrumentation establishes otherwise.

## References (primary sources)

- OBS #10636: https://github.com/obsproject/obs-studio/issues/10636
- OBS 33.0.2 tagged capture implementation: https://github.com/obsproject/obs-studio/tree/33.0.2/plugins/mac-capture
- OBS 33.0.2 `mac-sck-video-capture.m`: https://raw.githubusercontent.com/obsproject/obs-studio/33.0.2/plugins/mac-capture/mac-sck-video-capture.m
- OBS 33.0.2 `mac-sck-common.m`: https://raw.githubusercontent.com/obsproject/obs-studio/33.0.2/plugins/mac-capture/mac-sck-common.m
- OBS 33.0.2 `mac-sck-common.h`: https://raw.githubusercontent.com/obsproject/obs-studio/33.0.2/plugins/mac-capture/mac-sck-common.h
- OBS 33.0.2 plugin build: https://raw.githubusercontent.com/obsproject/obs-studio/33.0.2/plugins/mac-capture/CMakeLists.txt
- OBS plugin template: https://github.com/obsproject/obs-plugintemplate
- OBS plugin docs: https://docs.obsproject.com/plugins
- OBS graphics docs: https://docs.obsproject.com/graphics
- OBS 33.0.2 license: https://raw.githubusercontent.com/obsproject/obs-studio/33.0.2/COPYING
- Apple `SCStreamConfiguration`: https://developer.apple.com/documentation/screencapturekit/scstreamconfiguration
- Apple macOS capture guide: https://developer.apple.com/documentation/screencapturekit/capturing-screen-content-in-macos
- Apple capture modes: https://developer.apple.com/documentation/screencapturekit/sccaptureresolutiontype
- Apple queue depth: https://developer.apple.com/documentation/screencapturekit/scstreamconfiguration/queuedepth
- Apple minimum interval: https://developer.apple.com/documentation/screencapturekit/scstreamconfiguration/minimumframeinterval
- Hyperion issue #2039: https://github.com/hyperion-project/hyperion.ng/issues/2039
- Hyperion PR #2047: https://github.com/hyperion-project/hyperion.ng/pull/2047
- Third-party comparison (not used): https://github.com/LukeOkk/obs-mac-game-auto-capture
- User-provided OBS log: https://obsproject.com/logs/YEufojNoByYTkBBZ
