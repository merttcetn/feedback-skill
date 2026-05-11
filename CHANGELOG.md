# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Changed
- Clarified that the installable skill lives in the `feedback-skill/` subdirectory.
- Replaced misleading root-level clone installation commands with folder-copy and Codex installer guidance.
- Expanded trigger examples in the `SKILL.md` description to match the README.
- Expanded the sample `FEEDBACK.md` output with a more realistic project history.

## [1.0.0] - 2026-05-12
### Added
- Initial release of V4 feedback-skill.
- Strict security and privacy guardrails.
- Context window limitation warnings.
- Conflict resolution: Preferences overwrite Corrections.
- Deterministic smart merge for `FEEDBACK.md`.
- Diff-based confirmation metrics.
