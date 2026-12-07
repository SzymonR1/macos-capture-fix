# Capture architecture and experiment boundary

## OBS 33.0.2 reference pipeline

```mermaid
flowchart LR
    A[ScreenCaptureKit filter + SCStream] -->|CMSampleBuffer with CVPixelBuffer/IOSurface| B[mac-sck-common callback]
    B -->|retain current IOSurface| C[mutex-protected latest surface]
    C -->|OBS video_tick when showing| D[create or rebind gs_texture]
    D --> E[OBS render effect / graphics backend]
    E --> F[OBS scene composition and scaling]
    F --> G[OBS output / encoder]
```

The installed OBS 33.0.2 source and logs are the reference, not assumptions from older releases. Its ScreenCaptureKit source creates one stream and registers async screen/audio callbacks. It chooses target filters by display, window, or application. For display and application modes it sets stream dimensions from the selected display's physical pixel mode. For independent-window mode it begins with window dimensions in points and later updates reported dimensions from sample attachments. The source requests OBS-derived timing, explicitly sets queue depth 8, and selects 64RGBAHalf for arm64/macOS 15+ or BGRA otherwise.

The screen callback extracts a CVPixelBuffer's IOSurface, holds a reference in the latest-frame state, and does not read/copy pixel bytes into a CPU frame. On the OBS video tick, an existing graphics texture is rebound to the latest surface or created from it; rendering draws that texture. `CVPixelBufferLockBaseAddress` is used around IOSurface retrieval, but the code does not access its base address. Do not infer this lock is free or costly without profiling. The source's output width/height is updated from delivered frame data/attachments.

## Lifecycle observation

The SCK stream is started during OBS source creation and stopped during destruction or when settings force a rebuild. `video_tick` skips texture work when `obs_source_showing()` is false, but that is not a `SCStream.stopCapture` call. The inspected source info provides no visibility activation/deactivation callback to suspend the stream. Therefore a capture source retained by an inactive scene may still receive SCK frames. This is an observed implementation detail and a testable lifecycle hypothesis, not proof that the stream alone explains reported FPS changes.

Do not modify lifecycle behavior in the direct-resolution experiment. Scene dependencies, Studio Mode, nested scenes, and projectors make visibility-only shutdown unsafe; handle only in the dedicated later lifecycle checkpoint.

## Direct-size experiment

ScreenCaptureKit `SCStreamConfiguration.width`/`height` represent pixel dimensions for output sample buffers. `SCStream.h` says delivered screen sample buffers are IOSurface-backed and use configured dimensions. For a selected game window, the source will use a desktop-independent `SCContentFilter`, explicitly request 1920×1080 output, and inspect actual `CVPixelBufferGetWidth/Height` on delivered frames. This is the minimal direct-output experiment; it does not guarantee that WindowServer or the game avoids higher-resolution composition.

`scalesToFit` is specific to independent window sizing behavior: enabled means scale up/down to fit, disabled means downscale only; aspect ratio defaults preserved. Use only if required for a 16:9 selected test window and document it; do not combine unrelated crop/format/mode changes. `captureResolution` (Automatic/Best/Nominal) is a separate macOS 14+ setting, not assigned in OBS 33.0.2's inspected setup. Leave it unchanged for Checkpoint 1.

## Game-only and failure behavior

The experiment must require a manually selected application/window and must not fall back to display capture. A missing/relaunched window should leave the source black or explicitly unavailable; it must never reveal the desktop or another application's contents. Validate selected-window behavior during app switching. Fullscreen/Metal windows may have platform-specific availability or black-frame constraints; these remain untested.

## Standalone module boundary

OBS plugins are dynamic modules that register sources through `obs_module_load()` and `obs_register_source()`. Build an independent module linked against the installed 33.0.2 libobs framework and Apple frameworks, under a unique source ID. Install only to the per-user plugin directory. Keep the official `mac-capture.plugin`, OBS app, scenes, profiles, and configuration untouched. Host code-signing inspection found `disable-library-validation`; this supports feasibility but is not a reason to bypass signing or quarantine controls.

No local OBS public headers are bundled in the app, so a build will need source-matched headers/config; a full OBS build is not indicated. No build tool was installed during Checkpoint 0. See `RESEARCH.md` for API/release sources and `INSTALLATION_LOG.md` for audit state.
