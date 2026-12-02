# Spec: fork conflict observer

Issue: https://github.com/edithatogo/repository-standards/issues/274

## Goal and acceptance

Add one immutable read-only caller to the fork's workflow directory, with a
bounded source identity, actual `master` default branch, event-loop guard and
12-minute shared execution limit. The shared implementation can prepare at
most two isolated public-source proposals. It cannot modify PR/source refs,
merge, execute models or install packages.

Accept only the canonical P8 caller and central source. Preserve existing
workflow, package and protected-review gates. Record actual source-only checks
separately from required Windows/Scoop checks. The final installed-state claim
requires a receiving-master observation after normal integration.

## Exclusions and ownership

No manifest, installer, package contract, application scan, upstream Scoop
repository, setting, secret or existing workflow changes. Current fork PR #8
retains its privacy/dependency paths. The existing CODEOWNERS file is unchanged.
Rollback removes this new caller; it does not change package state.
