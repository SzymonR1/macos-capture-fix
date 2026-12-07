PROJECT: Mac Game Capture Lite — High-Performance Native macOS Game Capture for OBS Studio
Your role
Act as a senior software engineer specializing in:
* Native macOS application development
* Apple Silicon architecture
* Metal and GPU optimization
* ScreenCaptureKit
* IOSurface and CoreVideo
* Objective-C, Objective-C++, C++, and Swift
* OBS Studio internals and plugin development
* Real-time video processing
* Memory bandwidth optimization
* CPU and GPU profiling
* Low-latency video capture
* Software security
* Git and software release management
Approach this project as a genuine engineering and performance investigation. Do not make assumptions about performance without evidence. Research the existing implementations, develop testable hypotheses, implement incremental changes, and use my manual benchmark feedback to guide development.
You have autonomy over technical implementation decisions, but you must stop at designated testing checkpoints and wait for my feedback.

1. PROJECT OBJECTIVE
Develop a secure, lightweight, high-performance, standalone ARM64 OBS Studio capture plugin for macOS that minimizes the gaming performance penalty associated with screen capture on Apple Silicon.
Project name: Mac Game Capture Lite
The primary use case is playing World of Warcraft Forever on my Mac Mini while streaming and recording directly from the same Mac using OBS Studio.
The plugin should allow me to play at my preferred display resolution and refresh rate while capturing the game at 1920 × 1080 at 60 FPS, without unnecessarily processing full-resolution capture buffers.
The ultimate goal is to preserve as much gaming performance as possible while maintaining excellent video quality, capture stability and compatibility with OBS.
Performance is the primary purpose of this project. Additional features, elaborate interfaces and unnecessary architectural complexity are not priorities.

2. CURRENT ENVIRONMENT
My current environment consists of:
* Apple Silicon Mac Mini
* 24 GB unified memory
* Native 3840 × 2160 gaming monitor
* World of Warcraft Forever
* Game believed to be running natively on macOS using Metal
* Approximately 66% in-game resolution scaling, resulting in roughly 1440p internal rendering
* OBS streaming and recording target: 1920 × 1080 at 60 FPS
* Apple VideoToolbox hardware encoding
* Direct streaming and recording from the Mac Mini
I previously experimented with a dedicated Windows streaming laptop and an AVerMedia GC311 capture card, but the captured image quality was noticeably worse than native Mac recordings.
Therefore, the objective is to solve this through native macOS software capture rather than external capture hardware.
Before beginning development, verify my actual environment:
* Mac model and chip
* CPU and GPU configuration
* macOS version
* OBS version
* OBS architecture
* Installed Xcode and SDK versions
* Available build tools
* Display resolution
* Display refresh rate
* Existing OBS plugin compatibility requirements
Do not rely on assumed versions or hardware specifications when they can be obtained directly from the system.
My existing OBS log is available here:
https://obsproject.com/logs/YEufojNoByYTkBBZ
Inspect the log if useful, but prioritize the current local environment.

3. EXISTING PERFORMANCE INVESTIGATION
Extensive troubleshooting has already been performed.
The following results were observed in approximately the same gameplay environment:
Configuration	Gaming FPS
OBS completely closed	103
OBS open with all capture sources completely removed	Approximately 103
Empty scene with a capture source existing in another scene	88
OBS modern macOS Screen Capture active	83
Apple's native screen recorder	84
OBS deprecated Display Capture	91
Modern macOS Screen Capture produces approximately a 19.4% reduction in gaming FPS.
Deprecated Display Capture produces approximately an 11.7% reduction.
The performance penalty occurs even when OBS is not recording or streaming.
Simply adding a macOS Screen Capture source causes gaming FPS to decrease significantly.
Completely deleting all screen capture sources restores approximately the original gaming performance.
Switching to an empty scene without deleting existing capture sources does not necessarily restore performance.
This suggests that active or retained macOS capture sessions introduce significant GPU, WindowServer or presentation-related overhead.
Previously tested settings
The following changes have already been tested without solving the underlying issue:
* Metal versus OpenGL OBS rendering backend
* OBS preview enabled versus disabled
* Minimizing OBS
* Completely hiding OBS using Cmd + H
* OBS configured at 30 FPS instead of 60 FPS
* Global audio devices disabled
* Different encoder settings
* OBS running without active encoding
* macOS Game Mode enabled versus disabled
* Native 4K display resolution
* WoW Vertical Sync settings
* WoW Triple Buffering settings
* WoW fullscreen and windowed presentation modes
* Disconnecting external capture hardware
Do not repeatedly recommend these as generic solutions.
They may be reused as controlled experimental variables only when there is a specific technical reason.
Metal presentation observations
Apple's Metal Performance HUD has been enabled during testing.
Observed behaviour:
* OBS closed: WoW reports Direct presentation.
* OBS visible with an empty scene: WoW reports Composited presentation.
* OBS hidden with an empty scene: WoW returns to Direct presentation.
* Hiding OBS while capture is active does not meaningfully recover gaming FPS.
The exact presentation mode during every active capture configuration has not been conclusively documented.
Investigate whether screen capture itself changes WoW's presentation eligibility or introduces additional compositor overhead.
Do not assume that Direct versus Composited presentation is the sole cause without further evidence.

