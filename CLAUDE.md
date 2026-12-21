# CLAUDE.md

## Project

OBS Studio plugin (C++, libobs, Qt6 Svg) adding an **SVG** video source. This is a fork (`origin`: psygo/svg-source) of `upstream` (FiniteSingularity/svg-source). Source lives in `src/svg-source.cpp` (OBS source, properties) and `src/svg-utils.cpp` (SVG to texture); user-facing strings in `data/locale/en-US.ini`.

## Upstream PRs

+ Every feature or fix is its own branch cut from `main` and proposed upstream as its own PR, so branches must not depend on each other.
+ Keep each PR minimal and in the upstream's style (tabs, clang-format via `.clang-format`). No drive-by refactors.
+ `CLAUDE.md` is untracked on purpose (ignored by `.gitignore`): it never goes into a PR. Don't whitelist it.

## Documentation

+ User-facing options are documented in `README.md` under Usage: update it in the same PR as the option change.
+ Don't hard-wrap Markdown: one paragraph or list item per line.

## Versioning

+ The version lives in two places that must match: `buildspec.json` and `data/manifest.json` (OBS's plugin manager reads the latter). Don't bump it inside feature PRs; that is the maintainer's call.

## Build (macOS)

+ `cmake --preset macos -DPLUGIN_BUILD_NUMBER=1` (the build number is required outside CI)
+ `cmake --build build_macos --config RelWithDebInfo` (warnings are errors)
+ Known: with the macOS 27 SDK the link step fails with `framework 'AGL' not found`, because the 2023 prebuilt Qt in `buildspec.json` still references AGL. Compilation of every source file still works, so use it as a compile check.
+ Install (when it links): copy the `.plugin` from `build_macos/RelWithDebInfo/` into `~/Library/Application Support/obs-studio/plugins/`, quitting OBS first.

## Git

+ Commit messages: imperative subject line, wrapped at 72 columns, ending with the Co-Authored-By attribution line. Commit locally as work is completed.
+ Ask before pushing a branch or opening a PR: both are visible to others. The upstream repo is not ours; PRs against it are opened only when the user says so.
+ Never commit `build_macos/` or `cmake/.CMakeBuildNumber` (already ignored).
