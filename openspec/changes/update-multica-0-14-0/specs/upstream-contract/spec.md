## MODIFIED Requirements

### Requirement: Approved upstream contract is pinned and complete

The approved SDK contract SHALL represent one direct Multica `0.7.1` to `0.14.0` upgrade using release `466094981`, target commit `3d2dbf62ad2030b0617ce0db2ba1d88496f94e69`, and exact source range `aec9b0b1699939a6d993da9ca2ebd2c62900a8e0..3d2dbf62ad2030b0617ce0db2ba1d88496f94e69`.

#### Scenario: Exact release identity is retained

- **WHEN** contract provenance is validated
- **THEN** tag, release id, source commit, archive checksum `68afa5caf2830d9c88c6e8c4b38d6b44356d7cb16c911af2a7e9f589dd3ff87a`, executable checksum `98743035dd2ccc554ca19e303aa32bcfbecca4ae5625857493684ce2d3c82db4`, version output, platform, architecture, and source URLs equal verified evidence and prior lineage remains intact

#### Scenario: Complete command disposition is closed

- **WHEN** target binary help and prior inventory are reconciled
- **THEN** all `278` target nodes and removed `issue rerun` have exactly one reviewed disposition with args, flags, defaults, aliases, presence, constraints, and provenance, and pending count is zero

#### Scenario: Complete response review is closed

- **WHEN** supported response coverage is audited
- **THEN** all `196` response work items have old/target source URLs, factual conclusion, error behavior, and SDK/test/documentation action, and pending count is zero

### Requirement: Approved contract alone generates production artifacts

Production signatures, models, validators, docs projections, fixtures, and runtime metadata SHALL be deterministic functions of `contracts/sdk-contract.json`; evidence SHALL remain review-only.

#### Scenario: Generated output is reproducible

- **WHEN** validate, render, and check run twice from the same approved contract and pinned source
- **THEN** tracked generated output is byte-identical and no evidence or transient rendering appears in Git

#### Scenario: Unknown extraction pattern fails closed

- **WHEN** extraction encounters unresolved helpers, dynamic values, imperative presence checks, or unapproved enum candidates
- **THEN** it creates a review item or fails validation and does not modify public behavior

### Requirement: Compatibility is direct and bounded

The SDK SHALL retain its approved minimum, advertise `0.14.0` as maximum tested, and reject versions at or above exclusive `0.14.1` without intermediate delivery.

#### Scenario: Supported and unsupported versions are classified

- **WHEN** compatibility checks receive the retained minimum, `0.7.1`, `0.14.0`, and `0.14.1` or newer
- **THEN** the first three follow the approved interval and `0.14.1` or newer fails with the existing typed compatibility error
