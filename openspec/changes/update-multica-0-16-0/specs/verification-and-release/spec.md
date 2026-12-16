## ADDED Requirements

### Requirement: Multica 0.16.0 coverage extends shared case tables
Every added, removed, or adapted approved operation, response, validation rule, omission/nullability case, open value, secret channel, lifecycle field, and typed error SHALL map to an existing shared frozen case-table row or a focused test justified by a distinct risk.

#### Scenario: Canonical coverage is exact
- **WHEN** public methods and generated approved operations are compared with canonical operation cases
- **THEN** every supported method SHALL have exactly one canonical success row, removed methods SHALL have none, and no deferred upstream command SHALL be discovered publicly

#### Scenario: Positive and negative variants are present
- **WHEN** adapted input and response coverage is audited
- **THEN** omission, null, empty, false/zero, open-enum, secret, blocker/stage/handoff/workflow, pagination, and typed-error variants SHALL each have traceable assertions

### Requirement: Contract and generation gates are authoritative
Verification SHALL run approved-contract validate, render, repeated-render equality, check mode, source-link audit, and offline completeness checks, and SHALL fail on stale generated output, missing source references, duplicate operations, pending dispositions, or untracked evidence.

#### Scenario: Contract projection is clean
- **WHEN** the exact implementation revision runs the contract/generation gates
- **THEN** validation and source links SHALL pass, repeated render SHALL be byte-identical, check mode SHALL be clean, and tracked files SHALL contain no collector or transient evidence

### Requirement: Repository quality and packaging gates cover the target
The exact implementation revision SHALL pass Ruff, configured mypy for source and tests, offline unit/contract/component/packaging tests, coverage gates, build, wheel/sdist validation, clean-install import, and release validation for the approved compatibility interval.

#### Scenario: Full automated verification uses CI when required
- **WHEN** an automated suite is expected to exceed ten minutes locally or reaches the ten-minute local limit
- **THEN** only the owned local test process SHALL be stopped and the unsplit suite SHALL run in GitHub Actions on the published exact revision

#### Scenario: Package imports before CLI invocation
- **WHEN** the built wheel is installed in a clean environment without invoking Multica
- **THEN** `import multica_py` SHALL succeed and package metadata, typing marker, and generated projection SHALL be present

### Requirement: Independent prepared-target verification proves representative compatibility
An independent Tester SHALL verify the packaged exact implementation revision against the isolated prepared `multica-test` profile and exact Multica `0.16.0` executable using representative retained operations that cover command mapping, typed decoding, omission/presence, lifecycle fields, and structured error behavior.

#### Scenario: Live readiness gate passes before the attempt
- **WHEN** the Tester prepares the live verification
- **THEN** the product SHA, package/test revision, executable version/commit, isolated profile/daemon/workspace, fixture ownership, renderer availability if needed, and cleanup scope SHALL be recorded before any live case runs

#### Scenario: Representative retained flow succeeds
- **WHEN** the Tester executes the approved SDK flow against the prepared target
- **THEN** exact public calls, outputs, typed assertions, subprocess exit status, created resource IDs, and cleanup outcome SHALL match the specification without direct HTTP or production-profile access

#### Scenario: Structured failure is independently observed
- **WHEN** the Tester performs the approved invalid or conflicting input action
- **THEN** the expected typed validation or CLI error SHALL be observed with secrets redacted and no unintended resource mutation

### Requirement: Evidence is published only through Multica
Tester evidence SHALL identify product, test, and CI revisions; commands and exit codes; assertions; MR/commit/file links; sanitized logs; cleanup outcome; and image attachments when mandatory. Evidence artifacts SHALL NOT be committed unless their generation is itself the specified product behavior.

#### Scenario: Evidence comment is readable after publication
- **WHEN** the Tester posts the final Multica evidence comment
- **THEN** comment and attachment read-back SHALL prove the required links, outputs, provenance, assertions, and cleanup record are accessible

#### Scenario: Changed visible output has genuine before and after captures
- **WHEN** an adapted operation changes a CLI table, read output, log, progress state, or final summary
- **THEN** equivalent baseline and candidate text plus PNG SHALL be attached with fixed fixture, locale, width, output mode, renderer provenance, and revision labels

### Requirement: Documentation and rollback are complete
Documentation SHALL describe direct `0.7.1` to `0.16.0` migration, retained minimum and new tested ceiling, approved/deferred/removed surface policy, presence and open-value behavior, `issue rerun` migration, exact review/generation commands, package validation, and rollback to the prior contract projection.

#### Scenario: Maintainer follows the release path
- **WHEN** a maintainer follows the documented review, generation, verification, packaging, and release steps
- **THEN** every command SHALL use the approved contract and exact revision without requiring collector evidence in Git