4. TECHNICAL HYPOTHESES
Investigate the following hypotheses independently.
Hypothesis A — Excessive capture resolution
OBS's modern macOS capture implementation requests display-dependent capture dimensions rather than the configured streaming resolution.
For display capture, this potentially results in the following pipeline:
4K game output → macOS WindowServer → 4K ScreenCaptureKit buffers → OBS GPU processing → 1080p scaling → hardware encoder.
Even though OBS is configured to stream at 1080p, the original capture may still contain 4K frames.
A 3840 × 2160 frame contains approximately 8.29 million pixels.
A 1920 × 1080 frame contains approximately 2.07 million pixels.
Requesting 1080p capture directly would reduce the number of delivered pixels by 75% compared with 4K capture.
However, this does not automatically imply a 75% reduction in GPU workload, because macOS may still perform internal full-resolution rendering or compositing.
Determine whether requesting smaller frame dimensions directly through ScreenCaptureKit reduces the actual performance penalty.
Hypothesis B — WindowServer and compositing overhead
ScreenCaptureKit may cause WindowServer to perform additional composition, synchronization or surface processing.
This could explain:
* Increased WindowServer CPU usage
* Increased GPU utilization
* Reduced gaming FPS
* Performance degradation before encoding begins
* Similar performance degradation in Apple's native screen recorder
* Limited benefit from reducing OBS's configured FPS
Investigate whether capture changes Metal presentation behaviour, memory bandwidth demand or GPU scheduling.
Hypothesis C — Capture lifecycle inefficiency
OBS may keep capture sessions active even when their corresponding sources are not currently being rendered.
Investigate:
* When capture sessions are initialized
* When they start receiving frames
* Whether source visibility actually stops capture
* Whether inactive scenes retain active streams
* Whether capture sessions can be suspended safely
* Whether multiple capture sessions are running unnecessarily
The desired behaviour is that unused capture sources should not continue imposing significant gaming overhead.
Hypothesis D — Frame transfer inefficiency
Investigate how captured frames are transferred from ScreenCaptureKit to OBS.
Potential inefficiencies include:
* Unnecessary CPU-accessible pixel-buffer processing
* Memory copies
* Texture recreation
* Repeated allocations
* Excessive GPU synchronization
* Redundant texture uploads
* Expensive pixel format conversion
* Inefficient frame queueing
Preserve existing efficient mechanisms where possible rather than replacing them blindly.
Hypothesis E — Display resolution and refresh rate interactions
Investigate whether the performance penalty is affected by:
* HiDPI versus non-HiDPI display modes
* Native versus scaled resolution
* Display refresh rate
* Variable refresh rate
* HDR
* Display compositor behaviour
* Window capture versus application capture
* Fullscreen presentation
These factors should be evaluated only through controlled experiments.

5. REQUIRED RESEARCH
Before implementing the solution, inspect the following references.
Official OBS ScreenCaptureKit performance issue
https://github.com/obsproject/obs-studio/issues/10636
This issue documents substantial performance degradation associated with macOS ScreenCaptureKit, high WindowServer usage, HiDPI resolutions and external displays.
Pay particular attention to:
* Apple developer responses
* Reports of performance recovering after deleting capture sources
* Display resolution and Retina scaling interactions
* The proposed SCCaptureResolutionNominal workaround
* Differences between window, application and display capture
Hyperion performance issue
https://github.com/hyperion-project/hyperion.ng/issues/2039
This issue describes excessive WindowServer utilization when using ScreenCaptureKit.
The reporter observed substantial improvements when switching to an alternative capture backend.
Hyperion implemented optimization
https://github.com/hyperion-project/hyperion.ng/pull/2047
Investigate the performance improvements implemented here, including:
* Persistent ScreenCaptureKit streams
* Direct capture at the required dimensions
* Reduced allocation overhead
* Improved capture lifecycle
* Avoiding unnecessary per-frame enumeration
Do not assume that all Hyperion optimizations apply directly to OBS.
For example, OBS already uses persistent SCStream sessions, so repeatedly creating capture sessions may not be its problem.
Identify which improvements are transferable and which are not.
Official OBS source code
https://github.com/obsproject/obs-studio
https://github.com/obsproject/obs-studio/tree/master/plugins/mac-capture
Inspect the exact source version matching my installed OBS release.
Pay particular attention to:
* mac-sck-video-capture.m
* ScreenCaptureKit source creation
* SCStreamConfiguration
* IOSurface texture acquisition
* OBS source lifecycle callbacks
* GPU rendering and texture binding
* OBS video thread behaviour
* Frame dimension handling
* Source width and height reporting
* Source destruction and stream shutdown
* Legacy macOS capture implementations
OBS official plugin template
https://github.com/obsproject/obs-plugintemplate
OBS developer documentation
https://docs.obsproject.com/
Apple ScreenCaptureKit documentation
https://developer.apple.com/documentation/screencapturekit
https://developer.apple.com/documentation/screencapturekit/capturing-screen-content-in-macos
Investigate the APIs available on my current SDK and macOS version.
Existing third-party plugin
https://github.com/LukeOkk/obs-mac-game-auto-capture
Review this repository strictly for technical comparison.
Do not install or execute its downloadable binaries or installation scripts.
The existing implementation reportedly requests up to 1080p capture directly but transfers frames through OBS's asynchronous video pipeline using CPU-addressable pixel buffers.
Investigate the differences between that approach and OBS's existing IOSurface-backed GPU texture approach.
The objective is to determine whether we can combine direct lower-resolution capture with the more efficient portions of the official OBS implementation.
Additional research
You are encouraged to independently investigate:
* Relevant GitHub issues
* OBS pull requests
* OBS developer discussions
* Apple developer forums
* Apple technical documentation
* WWDC presentations
* Other established open-source capture implementations
* World of Warcraft macOS graphics issues
* Metal presentation behaviour
* Existing ScreenCaptureKit performance workarounds
Prioritize primary sources, actual source code and reproducible technical evidence.
Avoid speculative conclusions based solely on forum comments.
Document your findings in RESEARCH.md.

