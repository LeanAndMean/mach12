# Changelog

Newest first. Versions follow SemVer; each is tagged `vX.Y.Z` (`CLAUDE.md`).

## Unreleased

## 0.3.0 — 2026-11-29

### Changed

- The seven helpers (`gh-issue-read`, `gh-pr-read`, `push`, `gh-assign`, `gh-sub-issues`, `find-contribution-guidelines`, `plan-comment-contract`) say `user-invocable: false`, Claude Code's key, which Scramjet 2 reads from 2.447.0: Claude Code no longer lists them in its `/` menu, and its model still gets them. `delegate-only: true` stays beside it for Scramjet 1.

## 0.2.0 — 2026-11-28

### Changed

- The commands describe what to do rather than name Scramjet's tools: "hand off" where they named `report_scramjet_command_status`, "get and follow the instructions of" where they said "delegate to", and `allowed-tools` lists `handoff` and `get_command`, Scramjet 2's names from 2.440.0. Older Scramjet 2 releases and Scramjet 1 still run them, through their own tools. `integrate-branch` tells a run within Pre-Merge by where its instructions came from (Scramjet 2 frames them for the running command) instead of guessing.

## 0.1.0 — 2026-11-12

### Added

- The first versioned release: the set as it stands, taggable so an install can pin it (`scramjet install git:github.com/LeanAndMean/mach12@v0.1.0`).
