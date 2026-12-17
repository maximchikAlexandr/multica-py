## ADDED Requirements

### Requirement: Multica 0.16.1 coverage extends shared case tables
Every added, removed, or adapted approved operation, response, validation rule, wire distinction, open value, secret channel, lifecycle field, and typed error SHALL map to an existing frozen case-table row or a focused test justified by distinct risk.

#### Scenario: Canonical coverage is exact
- **WHEN** public methods and generated approved operations are compared with canonical cases
- **THEN** every supported method SHALL have exactly one canonical success row, removed methods SHALL have none, and no deferred command SHALL be public

#### Scenario: Positive and negative variants are present
- **WHEN** adapted input and response coverage is audited
- **THEN** omission, null, empty, false/zero, open-value, secret, blocker/stage/handoff/workflow, pagination, and typed-error variants SHALL have traceable assertions

### Requirement: Contract and generation gates are authoritative
Verification SHALL run contract validate, render, repeated-render equality, check mode, source-link audit, and offline completeness, failing on stale output, missing links, duplicate operations, pending dispositions, or tracked evidence.

#### Scenario: Contract projection is clean
- **WHEN** exact implementation revision runs contract/generation gates
- **THEN** validation and links SHALL pass, repeated render SHALL be byte-identical, check mode SHALL be clean, and tracked files SHALL contain no collector or transient evidence

### Requirement: Repository and packaging gates cover the target
The exact revision SHALL pass Ruff, configured mypy, offline unit/contract/component/packaging tests, coverage, build, wheel/sdist validation, clean-install import, and release validation for approved compatibility.

#### Scenario: Full automation uses CI when required
- **WHEN** an automated suite is expected over ten minutes locally or reaches that limit
- **THEN** only the owned local process SHALL be stopped and the unsplit suite SHALL run in GitHub Actions on exact published revision

#### Scenario: Package imports before CLI invocation
- **WHEN** built wheel is installed in a clean environment without invoking Multica
- **THEN** `import multica_py` SHALL succeed and metadata, typing marker, and generated projection SHALL be present

### Requirement: Independent prepared-target verification proves representative compatibility
An independent Tester SHALL verify packaged exact revision against isolated prepared `multica-test` profile and exact Multica `0.16.1` executable using representative retained operations covering mapping, typed decoding, presence, lifecycle, and structured errors.

#### Scenario: Live readiness gate passes
- **WHEN** Tester prepares live verification
- **THEN** product/package/test revisions, executable version/commit, isolated profile/daemon/workspace, fixture ownership, renderer readiness if needed, and cleanup scope SHALL be recorded before live cases

#### Scenario: Representative retained flow succeeds
- **WHEN** Tester executes approved SDK flow
- **THEN** public calls, outputs, typed assertions, exit status, created IDs, and cleanup SHALL match specification without direct HTTP or production-profile access

#### Scenario: Structured failure is independently observed
- **WHEN** Tester performs approved invalid or conflicting input action
- **THEN** expected typed validation or CLI error SHALL be observed with secrets redacted and no unintended mutation

### Requirement: Evidence is published only through Multica
Tester evidence SHALL identify revisions, commands/exits, assertions, links, sanitized logs, cleanup, and mandatory images. Evidence SHALL NOT be committed unless its generation is specified product behavior.

#### Scenario: Evidence comment is readable after publication
- **WHEN** Tester posts final Multica evidence
- **THEN** comment and attachment read-back SHALL prove required evidence is accessible

#### Scenario: Changed visible output has genuine captures
- **WHEN** an adapted operation changes a table, read output, log, progress state, or final summary
- **THEN** equivalent baseline/candidate text plus PNG SHALL be attached with fixed fixture, locale, width, output mode, renderer provenance, and revision labels

### Requirement: Documentation and rollback are complete
Documentation SHALL describe direct migration, compatibility, approved/deferred/removed policy, presence/open behavior, rerun migration, exact commands, package validation, and rollback to prior projection.

#### Scenario: Maintainer follows the release path
- **WHEN** a maintainer follows documented review, generation, verification, packaging, and release steps
- **THEN** every command SHALL use approved contract and exact revision without collector evidence in Git

