# Installation and system modification audit

Audit is cumulative. Add a dated entry immediately after every installation, download, or system modification. Do not delete historical rows; mark status and cleanup state. Do not record secrets, account tokens, serial numbers, hardware UUIDs, or private logs. When original installation details are unavailable, record that fact rather than guessing.

## Initial audit (2026-12-07 21:54 +0100)

### Existing software and tools observed

| Name / version | Location | Source / exact original install command | Reason / dependency class | Present before this project? | Admin required | Verification / license | Cleanup / current status |
|---|---|---|---|---|---|---|---|
| macOS 27.2.1 (build 26B131) | Host OS | Apple system update; original date/command unknown | Host runtime; not a project dependency | Yes, at initial audit | Original update may require admin; no project action | `sw_vers`, `system_profiler`; Apple software terms | Do not remove/downgrade; still host OS |
| Apple Command Line Tools; Apple Clang 21.0.0; Swift 6.4.2; macOS SDK 27.2 | `/Library/Developer/CommandLineTools`; SDK path from `xcrun --show-sdk-path` | Original installation date/command unknown | Compiler, Swift, SDK; pre-existing development tools | Yes, at initial audit | Original install may have required admin; no project action | `xcode-select -p`, `clang --version`, `swift --version`, `xcrun --sdk macosx --show-sdk-version`; Apple license | Do not uninstall; shared system toolchain |
| Full Xcode | Not installed/selected | `xcodebuild -version` fails because active developer directory is Command Line Tools; no install attempted | Not currently required for source inspection; template recommends Xcode for its full workflow | No | Not applicable | Observed unavailable; not downloaded | No cleanup |
| Homebrew 7.0.20 | `/opt/homebrew/bin/brew` | Original install date/command unknown | Existing package manager; no packages installed by this project | Yes, at initial audit | Original install may have required admin; no project action | `brew --version`; Homebrew BSD-2-Clause license | Do not uninstall; shared package manager |
| CMake, Ninja, pkg-config | Not found / not installed in the checked command path; Homebrew query returned no versions | No install command | Potential future build tools; **not installed by this project** | Absent at initial audit | Unknown until chosen package manager action | `command -v`, `brew list --versions cmake ninja pkg-config` | None to remove; status remains absent |
| OBS Studio 33.0.2 (arm64), bundle build 44751735020 | `/Applications/OBS.app` | Existing user installation; original date/command unknown | Target host application, pre-existing | Yes, at initial audit | Existing installation may have required admin; no project action | `Info.plist`, `file`, `otool`, local OBS log; OBS Studio source is GPL-2.0 | Do not overwrite or uninstall; still required target app |
| Official OBS `mac-capture.plugin` 33.0.2 (arm64) | Inside `/Applications/OBS.app/Contents/PlugIns/` | Shipped in the existing OBS app; no project install | Capture control/reference; pre-existing | Yes, at initial audit | No project action | Bundle metadata, `file`, `codesign`; OBS source GPL-2.0 | Leave untouched; control remains required |
| Existing repository checkout | Current repository working directory; remote `origin` is GitHub | Checkout predates this session; no `git clone` run by this project session | Project source repository; pre-existing | Yes, at initial audit | No | `git status`, `git remote -v`; repository currently MIT-licensed | Keep; no cleanup |

`system_profiler` also observed the host's built-in Apple M6 GPU and connected displays; hardware is not an installed dependency. No serial number, machine name, user name, or unique device identifiers are retained here.

### Remote research retrievals

Read-only text retrievals were performed through the research reader on 2026-12-07 for public OBS, Apple, Hyperion, plugin-template, and third-party source/documentation pages listed in `RESEARCH.md`, plus the user-provided OBS log URL. These were not saved as local dependency files, not executed, and not installed. No third-party binary or script was downloaded or run.

### Changes made outside the repository

**None in this checkpoint.** All local inspection commands were read-only. No software/packages, source repositories, plugin, framework, or dependency was installed; no local download was saved; no `sudo` or privileged command was executed; no macOS setting or permission was changed; no OBS or game config was changed; no environment/PATH/shell file, system file, symlink, code signature, service/launch agent, temporary build directory, or dependency cache was created or modified. No background process was intentionally started. The existing OBS log states Screen Capture permission was already granted; this project did not request or grant it.

## Future change-entry template

Add a new dated section before/after each installation or system change, including failed attempts:

- Name and exact version:
- Date/time and timezone:
- Official source / URL:
- Exact command or UI operation:
- Install/download location:
- Why required; direct/transitive:
- Present before this project (yes/no/unknown):
- Admin/privileged access required (yes/no/unknown):
- Security verification and license:
- Previous state and affected outside-repo files/settings:
- Cleanup/reversal command and residual files:
- Still required (yes/no):

## Cleanup

At this checkpoint there is no project-installed software, dependency, downloaded source archive, plugin, persistent process/service, modified permission, or system configuration to remove. Do not uninstall pre-existing Homebrew, Command Line Tools, OBS, or official plugins. Future entries must include safe reverse steps. Only uninstall dependencies positively identified as installed solely for this project and not used elsewhere; otherwise ask before removal. A locally installed user plugin, if created at a future approved checkpoint, must be removed only from its documented project-specific plugin path, with OBS quit first; do not touch the official OBS bundle or user scenes/settings.
