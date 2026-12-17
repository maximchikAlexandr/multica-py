## ADDED Requirements

### Requirement: Changed relations preserve resource semantics
Relations affected by `0.16.1` response changes SHALL continue to use existing pagination, mapping, cache, refresh, invalidation, and bounded-prefetch strategies with typed immutable results.

#### Scenario: Bound and unbound paths agree
- **WHEN** the same approved relation is loaded through a client resource and a bound entity
- **THEN** both paths SHALL use the approved operation and return equivalent typed immutable values

#### Scenario: Pagination terminates safely
- **WHEN** a page is empty, repeats continuation, omits continuation state, or returns malformed continuation state
- **THEN** loading SHALL terminate or raise approved typed error within bounded calls and SHALL NOT cache partial data as complete

### Requirement: Issue blocker and stage topology remains exact
Issue relations and models SHALL preserve direct blocker IDs, blocked-by lists, stage values, parent identity, and handoff/workflow fields without inferring transitive edges or status from stage.

#### Scenario: Direct blockers decode without transitive expansion
- **WHEN** an issue response contains direct blockers and a stage
- **THEN** the SDK SHALL expose exactly returned direct blockers and stage and SHALL NOT synthesize topology or status

#### Scenario: Omitted stage remains absent
- **WHEN** a baseline-compatible or single-work-package payload omits stage
- **THEN** the SDK SHALL preserve absence rather than defaulting to a numbered stage

### Requirement: Mutation replacement remains scoped
Changed mutation responses SHALL invalidate or replace only state governed by the approved operation, preserving unrelated fields and prior complete state when mutation fails.

#### Scenario: Successful partial update preserves unrelated fields
- **WHEN** an approved partial update changes one field and returns a target response
- **THEN** the immutable result SHALL contain the changed field and preserve unrelated authoritative fields

#### Scenario: Failed refresh preserves prior complete state
- **WHEN** refresh or mutation fails before authoritative replacement is decoded
- **THEN** the previous complete cached value SHALL remain and no partial target payload SHALL replace it

### Requirement: Concurrency does not cross entity boundaries
Concurrent relation loads and partial updates SHALL keep per-entity cache, lock, and invalidation state isolated and SHALL NOT lose unrelated successful updates.

#### Scenario: Concurrent entity access remains isolated
- **WHEN** two entities or independent relation keys are loaded or updated concurrently
- **THEN** each result SHALL reflect its own approved calls and no cache or field state SHALL leak

