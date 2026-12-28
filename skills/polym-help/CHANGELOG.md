# polym-help CHANGELOG

## 0.2.3 — 2026-12-28

### Fixed
- Prerequisites: `lark-cli` installs via the public npm package `npm install -g @larksuite/cli`, not "ask your team for the installer".
- Prerequisites: listed `git` (the recommended install uses it) and marked `gh` as optional.
- Step 2: added a credential-free install (plain HTTPS clone) as the recommended option; the gh / SSH / token options stay as optional alternatives.
- Step 2: install commands clone to `~/.local/share/polym` (the installer's default location) instead of `/tmp/polym`, and the "installer will" list now matches what `install.sh` does.
- Step 2 note: clarified the repo is public — cloning/installing needs no token, SSH key, or collaborator access; GitHub access is only required to push or `polym publish`.
- Step 3: `sa-mvp` does not include `polym-meeting-recorder`; corrected the skill list and noted how to install the recorder separately.
- Step 4: dropped the misleading `--as user` from `lark-cli auth login` (login uses Device Flow / OAuth; `--as` is a per-command identity flag).
- Step 4: the login check uses `lark-cli im +chat-search --query` (`--keyword` is not a flag of that command).
- Section 4: `polym new <name>` creates `skills/polym-<name>/`; the examples now use the prefixed name throughout, and the PR example creates a branch before pushing.
- Quick Reference: the install line uses the credential-free HTTPS clone.
- manifest `description_for_install`: aligned wording to "lark-cli install + auth".

## 0.2.2 — 2026-05-13

- Renamed package to `polym-help` to adopt the Polym `polym-` prefix convention.
- Updated contributor quick reference to state that `polym new` auto-prefixes new skills with `polym-`.

## [0.2.1] — 2026-05-13

### Changed
- Updated CLI quick reference with `self-update`, `update`, `bump`, and `publish`.

## [0.2.0] — 2026-05-13

### Added
- Added `polym-meeting-recorder` to the architecture diagram, daily scenarios, and invocation examples.
- Added Syncore setup instructions for live meeting recording.

### Changed
- Replaced "dual-write" wording with user-facing "save to the knowledge base" phrasing.

## [0.1.0] — 2026-05-13

### Added
- Initial release
- Section 1: introduction, big-picture architecture diagram, common daily scenarios table
- Section 2: step-by-step setup (prerequisites, install.sh, profile install, lark-cli auth,
  Chrome extension for polym-dashboard-watch, local wiki init, verify with doctor)
- Section 3: per-skill invocation examples and usage tips
- Section 4: contributing guide (scaffold, manifest fields, stages, semver rules,
  CHANGELOG, lint, PR workflow, CI auto-registry-rebuild, adding to profiles)
- Quick reference card at the bottom
