<!-- markdownlint-disable -->

# Hardening Report: DopplerHQ--secrets-fetch-action/v2.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **DopplerHQ--secrets-fetch-action/v2.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

All three workflow files reference GitHub Actions using mutable version tags instead of pinned 40-character SHA commit hashes. This exposes the workflow to supply-chain attacks if a tag is moved or a dependency is compromised. Failing references: codeql-analysis.yml — actions/checkout@v4, github/codeql-action/init@v2, github/codeql-action/autobuild@v2, github/codeql-action/analyze@v2; scanners.yml — actions/checkout@v4, actions/setup-node@v4; test.yml — actions/checkout@v4 (×2), actions/setup-node@v4 (×2).

Locations:

- `.github/workflows/codeql-analysis.yml:36`
- `.github/workflows/codeql-analysis.yml:40`
- `.github/workflows/codeql-analysis.yml:52`
- `.github/workflows/codeql-analysis.yml:63`
- `.github/workflows/scanners.yml:9`
- `.github/workflows/scanners.yml:10`
- `.github/workflows/scanners.yml:18`
- `.github/workflows/test.yml:7`
- `.github/workflows/test.yml:8`
- `.github/workflows/test.yml:17`
- `.github/workflows/test.yml:18`

### missing-permissions (severity: medium)

scanners.yml and test.yml have no top-level `permissions:` key and no job-level `permissions:` block on any of their jobs. Without explicit permissions, the GITHUB_TOKEN is granted its default (potentially broad) permissions, violating the principle of least privilege.

Locations:

- `.github/workflows/scanners.yml:1`
- `.github/workflows/test.yml:1`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, missing-permissions

**Notes:**

Fixed all 11 unpinned action references across three workflow files by resolving each tag to its full 40-character commit SHA (actions/checkout@v4 → 11d5960a…, actions/setup-node@v4 → 49933ea5…, github/codeql-action/*@v2 → b8d3b6e8…). Added top-level `permissions: {}` to scanners.yml and test.yml to enforce least-privilege GITHUB_TOKEN access. codeql-analysis.yml already had appropriate job-level permissions for CodeQL scanning and did not need a permissions change.