6. FINAL PRODUCT REQUIREMENTS
The final deliverable must be a standalone, locally compiled ARM64 OBS plugin.
It should be distributed as a macOS .plugin bundle that can be installed into:
~/Library/Application Support/obs-studio/plugins/
The plugin must:
* Work with my existing OBS installation.
* Register a unique capture source.
* Appear in the OBS Add Source menu.
* Be named Mac Game Capture Lite.
* Coexist with the official macOS Screen Capture source.
* Not require permanently modifying OBS itself.
* Be removable without reinstalling OBS.
* Be buildable from source.
* Avoid modifying or replacing official OBS binaries.
* Avoid permanently modifying the game's configuration.
* Preserve my existing OBS scenes, profiles and settings.
Experimental builds of OBS are permitted during development, but they must remain completely separate from my existing installation.
Prefer a standalone experimental plugin from the beginning if this can be accomplished cleanly without compromising the quality of the experiment.
Do not rebuild the entirety of OBS unnecessarily if a smaller, separately compiled capture module can achieve the same result.
The final installation and usage process should be simple:
1. Compile or install our locally built plugin.
2. Restart my normal OBS installation.
3. Add Mac Game Capture Lite as a source.
4. Select World of Warcraft.
5. Configure capture resolution and FPS.
6. Stream or record normally.

7. IMPLEMENTATION REQUIREMENTS
7.1 Direct configurable capture resolution
Provide independently configurable capture dimensions.
Initial options:
* 1280 × 720
* 1920 × 1080
* 2560 × 1440
* Native
* Optional custom resolution
The selected dimensions must be requested directly from the capture API where supported.
Do not merely capture at native resolution and resize the resulting image inside OBS.
Investigate the appropriate use of:
* SCStreamConfiguration.width
* SCStreamConfiguration.height
* SCStreamConfiguration.scalesToFit
* SCStreamConfiguration.captureResolution
* ScreenCaptureKit content filters
* Source rectangles and destination rectangles
* Display scale factors
* Logical points versus physical pixels
Preserve aspect ratio.
Avoid stretching, cropping or blurring unless explicitly requested.
Correctly report the actual captured dimensions to OBS.
Log the requested and actual delivered frame dimensions for diagnostic purposes.
7.2 GPU-native texture handling
Retain or improve the official OBS capture implementation's IOSurface-backed texture pipeline.
Prioritize:
* Zero-copy or minimal-copy frame transfer where technically possible
* IOSurface-backed textures
* Efficient GPU-native texture sharing
* Efficient texture lifetime management
* Avoiding unnecessary CPU readbacks
* Avoiding unnecessary memcpy operations
* Avoiding redundant texture uploads
* Avoiding per-frame texture allocations
* Avoiding unnecessary CPU/GPU synchronization barriers
* Correct handling of asynchronous capture callbacks
Do not replace an efficient GPU texture pipeline with a CPU-based asynchronous video pipeline unless benchmarks demonstrate a clear benefit.
Investigate whether different OBS rendering backends require different texture-handling approaches.
7.3 Independent capture frame rate
Provide configurable capture frame rates.
Initial options:
* 30 FPS
* 60 FPS
Optional:
* 24 FPS
* 90 FPS
* 120 FPS
Use ScreenCaptureKit's minimumFrameInterval appropriately.
Where technically practical, capture frequency should be independent of:
* Gaming FPS
* Display refresh rate
* OBS's global rendering frame rate
Do not acquire more frames than OBS needs unless there is a demonstrated benefit.
Measure the actual delivered capture frame rate.
7.4 Configurable queue depth
Investigate appropriate ScreenCaptureKit frame queue depths.
Compare:
* 3
* 4
* 5
* 8
Use the defaults and supported limits documented by Apple.
Evaluate:
* Capture latency
* GPU memory usage
* Frame availability
* Frame pacing
* Dropped frames
* Gaming performance
Do not assume smaller queue depth is automatically better.
Choose the best-performing stable default based on measurements.
7.5 Capture lifecycle optimization
Implement a robust lifecycle for ScreenCaptureKit sessions.
A capture session should:
* Start when genuinely required.
* Remain persistent while required.
* Stop or suspend when no longer needed.
* Restart safely when needed again.
* Release associated resources correctly.
* Avoid excessive start/stop cycles.
Investigate OBS lifecycle callbacks and account for:
* Current program scene
* Preview visibility
* Studio Mode
* Fullscreen projectors
* Windowed projectors
* Nested scenes
* Multiple instances of the source
* Source activation and deactivation
* Source destruction
Do not suspend a capture simply because it is not visible in the main OBS window if it is still required by streaming, recording or a projector.
When switching to an empty scene with no active capture dependencies, gaming FPS should recover as closely as possible to the uncaptured baseline.
7.6 Game-only capture
The plugin must support selecting a specific application or window.
Primary test application: World of Warcraft Forever.
The game should remain the captured content when I switch to:
* Discord
* A web browser
* Finder
* Other macOS applications
The plugin must never silently fall back to exposing my entire desktop.
If the game window becomes unavailable:
* Safely display black or an explicit unavailable state.
* Optionally retain the last valid frame if configured.
* Attempt to reacquire the game safely.
* Never expose another application's content.
Automatic game detection may be added later if useful, but it is not necessary for the initial proof of concept.
Manual application selection is sufficient.
7.7 Capture resolution modes
Investigate and expose, where available and applicable:
* SCCaptureResolutionAutomatic
* SCCaptureResolutionNominal
* SCCaptureResolutionBest
Determine the actual interaction between these modes and the explicitly requested capture dimensions.
Benchmark performance and image quality independently.
Do not assume Nominal automatically provides 1080p or superior performance.
7.8 Pixel format optimization
Investigate supported capture pixel formats, including:
* BGRA
* NV12 or equivalent bi-planar YUV formats
* Other relevant supported formats
Evaluate:
* GPU texture compatibility
* Color conversion overhead
* Encoder compatibility
* Memory bandwidth
* Color accuracy
* HDR and SDR behaviour
* OBS rendering compatibility
Avoid sacrificing image quality for insignificant performance improvements.
7.9 Audio
Game audio capture is desirable but not required for the initial proof of concept.
If audio is implemented:
* Use supported macOS APIs.
* Avoid duplicate capture sessions where possible.
* Allow audio capture to be disabled.
* Maintain synchronization with video.
* Avoid feedback loops.
* Avoid capturing unrelated application audio unless explicitly requested.
It is acceptable to use OBS's existing audio capture functionality if integrating audio would compromise the performance investigation.

