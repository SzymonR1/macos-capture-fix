# Agent rules — Mac Game Capture Lite

Full product and checkpoint requirements: [`MASTER_PROMPT.md`](MASTER_PROMPT.md). System-install audit: [`INSTALLATION_LOG.md`](INSTALLATION_LOG.md).

## Objective and evidence
- Reduce measurable Apple Silicon game-performance loss from OBS capture, with secure ScreenCaptureKit and an independently installable ARM64 OBS source.
- Read the installed OBS-matching source and Apple SDK before changing code. Use measured evidence; never infer that smaller frames guarantee proportionally lower WindowServer/GPU work.
- Change one major variable per experiment. Preserve the known-good OBS path as the control. Never fabricate capture dimensions, FPS, performance, or image quality.
- User-supplied historical FPS/results are not measurements by the agent. Keep that provenance explicit in `BENCHMARKS.md`.

## Approval gates
- Work checkpoint 0 research/docs first; present the plan and stop for user approval before implementing checkpoint 1.
- At every subsequent manual checkpoint, deliver a compiled runnable artifact, exact path, checks, controlled test steps, requested metrics, rollback, docs, and Git checkpoint; then stop. Never advance until manual feedback or explicit authorization.
- Automated success is not a substitute for the user's gaming benchmark. Do not make later resolution, transfer, queue, lifecycle, UI, or packaging changes early.

## Capture and security
- The game-only source must use an explicit application/window filter and must never fall back to desktop/display capture. Unavailable target means black/unavailable, not unrelated content.
- Prefer official OBS/Apple APIs and the IOSurface-backed OBS texture route. Do not replace it with CPU-addressable frame output without measurement.
- No game injection/modification, anti-cheat bypass, telemetry, unrelated file/network access, unnecessary permissions, quarantine removal, Gatekeeper/SIP weakening, or security bypass. Do not overwrite installed OBS, OBS config, scenes, profiles, or game settings.
- Do not install/run third-party binaries or scripts. Review source/license before reuse. Keep builds reproducible and document local signing limitations.
- Obtain explicit approval before sudo, privileged components, new macOS permissions, system configuration/security changes, persistent services, unverified software, or overwriting existing files/apps. Standard reputable package-manager dependencies are allowed only with immediate audit-log entries.
- Update `INSTALLATION_LOG.md` immediately after any download/install/system modification. Record pre-existing software and explicitly state when a checkpoint made no outside-repo changes.

## Git and documentation
- Preserve unrelated work. Use the `commit` namespace (`d = await commit.draft(); await d.commit(...)`) for commits; never `git add`/`git commit`. Do not push to a public remote without explicit approval. Never force-push or rewrite shared history.
- Keep `MASTER_PROMPT.md`, `RESEARCH.md`, `ARCHITECTURE.md`, `BENCHMARKS.md`, `DEVELOPMENT.md`, `CHANGELOG.md`, README, and installation audit current as relevant. Ignore build outputs, caches, private logs/config, OBS profiles/scenes, keys, and credentials.
- Match checks to changed behavior, run them after the last edit, and report only checks actually run. No full-suite checks unless nothing narrower covers the change.
