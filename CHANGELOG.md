# Changelog

Newest first. Versions follow SemVer; each is tagged `vX.Y.Z` (`CLAUDE.md`).

## Unreleased

## 0.2.0 — 2026-11-28

### Changed

- The commands describe what to do rather than name Scramjet's tools: "hand off" where they named `report_scramjet_command_status`, "get and follow the instructions of" where they said "delegate to", and `allowed-tools` lists `handoff` and `get_command`, Scramjet 2's names from 2.440.0. Older Scramjet 2 releases and Scramjet 1 still run them, through their own tools. `integrate-branch` tells a run within Pre-Merge by where its instructions came from (Scramjet 2 frames them for the running command) instead of guessing.

## 0.1.0 — 2026-11-12

### Added

- The first versioned release: the set as it stands, taggable so an install can pin it (`scramjet install git:github.com/LeanAndMean/mach12@v0.1.0`).