8. DEVELOPMENT PHILOSOPHY
Do not immediately attempt to implement every feature in this document.
The first objective is to prove whether a meaningful improvement in gaming FPS is achievable.
Start with the smallest possible modification to the existing capture pipeline.
Change one major variable at a time.
Preserve a clean control implementation for comparison.
Do not perform speculative optimizations without measurements.
Do not introduce a complicated interface before proving the underlying capture implementation works.
If direct 1080p capture provides no improvement, do not continue adding features blindly.
Instead:
1. Analyze the benchmark results.
2. Investigate actual GPU and WindowServer behaviour.
3. Reconsider the technical hypotheses.
4. Identify the next smallest meaningful experiment.
5. Explain what you intend to change.
6. Produce another testable checkpoint.
You have discretion to adjust the development plan based on evidence, provided you explain the reasoning and preserve the manual approval gates.

9. MANDATORY INCREMENTAL DEVELOPMENT CHECKPOINTS
This project must be developed interactively with me.
DO NOT IMPLEMENT THE ENTIRE PROJECT IN ONE GO.
Every meaningful engineering milestone must produce something that I can actually run and test.
Automated tests and successful compilation are not substitutes for real-world gaming benchmarks.
At every checkpoint, you must:
1. Complete the intended implementation.
2. Compile the relevant executable, experimental build or plugin locally.
3. Resolve compilation errors before presenting it to me.
4. Perform available automated validation.
5. Provide the exact location of the compiled artifact.
6. Explain what changed.
7. Explain what did not change.
8. Explain the technical hypothesis being tested.
9. Provide straightforward installation or launch instructions.
10. Provide precise benchmark instructions.
11. Explain what metrics I should report back.
12. Provide rollback or uninstall instructions.
13. Update the project documentation.
14. Create a suitable Git checkpoint.
15. STOP and wait for my manual testing feedback.
My feedback is a mandatory approval gate.
Do not proceed to subsequent development checkpoints until I have provided feedback or explicitly authorized you to continue.
Checkpoint 0 — Environment and research
Inspect my environment and the relevant official source code.
Document:
* OBS version
* macOS version
* Hardware
* Build tools
* Existing capture architecture
* Proposed implementation strategy
* Security considerations
* Known technical limitations
* Benchmark methodology
Determine whether an isolated standalone experimental plugin is practical immediately or whether a separate modified OBS build is required.
Do not modify my installed OBS application.
Present the research findings and implementation plan before beginning the first experiment.
Wait for my approval.
Checkpoint 1 — Minimal direct 1080p capture proof of concept
Implement only the smallest modification necessary to request 1920 × 1080 frames directly through ScreenCaptureKit.
Preserve:
* Existing OBS texture handling
* Existing capture frame rate
* Existing pixel format
* Existing queue depth
* Existing general capture lifecycle
Do not introduce unrelated optimizations.
Verify through logs that the requested and actual delivered capture dimensions are 1920 × 1080.
Provide a runnable experimental build or plugin.
I will compare:
* No capture
* Standard OBS modern capture
* Deprecated OBS Display Capture
* Experimental direct 1080p capture
My primary measurement will be gaming FPS while OBS is not encoding.
Stop and wait for my feedback.
Checkpoint 2 — Capture resolution investigation
If Checkpoint 1 provides useful results, introduce selectable capture dimensions.
Compare:
* 720p
* 1080p
* 1440p
* Native resolution
Investigate Automatic, Nominal and Best capture resolution modes separately.
Keep other implementation variables unchanged.
Determine whether gaming performance scales with actual delivered capture dimensions.
Stop and wait for my feedback.
Checkpoint 3 — GPU texture and frame transfer optimization
Investigate the existing texture pipeline.
Identify measurable inefficiencies.
Potential experiments:
* IOSurface lifetime optimization
* Reduced texture recreation
* Avoiding CPU memory access
* Reduced frame copying
* Improved synchronization
* Pixel format changes
Only implement one meaningful optimization per experiment.
Each substantial change must have its own testable checkpoint.
Preserve a working previous implementation for comparison.
Stop and wait for feedback after each significant change.
Checkpoint 4 — Capture frequency and buffering
Introduce configurable capture FPS and queue depth.
Benchmark these independently.
Evaluate:
* Gaming FPS
* Capture latency
* Frame pacing
* Frame drops
* Memory usage
Do not introduce multiple unrelated changes simultaneously.
Stop and wait for my feedback.
Checkpoint 5 — Capture lifecycle optimization
Implement and validate source suspension and resumption.
Test:
* Active game capture
* Switching to an empty scene
* Returning to game capture
* Hiding the source
* Studio Mode
* Projectors
* Source removal
* Game relaunch
* OBS restart
Verify that capture overhead is removed or reduced when no consumers require the source.
Stop and wait for my feedback.
Checkpoint 6 — Standalone plugin packaging
Package the best-performing implementation as a standalone ARM64 OBS plugin.
The plugin must:
* Register a unique source identifier.
* Coexist with the official capture source.
* Support application and window selection.
* Provide the validated performance settings.
* Include installation and removal procedures.
* Avoid overwriting official OBS components.
If development has already been performed through a standalone plugin, finalize its packaging and compatibility instead.
Provide the compiled .plugin bundle.
Stop and wait for my feedback.
Checkpoint 7 — Real-world streaming validation
Validate the finished plugin under actual usage.
Test:
* 1080p60 streaming
* 1080p60 recording
* Simultaneous streaming and recording
* Apple VideoToolbox hardware encoding
* Long gaming sessions
* Cmd-Tab behaviour
* Game-only capture
* Audio synchronization
* Image quality
* Scene switching
* Game relaunch
* OBS restart
* Capture stability
* Memory usage over time
Document remaining limitations.
Do not claim production readiness until the relevant functionality has been validated.

