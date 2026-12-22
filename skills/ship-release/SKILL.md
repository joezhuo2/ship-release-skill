---
name: ship-release
description: Use when the user asks to release, ship, publish, cut or tag a version of a project ("release v0.2.0", "ship a patch", "bump and publish"). Bumps every version manifest, updates CHANGELOG and README badges, commits, lands it directly or through a pull request (pre-PR check, conflict fixes, merge, worktree cleanup), checks user-visible changes in the running app, tags, creates the GitHub release, publishes to or verifies npm, and closes the issues it fixed.
argument-hint: "[version | patch | minor | major]"
---

# ship-release

Release the current project end to end. Requested version or bump: $ARGUMENTS

Run the steps in order. Stop and report as soon as a step fails; never skip ahead.

Done means the release is public with every asset its workflow builds, it is the latest release, the registry shows the new version, the issues it fixes are closed, and the files and worktrees you left behind are removed. Do not end your turn before that unless a step fails, a step tells you to ask the user, or the user tells you to stop. A running workflow is not a reason to stop: watch it to the end.

## 1. Pick the version

- Last release: `git describe --tags --abbrev=0` (no tag yet means this is the first release; use the manifest version).
- If the user gave a version or `patch` / `minor` / `major`, use it.
- Otherwise propose one from `git log <last-tag>..HEAD --oneline`: breaking change is major (minor while on 0.x), new feature is minor, anything else is patch. Ask once.
- Keep the repo's tag style (`v1.2.3` or `1.2.3`), taken from the existing tags. Default `v`.

## 2. Preflight

All of these must pass before any file changes:

- `git status --porcelain` is clean, or holds only changes meant for this release. Ask about anything else.
- After `git fetch`, you are on the default branch and not behind its upstream. On any other branch, or in a linked worktree (`git worktree list`), the release goes through the PR route in step 7.
- Save the output of `git worktree list` and `git status --porcelain --ignored`. Step 11 uses them to tell your worktrees and files from the user's.
- The tag does not exist: `git tag -l <tag>` and `git ls-remote --tags origin <tag>` are both empty.
- `gh auth status` succeeds.
- If `package.json` exists and is not `"private": true`: `npm whoami` succeeds and `npm view <name>@<version> version` finds nothing.
- The project's tests pass (`npm test`, or whatever the README or CI uses).
- The project compiles and type-checks with no errors, using the command the README, CLAUDE.md or CI uses (`cargo check --all-targets`, `tsc --noEmit`). Passing tests do not prove this: a test runner can skip type errors and targets it does not build.

## 3. Bump every manifest

Find every place the old version lives:

```bash
git grep -nF "<old-version>" -- . ':!CHANGELOG.md' ':!*lock*'
```

Usual places:

| File | How |
|------|-----|
| `package.json`, `package-lock.json` | `npm version <new> --no-git-tag-version` |
| `.claude-plugin/plugin.json` | `version` |
| `.claude-plugin/marketplace.json` | `version` of each plugin entry, if present |
| `pyproject.toml`, `setup.py`, `__version__` | edit |
| `Cargo.toml` | edit, then `cargo check` to refresh `Cargo.lock` |
| `manifest.json`, version constants in source | edit |

Read each grep hit before changing it: bump the project's own version, not a dependency that happens to share the number. Run the grep again afterwards; every remaining hit needs a reason.

## 4. Changelog

- Follow the format the file already uses. If there is no `CHANGELOG.md`, create one in Keep a Changelog format.
- Add `## [<new>] - <YYYY-MM-DD>` above the previous release, built from `git log <last-tag>..HEAD`.
- Group as Added / Changed / Fixed. Write what changed for the user, not commit subjects. Leave out version bumps and merge commits.
- If there is an `[Unreleased]` section, move its entries into the new section and leave the heading empty.
- Update the compare links at the bottom if the file has them.

## 5. README

- Dynamic badges (`img.shields.io/npm/v/...`, `github/v/release/...`) update themselves. Leave them.
- Update hardcoded versions: static badges (`badge/version-1.2.3-...`), install lines pinned to `@1.2.3` or `#v1.2.3`, "current version" text.
- If the release adds a command, option or install step the README does not mention, add it.

## 6. Check, then confirm

- Run the tests and the compile check again.
- npm package: `npm pack --dry-run` and read the file list. No secrets, no missing files.
- `git diff --stat` and read the diff for secrets (tokens, `.env`, keys).
- Run the live check below.
- Show the user the version, the changed files, the new changelog section and the two live-check lists. Ask once before step 7, unless they already told you to release without asking. Everything after this point is public and cannot be undone.

