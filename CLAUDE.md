# Developing Mach 12

Mach 12 is a command set for Scramjet 2, also loadable as a Claude Code plugin. `README.md` is for its users; this file is for agents working here.

## Checks

Run `scramjet lint --strict .` after each change to a command, agent, `set.yaml` or `autonomy-defaults.yaml`, and resolve what it reports or say why an exception is intended. A clean lint shows the files load as written, not that a command works: try a changed command in Scramjet 2 where it matters.

## Versioning

SemVer, from v0.1.0, so users can pin a release (`scramjet install git:github.com/LeanAndMean/mach12@v0.1.0`) while a regression is fixed. Between releases, each change adds a line under `## Unreleased` in `CHANGELOG.md` (newest first; `### Added`, `### Changed`, `### Fixed`). A release, when the author asks for one: rename that section `## X.Y.Z — YYYY-MM-DD` with a new empty `## Unreleased` above it, set `version` in `.claude-plugin/plugin.json` to X.Y.Z, commit, and tag that commit `vX.Y.Z`. Major for a change that breaks how the set is used (a command, agent or argument renamed or removed, a plan's, review's or report's shape changed in a way another command or user reads), minor for a new command, agent or behavior, patch for a fix.

## Claude Code

The set stays loadable by `claude --plugin-dir .`: `plugin.json`'s `name` stays `set.yaml`'s, and tools are named as Claude Code names them (`Read`, `Bash`). What has no counterpart there (next steps, hand-offs, getting another command's instructions, the publication tools) is said in the README.

## License

Apache License 2.0. `NOTICE` records where the set came from; keep it.

## Publishing

Pushing commits and tags to `LeanAndMean/mach12` is the author's to approve each time.
