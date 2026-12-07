# Mac Game Capture Lite

A performance-focused native macOS capture-source experiment for OBS Studio on Apple Silicon. The target is direct ScreenCaptureKit capture of a selected game window at OBS output dimensions, while preserving OBS's IOSurface-backed texture path. Improvements are hypotheses until real gameplay benchmarks confirm them.

## Status

Checkpoint 0 research is complete. **No plugin has been built or installed.** Checkpoint 1 implementation is gated on user approval. The existing OBS installation and configuration have not been modified.

## Current target environment

The inspected host has OBS Studio 33.0.2 arm64 on macOS 27.2.1, Apple M6, and the Command Line Tools SDK 27.2. Compatibility is not yet demonstrated; this is the current development target, not a release support claim. Full Xcode and CMake/Ninja are not installed. See [`RESEARCH.md`](RESEARCH.md) for verified environment/source findings and [`INSTALLATION_LOG.md`](INSTALLATION_LOG.md) for the install audit.

## Intended first experiment

A unique standalone OBS module that lets the user explicitly select a game window and requests 1920×1080 output directly from ScreenCaptureKit. It will not silently use desktop capture. The first experiment will preserve the official capture format, queue depth, frame interval, and IOSurface texture handling. No plugin or installation instructions are available until it is built and validated.

## Documentation

- [`MASTER_PROMPT.md`](MASTER_PROMPT.md) — complete requirements and checkpoints
- [`AGENTS.md`](AGENTS.md) — persistent engineering/security/manual-gate rules
- [`RESEARCH.md`](RESEARCH.md) — source evidence and Checkpoint 0 findings
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — reference capture pipeline/lifecycle
- [`BENCHMARKS.md`](BENCHMARKS.md) — provenance-labeled baseline and future measurements
- [`DEVELOPMENT.md`](DEVELOPMENT.md) — resumable project state
- [`INSTALLATION_LOG.md`](INSTALLATION_LOG.md) — software/system-change audit
- [`CHANGELOG.md`](CHANGELOG.md) — project milestones

## Build / install / compatibility

Not yet implemented. Do not install an experimental plugin or modify OBS based on this documentation. The planned module must be built and tested against the installed OBS release before usage instructions or supported-version claims are made.