### Live check

Do this when the release changes anything a user sees or does in a running app: UI, input handling, a CLI's output. Skip it for a docs-only release or a library whose behaviour the tests fully cover, and say in the report that you skipped it. If the project's own instructions forbid visual checks, skip the UI lines and list them as not verified.

1. Write each user-visible change in the new changelog section as one line a tester could check.
2. Pick the checker. Lines about anything drawn on screen (layout, animation, motion, transitions, hover or drag feedback) go to Gemini through the Antigravity CLI when `agy` is installed: see "UI pass with Gemini" below. Every other line, and every line when `agy` is missing or fails, goes to a fresh subagent. With no subagents, do it yourself.
3. Give the checker those lines and nothing about how the changes were made. The checker builds the release, launches its own instance (never close or reuse one the user has open) and performs the real interaction for each line: click, hover in motion, drag, drop, paste, resize, hotkey. It records PASS, FAIL or NOT VERIFIED with a one-line reason, and a capture where it can take one.
4. Fix every FAIL, rebuild and check that line again. A line that fails three times goes to the user.
5. Passing tests, a clean compile or a still screenshot of a moving behaviour are not a PASS. Anything not exercised in the running app is NOT VERIFIED.

The result is two lists: "Verified live" and "Not verified (why)". Never tag while a line is FAIL.

### UI pass with Gemini

Gemini can watch a recording, so it checks what reading the code and still screenshots cannot: animation, motion and timing.

1. Write a brief to a temp file outside the repo. It holds the lines to check, how to build and launch the app (from the README or CLAUDE.md), and these rules:
   - Launch your own instance; never close or reuse one that is already open. Change no file in the repo. Captures go in a temp folder.
   - Perform the real interaction for each line and record it as video: Playwright video recording for a web page; the project's capture harness or a screen recorder such as `ffmpeg` for a native app. Then watch the recording itself, not single frames.
   - Judge what only shows in motion: easing and duration, stutter or dropped frames, flicker, layout shift, overlap or clipping mid-transition, the state once the motion ends, and reduced-motion behaviour.
   - Reply with one line per check: PASS, FAIL or NOT VERIFIED, a one-line reason and the capture path. Then list any other visible defect you saw.
2. Write a settings file beside the brief so the headless run may use the shell: `{"permissions":{"allow":["command(*)"]}}`.
3. Run it from the repo root. Its reply is the checker's report:

   ```bash
   agy -p "Follow the brief in <brief-file>" --model gemini-4-hydrogen-high --settings <settings-file> --print-timeout 30m
   ```

   Use `--model gemini-4-hydrogen-xhigh` when the lines are mostly animation or motion, and to re-run a line the first pass left NOT VERIFIED or unclear.
4. A PASS on a moving behaviour that names no recording is NOT VERIFIED.

If `agy` is not installed or not signed in, has no quota left (`agy usage`), or `agy models` does not list the model, use the fresh subagent and say so in the report.

## 7. Commit, land, tag

Stage only the release files. Use the message style of earlier release commits (`git log --oneline -20`); default `Release v<new>`.

Pick one route to get the commit onto the default branch:

- **Direct:** you are on the default branch, it is not protected and the repo does not release through PRs. `git push origin <branch>`.
- **PR:** anything else. Follow the PR route below.

Then tag the commit that is on the default branch: `git tag -a <tag> -m "<tag>"` and `git push origin <tag>`. Never `--tags`, never `--force`.

### PR route

1. **Branch.** If you are on the default branch, `git switch -c release/v<new>` before committing. Otherwise keep the branch you are on.
2. **Pre-PR check.** All must pass before the push:
   - `git fetch origin`, then `git merge origin/<default>`. Resolve conflicts as in step 4 below.
   - `git diff origin/<default>...HEAD --stat` lists only files meant for this release. Read the diff for secrets and leftover debug code.
   - The tests pass on the merged result.
   - `gh pr list --head <branch>` shows no open PR for this branch. If one exists, reuse it.
3. **Open the PR.** `git push -u origin <branch>`, then `gh pr create --base <default> --title "Release v<new>" --body-file <file>` with the new changelog section as the body.
4. **Fix conflicts.** `gh pr view --json mergeable,mergeStateStatus`. If it reports `CONFLICTING`:
   - `git fetch origin && git merge origin/<default>`. Never rebase or force-push a pushed branch.
   - Version manifests take the new version. In the changelog, keep the entries from both sides, the new section on top.
   - In code, keep the intent of both sides. If you cannot tell what the other side meant, stop and ask.
   - Run the tests, commit the merge, push.
