# Benchmark history

No benchmark has been run by the agent. All FPS values below are **historical results supplied by the user**, approximate and reported from approximately similar gameplay conditions. Configuration details not stated by the user remain unknown; they must not be inferred. No results are attributed to a Git commit or build artifact.

| Checkpoint | Git commit | Capture backend | Requested dimensions | Actual dimensions | Capture FPS | Queue depth | Pixel format | Gaming FPS | WindowServer usage | GPU usage | Image quality notes | Stability notes | Test conditions | Conclusions |
|---|---|---|---|---|---|---|---|---:|---|---|---|---|---|---|
| Historical baseline (user-supplied) | Not supplied | No OBS capture source; OBS closed | N/A | N/A | N/A | N/A | N/A | ~103 | Not reported | Not reported | N/A | Not reported | Approx. same gameplay environment; precise runs/conditions unknown | User-reported uncaptured reference only |
| Historical baseline (user-supplied) | Not supplied | OBS open, all capture sources removed | N/A | N/A | N/A | N/A | N/A | ~103 | Not reported | Not reported | N/A | Not reported | Same broad environment, details unknown | User reports OBS alone did not lower FPS materially |
| Historical scene test (user-supplied) | Not supplied | Modern macOS Screen Capture source retained in another scene; empty scene selected | Unknown | Unknown | Unknown | Unknown | Unknown | ~88 | Not reported | Not reported | Not reported | Not reported | Capture source exists in another scene; OBS not encoding for the primary test | Retained source may continue imposing cost; mechanism not established |
| Historical active capture (user-supplied) | Not supplied | OBS modern macOS Screen Capture / ScreenCaptureKit | Unknown; OBS output reportedly 1080p in environment | Unknown | Unknown | Unknown | Unknown | ~83 | Not reported | Not reported | Not reported | Not reported | Approx. same gameplay; no active encoding for primary measurement | About 20 FPS below user-supplied baseline; not proof of resolution as cause |
| Historical active capture (user-supplied) | Not supplied | Apple native screen recorder | Unknown | Unknown | Unknown | Unknown | Unknown | ~84 | Not reported | Not reported | Not reported | Not reported | Approx. same gameplay | Capture-related cost may not be OBS-only; capture dimensions/config unknown |
| Historical active capture (user-supplied) | Not supplied | OBS deprecated Display Capture | Unknown | Unknown | Unknown | Unknown | Unknown | ~91 | Not reported | Not reported | Not reported | Not reported | Approx. same gameplay | User-reported fallback comparison; implementation/config details unknown |
| Checkpoint 0 inventory | Initial repo baseline `d8d61ed` (not a benchmark build) | No new experiment | N/A | N/A | N/A | N/A | N/A | Not measured | Not measured | Not measured | Not assessed | Not assessed | Read-only environment/source research | No gaming benchmark or code build performed |

## Required fields for each future measured run

Use a separate row for each configuration, with provenance (`user-measured` or `agent-measured`), date, OBS version, Git commit/tag, installed artifact/checksum if applicable, source/backend, requested/actual capture dimensions, frame rate, queue, capture/input pixel format, average FPS and preferably 1% lows/frame times, WindowServer and GPU readings, image quality, dropped/stutter behavior, and controlled test conditions. Use `Unknown`/`Not reported`; never fill gaps with expected values. Note whether OBS is encoding and which scene/source visibility state was used.

| Checkpoint | Git commit | Capture backend | Requested dimensions | Actual dimensions | Capture FPS | Queue depth | Pixel format | Gaming FPS | WindowServer usage | GPU usage | Image quality notes | Stability notes | Test conditions | Conclusions |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Template — not a result | | | | | | | | | | | | | | |