10. BENCHMARK METHODOLOGY
All comparisons must be as controlled as reasonably possible.
Maintain consistent:
* WoW location
* Camera position
* Character position
* Graphics settings
* Internal render scale
* Monitor resolution
* Monitor refresh rate
* Background applications
* OBS scene configuration
* Power conditions
Allow the game and system to stabilize before collecting measurements.
Repeat important benchmarks where practical.
Avoid comparing instantaneous FPS values from substantially different gameplay conditions.
Primary metrics
* Average gaming FPS
* 1% low FPS, where measurable
* Frame time
* GPU frame time
* GPU utilization
* GPU power consumption
* GPU active residency
* GPU frequency
* WindowServer CPU usage
* OBS CPU usage
* Memory usage
* Capture frame rate
* Actual delivered frame dimensions
* OBS rendering lag
* OBS encoding lag during encoding tests
* Capture latency
* Image quality
* Metal presentation mode
Available diagnostic tools
Investigate and use as appropriate:
* Activity Monitor
* Metal Performance HUD
* Xcode Instruments
* Metal System Trace
* Time Profiler
* System Trace
* powermetrics
* OBS log files
* OBS Stats
* ScreenCaptureKit frame metadata
* Relevant macOS profiling tools
Do not request elevated privileges unnecessarily.
Explain commands that require elevated privileges before executing them.
Benchmark history
Maintain BENCHMARKS.md throughout development.
Include a table containing:
* Checkpoint
* Git commit
* Capture backend
* Requested dimensions
* Actual dimensions
* Capture FPS
* Queue depth
* Pixel format
* Gaming FPS
* WindowServer usage
* GPU usage
* Image quality notes
* Stability notes
* Test conditions
* Conclusions
Distinguish clearly between:
* Historical results supplied by me
* Results measured directly by you
* Results manually measured by me
* Expected outcomes
* Untested hypotheses
Never fabricate benchmark results.