5. **Checks.** `gh pr checks --watch`. If one fails, read `gh run view --log-failed`, fix, push, and watch again.
6. **Merge.** Use the method earlier PRs used (`gh pr list --state merged --limit 5 --json mergeCommit,title`); default `gh pr merge --squash --delete-branch`. In a linked worktree leave out `--delete-branch` and run `git push origin --delete <branch>` afterwards. If a review is required, stop and ask the user for it. Never `--admin`.
7. **Sync.** In the main checkout: `git switch <default>` and `git pull --ff-only`. This is the commit to tag. Cleanup happens in step 11.

## 8. GitHub release

Read `.github/workflows/` first.

- A workflow that runs on tag push and creates the release: do not create one yourself. `gh run watch` it, then `gh release view <tag>`.
- Otherwise: write the new changelog section to a temp file and run `gh release create <tag> --title <tag> --notes-file <file> --verify-tag`. Add `--prerelease` for `-rc`, `-beta` or `-alpha` versions.

Then confirm it, whichever route made it:

- `gh release view <tag> --json isDraft,assets` shows a published release that holds every file the workflow builds: an installer for each platform, `latest.json` or other updater files. A missing asset is a failed step.
- `gh release view --json tagName` names this tag as the latest release, unless it is a prerelease.

## 9. npm

Skip if there is no `package.json` or it is private.

- A workflow that runs `npm publish`: wait for it instead of publishing yourself.
- Otherwise `npm publish` from the tagged commit. Add `--access public` for a scoped package's first publish and `--tag next` for prereleases.
- If npm asks for a one-time password or browser login, stop and ask the user to run `npm publish` themselves. Never ask for or type their password or token.
- Verify: `npm view <name>@<new> version` prints the version. The registry can lag; retry for up to a minute. Then check `npm view <name> dist-tags.latest`.

## 10. Close the issues

The issues this release fixes are the ones the user named and the ones the commits in `git log <last-tag>..<tag>` reference (`Fixes #12`).

- For each one still open (`gh issue view <n> --json state`): `gh issue close <n> --comment "Fixed in <tag>: <release URL>"`.
- Leave open an issue the release only partly fixes, or whose change is on the "Not verified" list and cannot be checked without the user. Name it in the report.

## 11. Clean up

Do this last, once the release is public and verified and no checker, build or app you started is still running.

### Worktrees

Delete every worktree you created in this session: those missing from the list saved in step 2, and any you made or entered earlier in the conversation. Leave the user's worktrees alone.

Run `git worktree list` from the main checkout. For each of yours:

- `git worktree remove <path>`. No `--force`: if git refuses, show the user the files left in it and ask.
- `git branch -d <branch>`. After a squash merge git refuses; confirm `gh pr view <number> --json state` says `MERGED`, then use `-D`. Never delete an unmerged branch without asking.
- If the remote branch is still there and its PR is merged, `git push origin --delete <branch>`.

Finish with `git worktree prune` and run `git worktree list` again; only the user's worktrees should remain.

### Temp files and caches

Delete what you, your subagents and the live check created in this session and nothing needs any more:

- Temp files, in the repo or the system temp folder: release notes and PR body files, `npm pack` tarballs, logs, one-off scripts, `agy` settings files, live-check screenshots and recordings.
- Caches and build output made only for this release: a separate build or target directory, a temporary package cache, an unpacked copy of the package, a throwaway clone.

Run `git status --porcelain --ignored` in the main checkout and compare it with the list saved in step 2 to find leftovers in the repo. A new entry is only a candidate: delete it if you know this session made it.

- Delete by exact path. Never `git clean`: it also takes ignored files such as `.env`.
- Keep the project's normal dependencies and build cache (`node_modules`, `target`), shared caches (`~/.cargo`, the npm cache), and anything that was there before you started.
- If you are not sure you made a file, leave it and list it in the report.

## 12. Report

Give the version, the tag, the release URL, the npm URL, the issues closed, the worktrees, temp files and caches removed, the "Verified live" and "Not verified (why)" lists, and anything skipped or failed.

## When something goes wrong

- Before the push: fix it and amend freely.
- After the push: never move or delete a pushed tag, never force-push, never `npm unpublish`. Fix forward with a patch release.
- PR merged but not tagged: tag the merge commit on the default branch and carry on from there. Do not open a second PR.
- Tag pushed but `npm publish` failed: fix the cause and publish again from the tagged commit. Do not retag.
- Release workflow failed: read `gh run view --log-failed`, fix forward, and tell the user what state the tag, the release and the registry are in.
