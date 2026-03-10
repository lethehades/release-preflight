# Release Preflight

Release Preflight is a pre-release safety and scope checker for skills, repos, and export bundles.

It helps catch the most common mistakes before something becomes public:
- private artifacts included by accident
- overscoped publish surfaces
- obvious local identity leakage
- missing release basics

## What it checks
- private/local-only directories such as `memory/`, `logs/audit/`, local temp folders, and virtual environments
- whether a target is larger than its likely minimal public surface
- obvious local path leakage in text files
- basic readiness for `skill`, `repo`, and `bundle` targets

## Current scope
This first version focuses on:
- CLI usage
- P0 checks
- text reports
- minimal publish-surface guidance

It does **not** aim to be a full secret scanner, dependency auditor, or automated publisher.

## Usage
```bash
scripts/release_preflight.py <target-path> [--type skill|repo|bundle|auto] [--publish-target generic|github|clawhub|manual-export] [--output report.txt]
```

Example:
```bash
scripts/release_preflight.py ./my-skill --type skill --publish-target clawhub
```

## Output
The report includes:
- decision (`ready`, `ready_after_fixes`, `not_ready`)
- blocking issues
- warnings
- suggested exclusions
- minimal publish surface
- identity leakage review
- action hints

## Included files in this release
- `SKILL.md`
- `references/`
- `scripts/`
