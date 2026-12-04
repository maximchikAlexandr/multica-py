## MODIFIED Requirements

### Requirement: Upgrade verification is layered and traceable

Every affected scenario SHALL map to a sufficient existing check, new lower-level test, focused live case, or reasoned exclusion, with product and evidence revisions separate.

#### Scenario: Lower-level matrices are table-driven

- **WHEN** blocker, rerun-task, handoff, task-document, presence, privacy, command, response, compatibility, or error cases are added
- **THEN** existing frozen dataclass tables and shared fixtures are extended before distinct tests/files

#### Scenario: Offline gate remains backend-free

- **WHEN** contract validate/render/check, source-link audit, Ruff, mypy, package validation, collection-only verification, and `pytest -m "not live"` run
- **THEN** they require no backend/network, exclude live nodes, and pass on the candidate revision

### Requirement: Interaction-only behavior has isolated live evidence

Focused live verification SHALL prove only blocker privacy/lifecycle, handoff round-trip, task document attribution/access, and rerun-task interactions unavailable to lower-level checks.

#### Scenario: Readiness gate protects the attempt

- **WHEN** Tester begins live verification
- **THEN** exact product/test revisions, the declared isolated `multica-test` profile/daemon/data, stand health, renderer, focused checks, and outside-Git evidence destination are recorded before mutation, and any case requiring an undeclared second identity or document fixture remains blocked until the operator supplies and proves that material input

#### Scenario: Independent walkthrough is not a test rerun

- **WHEN** focused automation completes
- **THEN** Tester independently performs equivalent public SDK/CLI actions and records state/failure observations

#### Scenario: Evidence is genuine and sanitized

- **WHEN** changed read output is captured on macOS
- **THEN** actual baseline/candidate text and genuine PNGs use equivalent fixtures, locale, width, and mode; ANSI/TTY limits are disclosed and private data absent

#### Scenario: Cleanup preserves proof

- **WHEN** live verification ends or fails
- **THEN** only test-owned stand resources are removed while the GitHub evidence branch/commits, any GitHub PR that actually exists, and Multica attachments remain

### Requirement: Evidence publication is exact-revision and attachment based

Results SHALL be published in Multica with attachment read-back; raw evidence SHALL not be committed unless it is tested functional output.

#### Scenario: Tester publishes complete result

- **WHEN** verification finishes
- **THEN** final comment identifies revisions, commands/exits, assertions, GitHub branch/commit/file links, an optional GitHub PR link only when one exists, images, provenance, cleanup, missing-input blockers, and findings, and read-back confirms attachments

#### Scenario: Planning artifacts do not claim execution

- **WHEN** this package is reviewed
- **THEN** tests/live cases remain planned and no log, image, diagnostic JSON, or transient evidence is tracked

### Requirement: Automatic local runs obey the workspace limit

Automatic local suites SHALL stop at ten minutes and continue in GitHub Actions on the published exact revision; manual walkthroughs are not subject to that limit.

#### Scenario: Long suite moves to CI

- **WHEN** an automatic suite is expected to exceed or reaches ten minutes
- **THEN** only that process is stopped, partial result recorded, and complete suite runs in existing CI without splitting
