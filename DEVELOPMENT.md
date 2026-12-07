# Development state

## Current checkpoint

**Checkpoint 0 — environment and research complete; awaiting user approval for Checkpoint 1.** No source code or OBS installation has been modified. No build was attempted because this checkpoint is research/documentation and no implementation has been approved.

## Verified baseline

- Mac mini Mac18,5; Apple M6; 12-core CPU (2 Super, 4 performance, 6 efficiency), 12-core GPU, 24 GB unified memory; macOS 27.2.1 build 26B131, arm64.
- Connected displays: 3840×2160/160 Hz and 1920×1080/144 Hz.
- Installed OBS 33.0.2 arm64, bundle build 44751735020, minimum macOS 13.0. User log reports output 1080p60/NV12 and OpenGL. Existing Screen Capture permission is logged as granted.
- Local Apple Command Line Tools, Clang 21.0.0, Swift 6.4.2, SDK 27.2. Full Xcode, CMake, Ninja, and pkg-config are absent. Homebrew is pre-existing. No dependency installation was performed.
- Repository began clean on `main`, tracking `origin/main`, at `d8d61ed`; existing remote `origin` is a public GitHub repository. The public-remote restriction means local commits are permitted, but **do not push without explicit user approval**. No push has occurred.

See `RESEARCH.md`, `ARCHITECTURE.md`, `BENCHMARKS.md`, and `INSTALLATION_LOG.md` for evidence/details.

## Findings and active hypotheses

1. OBS 33.0.2 SCK source uses output dimensions based on display pixel size for display capture, a persistent stream, explicit queue depth 8, OBS-FPS-derived interval, platform-selected pixel format, and IOSurface-to-OBS-texture transfer.
2. The source stream is initialized at source creation, and the inspected source does not suspend on hidden/inactive scene; texture rebinding/render checks visibility, not stream delivery. This is a lifecycle lead, not causal proof of the FPS loss.
3. Direct `SCStreamConfiguration.width/height` is documented as output size and sample buffers are IOSurface-backed. The current SDK supports these properties; `captureResolution` is macOS 14+ and not used by the inspected OBS source. Keep resolution mode unchanged for the first controlled experiment.
4. Hyperion's per-frame screenshot/enumeration root cause differs from OBS, which already uses a persistent `SCStream`. Direct API dimensions are transferable; claim of gaming-FPS benefit remains untested.

## Next intended action (gated)

Wait for user approval. If approved, implement only a minimal standalone ARM64 source that explicitly selects a game window (desktop-independent content filter, no desktop fallback), requests 1920×1080 output through ScreenCaptureKit, preserves the OBS texture/format/FPS/queue/lifecycle behavior, and logs requested/actual dimensions and delivered rate. Obtain release-matched 33.0.2 headers and a reproducible build setup only then; log all downloads/installations first/at the time they occur. Build/test, present exact artifact and manual benchmark, then stop for feedback.

## Checkpoints

| Checkpoint | State | Notes |
|---|---|---|
| 0 — environment/research | Complete | Docs now established; no code changes; waiting for approval |
| 1 — direct 1080p | Not started | Requires approval |
| 2 — selectable resolution/modes | Not started | Only after useful Checkpoint 1 result |
| 3 — GPU transfer | Not started | One evidence-based optimization per test |
| 4 — FPS/queue | Not started | Keep variables independent |
| 5 — lifecycle | Not started | Test all scene/projector dependencies |
| 6 — standalone package | Not started | No installation yet |
| 7 — real streaming | Not started | No streaming validation yet |

## Failed experiments / bugs / stable source

- No project implementation experiment has run; none has failed.
- Previously tried by the user (not re-run here): renderer, preview, hide/minimize, global OBS FPS, audio, encoders, Game Mode, display mode, VSync/triple buffering/fullscreen-windowed, and external hardware toggles; see `MASTER_PROMPT.md`.
- Latest stable **source-code** commit: `d8d61ed` (initial repository, no capture implementation). This checkpoint's documentation commit is separate and will not be pushed to the public remote without explicit approval.
- No outstanding implementation bug is known; build prerequisites are missing locally and must be addressed after approval.

## Checkpoint 0 audit summary

No software, package, dependency, repository, plugin, or framework was installed/downloaded locally. No OS/OBS/game settings or permissions were modified, no privileged command was run, no outside-repo file was changed, and no background service/build was started. Read-only remote research pages were retrieved by the reader but not saved locally or executed. See `INSTALLATION_LOG.md`.