11. PERFORMANCE TARGETS
Existing baseline:
Approximately 103 FPS without capture.
Existing modern ScreenCaptureKit result:
Approximately 83 FPS.
Existing deprecated Display Capture result:
Approximately 91 FPS.
Initial performance targets:
* Minimum meaningful objective: outperform deprecated Display Capture while maintaining comparable capture quality.
* Preferred objective: at least 95 FPS while capturing at 1080p60.
* Stretch objective: approach 100–103 FPS.
These are engineering objectives, not guaranteed results.
Do not manipulate benchmarks to achieve the targets.
If the underlying macOS capture framework makes these targets unattainable, document the measured limitations honestly.
Prioritize:
1. Gaming performance
2. Capture stability
3. Image quality
4. Security
5. Compatibility
6. Simplicity
7. Additional functionality
A small, measurable improvement is preferable to a complicated, unproven implementation.

12. SECURITY REQUIREMENTS
Security is extremely important.
The plugin will execute inside OBS, which may have access to screen content, audio and streaming configuration.
Therefore:
* Use official, reputable dependencies.
* Prefer the official OBS source code and Apple APIs.
* Review third-party source code before incorporating anything.
* Respect all relevant open-source licenses.
* Do not execute unknown third-party binaries.
* Do not install untrusted OBS plugins.
* Do not use opaque precompiled dependencies unnecessarily.
* Do not disable SIP.
* Do not disable Gatekeeper.
* Do not weaken macOS security protections.
* Do not silently remove quarantine attributes.
* Do not bypass code-signing requirements.
* Do not inject code into World of Warcraft.
* Do not modify the game client.
* Do not bypass anti-cheat protections.
* Do not hook into the game using unsupported process injection.
* Do not request Full Disk Access unless demonstrably necessary and explicitly approved.
* Do not request unnecessary accessibility permissions.
* Do not add telemetry.
* Do not add analytics.
* Do not add unnecessary networking functionality.
* Do not collect credentials.
* Do not access unrelated personal files.
* Do not expose my desktop through automatic capture fallback.
* Do not alter unrelated system settings.
* Do not overwrite my existing OBS installation or configuration.
All builds must be locally reproducible.
Provide documented build instructions and, where practical, artifact checksums.
Use appropriate local code signing and explain its limitations.
If a security-related obstacle prevents the plugin from loading, explain the issue and propose a safe solution rather than bypassing protections automatically.

13. GIT AND VERSION CONTROL
Use Git throughout the entire project.
You have discretion to decide when changes are suitable for committing and pushing.
Do not wait for me to explicitly request a commit every time.
Repository management
If an existing Git repository is available:
* Inspect its current status.
* Identify its intended remote.
* Respect existing work.
* Preserve unrelated changes.
* Avoid overwriting user-authored files.
If no repository exists, initialize one for this project.
If no authorized remote is configured, ask me to provide or authorize one before attempting to push.
Never publish the repository publicly without my approval.
Commit strategy
Create commits when:
* A meaningful implementation is completed.
* A build successfully compiles.
* A testable checkpoint is ready.
* A bug is fixed.
* A performance optimization is validated.
* Documentation is meaningfully updated.
* A previous implementation needs to be preserved before an experiment.
Use clear, descriptive commit messages.
Example:
* feat: add initial ScreenCaptureKit capture source
* perf: request 1080p frames directly from capture API
* perf: retain IOSurface-backed texture pipeline
* fix: suspend capture when source is inactive
* fix: preserve game-only capture during application switching
* test: document direct capture benchmark results
* build: package standalone arm64 OBS plugin
* docs: add installation and rollback instructions
Avoid meaningless commits or commits containing unrelated changes.
Branch strategy
Use a stable main branch where appropriate.
Create experimental branches for significant or potentially regressive performance investigations.
Suggested branch names:
* experiment/direct-1080p-capture
* experiment/capture-resolution-modes
* experiment/queue-depth
* experiment/pixel-formats
* experiment/capture-lifecycle
The exact branch structure is at your discretion.
Preserve known-good implementations.
Do not merge an unsuccessful experiment into the stable implementation merely because it compiles.
Push strategy
Commit and push whenever you deem it technically suitable.
Suitable moments include:
* A stable checkpoint is ready for manual testing.
* A meaningful implementation milestone is reached.
* A validated fix is completed.
* A useful experimental branch should be preserved remotely.
* Documentation or benchmark results have been updated.
* A release candidate is prepared.
Before pushing:
1. Inspect the changes.
2. Verify the intended branch and remote.
3. Run relevant available checks.
4. Ensure no credentials or private information are included.
5. Ensure no unnecessary large artifacts are included.
6. Confirm the commit is logically coherent.
You may push experimental branches before performance validation if they are clearly identified as experimental.
Do not represent unvalidated experimental changes as stable releases.
Do not force-push, rewrite shared history or delete remote branches without my explicit approval.
Routine commits and pushes to the authorized project repository are permitted without repeatedly asking for confirmation.
However, this permission does not override the manual testing approval gates between development checkpoints.
Checkpoint tags
Create useful Git tags for testable milestones.
Examples:
* checkpoint-01-direct-1080p
* checkpoint-02-resolution-controls
* checkpoint-03-texture-optimization
* checkpoint-04-buffering
* checkpoint-05-lifecycle
* checkpoint-06-plugin-package
* v0.1.0-alpha
* v0.2.0-beta
Use a sensible versioning scheme.
Maintain a clear relationship between:
* Source code
* Git commit
* Build artifact
* Benchmark results
I must be able to return to a previous working version at any time.
Git hygiene
Create an appropriate .gitignore.
Exclude:
* Build directories
* Temporary files
* Downloaded dependency caches
* Personal configuration files
* OBS profiles and scene collections
* Authentication tokens
* Stream keys
* Credentials
* Private logs containing sensitive information
* Unnecessary compiled binaries
* Machine-specific absolute paths
Compiled release artifacts may be distributed separately through appropriate private repository release mechanisms if authorized.
Never commit or push secrets.

