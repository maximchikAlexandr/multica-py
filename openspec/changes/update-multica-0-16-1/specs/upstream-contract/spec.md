## ADDED Requirements

### Requirement: Multica 0.16.1 provenance is exact
The approved SDK contract SHALL identify SDK base `b268e3bec0436fe51727fda50583344f57663284`, baseline Multica `0.7.1` commit `aec9b0b1699939a6d993da9ca2ebd2c62900a8e0`, target Multica `0.16.1` release `484593708` at commit `c0409c2666eeb36b8f8cad3ff52a5b09aa55f31b`, archive SHA-256 `1850793494939b5985165213d99558331c00a611efb4ac94264ec1e4eccf9042`, and Darwin arm64 executable SHA-256 `316401c79d8e59e03e89b670d11068df14f976bc28f93a9cb6428d97ab5bb1d0` as distinct fields.

#### Scenario: Provenance validates
- **WHEN** approved-contract validation resolves baseline and target identities
- **THEN** every pinned value SHALL match reviewed release, source, archive, executable, and version evidence

### Requirement: The command inventory is closed
The approved contract SHALL account for all 306 target CLI nodes and removed `issue rerun` with exactly one disposition from `adapt`, `retain`, `support`, `remove`, `defer`, or `not_sdk_surface`; it SHALL reconcile dynamic baseline `issue wakeup checkin` from its action-loop source.

#### Scenario: Inventory completeness is checked
- **WHEN** validation compares approved inventory with pinned target and baseline inventories
- **THEN** 306 target nodes and the removed node SHALL each have exactly one disposition and no unresolved or duplicate node SHALL remain

#### Scenario: Added commands remain deferred by default
- **WHEN** a target command, including `agent skills remove`, is absent from baseline and has no explicit approved SDK operation
- **THEN** it SHALL be `defer` or `not_sdk_surface` and SHALL NOT generate a public SDK method

### Requirement: Supported response review is complete
The approved contract SHALL contain exactly one reviewed record for each of 196 supported response work items, including old and target source URLs, model/decoder identity, factual conclusion, and SDK/test/documentation action.

#### Scenario: Response registry has no pending item
- **WHEN** response-review validation runs
- **THEN** 196 unique work items SHALL be present, 175 changed-source and 21 byte-equal conclusions SHALL reconcile, and pending SHALL equal zero

### Requirement: Compatibility and removal policy is explicit
The contract SHALL retain the approved minimum CLI, set maximum tested to `0.16.1`, set the next stable boundary as exclusive ceiling, and remove obsolete `issue rerun` with migration to reviewed `issue rerun-task`.

#### Scenario: Supported version is accepted
- **WHEN** compatibility preflight receives a version inside the approved inclusive minimum-to-`0.16.1` interval
- **THEN** the SDK SHALL permit invocation

#### Scenario: Ceiling is rejected
- **WHEN** compatibility preflight receives the exclusive ceiling or a later version
- **THEN** the SDK SHALL fail with the existing typed compatibility error

#### Scenario: Removed rerun operation is migrated
- **WHEN** public operation coverage and migration documentation are inspected
- **THEN** obsolete `issue rerun` SHALL be absent and `issue rerun-task` SHALL be the documented approved successor

