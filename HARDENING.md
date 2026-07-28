<!-- markdownlint-disable -->

# Hardening Report: DopplerHQ--secrets-fetch-action/v2.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **DopplerHQ--secrets-fetch-action/v2.0.0** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

All uses: references in codeql-analysis.yml use mutable tag refs instead of full 40-character SHA commit pins, making the workflow vulnerable to supply-chain attacks if the referenced tags are moved. Failing references: actions/checkout@v4, github/codeql-action/init@v2, github/codeql-action/autobuild@v2, github/codeql-action/analyze@v2.

Locations:

- `.github/workflows/codeql-analysis.yml:36`
- `.github/workflows/codeql-analysis.yml:40`
- `.github/workflows/codeql-analysis.yml:51`
- `.github/workflows/codeql-analysis.yml:63`

### unpinned-uses (severity: high)

All uses: references in scanners.yml use mutable tag refs instead of full 40-character SHA commit pins. Failing references: actions/checkout@v4, actions/setup-node@v4.

Locations:

- `.github/workflows/scanners.yml:9`
- `.github/workflows/scanners.yml:10`
- `.github/workflows/scanners.yml:20`

### unpinned-uses (severity: high)

All uses: references in test.yml use mutable tag refs instead of full 40-character SHA commit pins. Failing references: actions/checkout@v4, actions/setup-node@v4 (appearing in both jobs).

Locations:

- `.github/workflows/test.yml:7`
- `.github/workflows/test.yml:8`
- `.github/workflows/test.yml:17`
- `.github/workflows/test.yml:18`

### missing-permissions (severity: medium)

scanners.yml has no top-level permissions: block and neither of its jobs (npm_audit, semgrep) defines a job-level permissions: block. Without explicit permissions, the workflow inherits the repository's default token permissions, which may be overly broad.

Locations:

- `.github/workflows/scanners.yml:1`

### missing-permissions (severity: medium)

test.yml has no top-level permissions: block and neither of its jobs (service-token-test, service-account-token-test) defines a job-level permissions: block. Without explicit permissions, the workflow inherits the repository's default token permissions, which may be overly broad.

Locations:

- `.github/workflows/test.yml:1`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, missing-permissions

**Notes:**

Fixed all 5 findings across 3 workflow files:

1. codeql-analysis.yml (unpinned-uses): Pinned 4 action references to full SHAs:
   - actions/checkout@v4 → @11d5960a326750d5838078e36cf38b85af677262
   - github/codeql-action/init@v2 → @b8d3b6e8af63cde30bdc382c0bc28114f4346c88
   - github/codeql-action/autobuild@v2 → @b8d3b6e8af63cde30bdc382c0bc28114f4346c88
   - github/codeql-action/analyze@v2 → @b8d3b6e8af63cde30bdc382c0bc28114f4346c88

2. scanners.yml (unpinned-uses + missing-permissions): Pinned 2 action references and added top-level `permissions: {}`:
   - actions/checkout@v4 → @11d5960a326750d5838078e36cf38b85af677262
   - actions/setup-node@v4 → @49933ea5288caeca8642d1e84afbd3f7d6820020

3. test.yml (unpinned-uses + missing-permissions): Pinned 2 action references (used in 2 jobs each) and added top-level `permissions: {}`:
   - actions/checkout@v4 → @11d5960a326750d5838078e36cf38b85af677262
   - actions/setup-node@v4 → @49933ea5288caeca8642d1e84afbd3f7d6820020

All SHAs were resolved via lookup_action_sha. Tag comments preserved for readability.