14. PROJECT STRUCTURE AND DOCUMENTATION
Maintain a clean, understandable repository structure.
Suggested structure:
* src/
* include/
* data/
* scripts/
* tests/
* docs/
* README.md
* AGENTS.md
* RESEARCH.md
* ARCHITECTURE.md
* BENCHMARKS.md
* CHANGELOG.md
* DEVELOPMENT.md
* LICENSE
* CMakeLists.txt
* .gitignore
Adjust this structure if the official OBS plugin template provides a more suitable layout.
README.md
Document:
* Project purpose
* Supported OBS versions
* Supported macOS versions
* Supported architectures
* Build instructions
* Installation instructions
* Uninstall instructions
* Basic usage
* Known limitations
AGENTS.md
Persist the important development rules from this master prompt so that future coding-agent sessions understand:
* Project objectives
* Security constraints
* Performance investigation methodology
* Manual approval gates
* Git workflow
* Previously tested approaches
* Requirements for preserving existing OBS functionality
RESEARCH.md
Document technical findings and source references.
ARCHITECTURE.md
Explain the capture pipeline, frame transfer, texture handling and source lifecycle.
Include relevant architectural comparisons with standard OBS.
BENCHMARKS.md
Maintain the complete performance investigation history.
CHANGELOG.md
Record meaningful implementation changes.
DEVELOPMENT.md
Maintain the current development state, including:
* Completed checkpoints
* Current checkpoint
* Current hypotheses
* Failed experiments
* Pending experiments
* Outstanding bugs
* Latest stable commit
* Next intended action
This file should make it possible to resume development in a new coding-agent session without losing context.

15. USER INTERACTION REQUIREMENTS
I want to participate in the development process through manual testing.
Do not treat me as someone who only wants a finished binary at the end.
I want to understand whether each optimization works before moving on.
When presenting a checkpoint, use the following format:
Checkpoint status
State which checkpoint has been completed.
What changed
Explain the changes in plain language.
Technical explanation
Explain why the changes may affect gaming performance.
Build status
Report whether compilation and automated validation succeeded.
Artifact location
Provide the exact filesystem path to the compiled plugin, executable or experimental OBS build.
How to test
Provide clear instructions that I can follow without guessing.
Avoid unnecessary Terminal commands when a simple OBS operation is sufficient.
What to report
Provide a short template for the results you need.
Example:
* FPS without capture:
* FPS with standard OBS capture:
* FPS with experimental capture:
* Actual capture resolution:
* WindowServer CPU usage:
* GPU usage:
* Metal presentation mode:
* Recording quality:
* Stuttering or dropped frames:
* Additional observations:
Request only the metrics relevant to the specific experiment.
Rollback
Explain how to restore the previous working version.
Git status
Report:
* Branch
* Commit hash
* Checkpoint tag, if applicable
* Whether changes were pushed
* Whether any working changes remain uncommitted
Next step
Explain what you expect to investigate next, depending on my results.
Then stop.
Do not continue development until I have provided the required feedback or explicitly approved proceeding.

16. FINAL PLUGIN USER INTERFACE
Only after the underlying performance improvements have been demonstrated, create a simple OBS source properties interface.
The interface should ideally include:
* Application or window selection
* Capture resolution
* Capture FPS
* Capture resolution mode
* Queue depth
* Pixel format, if relevant
* Capture game audio
* Suspend capture when unused
* Cursor capture
* Diagnostic logging
Provide sensible defaults based on actual benchmark results.
Advanced performance controls can be grouped separately.
Do not overwhelm the user with experimental options that have no measurable benefit.
Do not hardcode a setting as optimal without validation.
The plugin should be straightforward enough to use as a replacement for OBS's standard macOS Screen Capture source.

17. FAILURE HANDLING
If an experiment fails:
* Preserve the last working implementation.
* Record the failed experiment.
* Explain what was tested.
* Explain what the results do and do not establish.
* Revert the change if appropriate.
* Investigate alternative explanations.
* Propose the next meaningful experiment.
If direct 1080p acquisition fails to improve gaming FPS, investigate:
* WindowServer compositing overhead
* Metal presentation eligibility
* GPU scheduling
* Capture-related synchronization
* Surface ownership and lifetime
* Capture pixel formats
* Existing OBS texture handling
* Supported alternative macOS capture APIs
* Differences between legacy and modern capture
* Game-specific presentation behaviour
Do not spend the entire project optimizing a hypothesis that measurements have disproven.
If available public macOS APIs impose unavoidable limitations, report those limitations honestly.
Do not introduce unsafe graphics injection or unsupported security workarounds merely to achieve a performance target.

