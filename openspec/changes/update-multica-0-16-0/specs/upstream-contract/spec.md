## ADDED Requirements

### Requirement: Multica 0.16.0 provenance is exact
The approved SDK contract SHALL identify SDK base `b268e3bec0436fe51727fda50583344f57663284`, baseline Multica `0.7.1` commit `aec9b0b1699939a6d993da9ca2ebd2c62900a8e0`, target Multica `0.16.0` release `482872918` at commit `122478446817690efd8a94fa4af77927ed048be3`, archive SHA-256 `364d46e6e3fb39cdd78a2f25eed74b91156b46c76400f6bf718344b866430dbd`, and Darwin arm64 executable SHA-256 `567029f5b10ec8c2817b67f5bd1c53d8859299932438fdfe6b10f5eda41d610a` as distinct fields.

#### Scenario: Provenance validates
- **WHEN** approved-contract validation resolves the baseline and target identities
- **THEN** every pinned value SHALL match the reviewed release, source, archive, executable, and version evidence

### Requirement: The command inventory is closed
The approved contract SHALL account for all 305 target CLI nodes and the removed `issue rerun` node with exactly one disposition from `adapt`, `retain`, `support`, `remove`, `defer`, or `not_sdk_surface`; it SHALL reconcile the dynamically constructed baseline `issue wakeup checkin` node from its action-loop source.

#### Scenario: Inventory completeness is checked
- **WHEN** contract validation compares the approved inventory with the pinned target and baseline inventories
- **THEN** 305 target nodes and the removed node SHALL each have exactly one disposition and no unresolved or duplicate node SHALL remain

#### Scenario: Added commands remain deferred by default
- **WHEN** a target command is absent from the baseline and has no explicit approved SDK operation
- **THEN** it SHALL be classified `defer` or `not_sdk_surface` and SHALL NOT generate a public SDK method

### Requirement: Supported response review is complete
The approved contract SHALL contain exactly one reviewed record for each of the 196 supported response work items, including old and target source URLs, model/decoder identity, factual semantic conclusion, and SDK/test/documentation action.

#### Scenario: Response registry has no pending item
- **WHEN** response-review validation runs
- **THEN** 196 unique work items SHALL be present, 175 changed-source and 21 byte-equal conclusions SHALL reconcile, and pending SHALL equal zero

### Requirement: Compatibility and removal policy is explicit
The contract SHALL retain the approved minimum CLI, set maximum tested to `0.16.0`, set the next stable boundary as the exclusive ceiling, and remove the obsolete `issue rerun` compatibility operation with migration to the reviewed `issue rerun-task` successor.

#### Scenario: Supported version is accepted
- **WHEN** compatibility preflight receives a version inside the approved inclusive minimum-to-`0.16.0` interval
- **THEN** the SDK SHALL permit invocation

#### Scenario: Ceiling is rejected
- **WHEN** compatibility preflight receives the exclusive ceiling or a later version
- **THEN** the SDK SHALL fail with the existing typed compatibility error

#### Scenario: Removed rerun operation is migrated
- **WHEN** public operation coverage and migration documentation are inspected
- **THEN** the obsolete `issue rerun` path SHALL be absent and `issue rerun-task` SHALL be the documented approved successor
