# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.1.6] - 2026-12-21

### Added

- The final cleanup step now also deletes the temp files and release-only caches the agent created: notes files, `npm pack` tarballs, logs, live-check recordings, separate build directories, throwaway clones. `node_modules`, `target`, shared caches and files it is not sure it made are kept, and it never runs `git clean`.

### Changed

- The skill is done only once its leftover files and worktrees are removed, and the report lists what it removed.

## [0.1.5] - 2026-12-08

### Changed

- Live check: UI changes (layout, animation, motion, transitions) now go to Gemini through the Antigravity CLI (`agy`) when it is installed. Gemini records each interaction and watches the video, so motion and timing are checked, not only still frames. It uses `gemini-4-hydrogen-high`, or `gemini-4-hydrogen-xhigh` for motion-heavy changes. Without `agy`, a fresh subagent runs the check as before.
- The live check skips UI lines when the project's own instructions forbid visual checks, and lists them as not verified.

## [0.1.4] - 2026-12-08

### Added

- Live check before the tag: for user-visible changes, a fresh checker runs the built app and tries each one. Failures are fixed first; anything not exercised is listed as "Not verified" before the confirmation and in the report.
- Close the issues step: after the release is published, each issue it fixes is closed with a link to the release.
- Preflight and the pre-commit check now require a clean compile and type-check, not only passing tests.

### Changed

- The skill states when it is done (release public with every asset, marked latest, registry updated, issues closed) and does not end its turn before that. The GitHub release step confirms the assets and the latest flag.

## [0.1.3] - 2026-11-12

### Added

- Worktree cleanup step: after the release, remove every worktree the agent created during the session and its merged branch, then prune. Worktrees the user made are left alone.

## [0.1.2] - 2026-11-11

### Added

- Pull request route for releases made on a branch, in a worktree or against a protected default branch: pre-PR check, open the PR, fix conflicts, wait for checks, merge, then delete the worktree and branch.

## [0.1.1] - 2026-11-11

### Changed

- npm package renamed to `ship-release-skill`; the `ship-release` name on npm belongs to another package. 0.1.0 was never published to npm.

## [0.1.0] - 2026-11-11

### Added

- `ship-release` skill: pick the version, preflight, bump every manifest, changelog, README badges, commit, tag, GitHub release, npm publish and check.
- Plugin manifest and marketplace entry.
- npx installer and `npm i -g` install.
- Self-test, release workflow, README and MIT license.