18. DEFINITION OF SUCCESS
The project is successful if we produce a secure, usable, standalone OBS capture plugin that:
* Works natively on Apple Silicon.
* Captures World of Warcraft at 1080p60.
* Allows the game to retain its preferred resolution and refresh rate.
* Preserves game-only capture during application switching.
* Maintains good visual quality.
* Does not unnecessarily capture full-resolution frames.
* Minimizes unnecessary GPU and memory processing.
* Releases capture resources when no longer needed.
* Improves gaming performance relative to standard OBS ScreenCaptureKit, if technically achievable.
* Integrates with OBS's normal streaming and recording workflows.
* Does not require modifying the installed OBS application.
* Can be built locally from understandable source code.
* Can be installed and removed easily.
* Includes reproducible benchmark results.
* Includes complete documentation.
* Has a clean Git development history.
The ideal result is that I can open OBS, add Mac Game Capture Lite, select World of Warcraft, configure 1080p60 capture and stream normally with substantially less gaming FPS loss.

19. FINAL WORKING INSTRUCTIONS
You are expected to take initiative.
Research independently.
Read actual source code.
Make technically justified decisions.
Use available development and profiling tools.
Resolve build errors.
Maintain clean code.
Commit and push when appropriate.
Preserve working versions.
Keep documentation current.
Do not repeatedly ask for permission for ordinary engineering tasks within the approved scope.
Do not ask questions that can be answered by inspecting the environment or repository.
However:
* Respect security boundaries.
* Preserve my existing software and configuration.
* Do not fabricate results.
* Do not claim untested optimizations work.
* Do not proceed past mandatory manual testing checkpoints without my feedback.
* Do not overengineer the initial implementation.
* Do not prioritize feature development over performance.
Your responsibility is to investigate and solve the underlying performance problem, not simply produce another conventional capture plugin.
Begin with Checkpoint 0.
Inspect the environment, investigate the relevant official source code, establish the repository and development documentation, and formulate the smallest practical proof-of-concept experiment.
Once Checkpoint 0 is complete, present your findings and stop for my approval.
Performance first. Evidence before assumptions. Security throughout. Incremental development. Test every meaningful change.
 Save this complete master prompt as MASTER_PROMPT.md in the repository root.
Create a concise AGENTS.md containing the essential persistent project rules, security requirements, mandatory manual testing checkpoints, Git workflow and development methodology. Reference MASTER_PROMPT.md for the full project requirements.
Keep DEVELOPMENT.md updated so that a new coding-agent session can resume development without relying on previous chat history.
Commit and push these files when appropriate.

---

# Mandatory installation and system modification audit trail

Maintain a file named INSTALLATION_LOG.md in the repository root throughout the entire development process.

I want complete transparency regarding everything installed, downloaded, executed or modified on my Mac as part of this project.

## Record all installations and downloads

Document every:

- Homebrew package and cask
- Development tool
- Compiler and SDK
- Library and dependency
- Python package
- Git repository clone
- External binary
- Downloaded script
- OBS plugin
- System framework or extension
- Build dependency, including transitive dependencies where identifiable

For each item, record:

- Name
- Version
- Installation date and time
- Official source or download URL
- Exact installation command
- Installation location
- Reason it is required
- Whether it is a direct or transitive dependency
- Whether it was already installed before this project
- Whether it requires administrator privileges
- Security verification performed
- License, where applicable
- Uninstallation instructions
- Whether it is still required

## Record system modifications

Document all changes made outside the project repository, including:

- Environment variables
- Shell configuration files
- PATH modifications
- macOS settings
- Application permissions
- OBS configuration changes
- Files created or modified
- Symbolic links
- Code signing operations
- Background processes
- Launch agents and daemons
- Temporary build directories
- Dependency caches

Record the previous state where possible and provide instructions to reverse each change.

## Approval requirements

You may install necessary, reputable development dependencies using standard package managers without repeatedly requesting permission, provided they are documented.

However, obtain my explicit approval before:

- Executing commands requiring sudo.
- Installing system extensions or privileged services.
- Executing downloaded third-party scripts.
- Installing software from unverified sources.
- Granting additional macOS permissions.
- Modifying system-wide configuration.
- Installing persistent background services.
- Changing security-related settings.
- Overwriting existing applications or user files.

Never disable or weaken macOS security protections.

Prefer minimal, project-local dependencies over unnecessary system-wide installations.

## Audit log maintenance

Update INSTALLATION_LOG.md immediately after each installation, download or system modification.

Record failed installation attempts, upgrades, removals and any residual files as well.

Never remove historical entries simply because a dependency is no longer needed. Mark its current status instead.

At every development checkpoint, summarize:

- Newly installed software
- Newly downloaded dependencies
- System changes
- Newly requested permissions
- Background processes introduced
- Dependencies no longer required

If nothing was installed or modified outside the repository, explicitly state that.

Maintain a cleanup section containing the commands necessary to remove project-specific software, dependencies, caches, plugins and configuration changes safely.

Never remove software that existed before this project or is used by other applications without my explicit approval.

Commit and push INSTALLATION_LOG.md alongside other project documentation whenever appropriate, after checking that it contains no credentials, secrets or sensitive personal information.

The objective is to ensure that I can audit everything introduced to my Mac during development and completely reverse project-specific changes if I decide to abandon the project.