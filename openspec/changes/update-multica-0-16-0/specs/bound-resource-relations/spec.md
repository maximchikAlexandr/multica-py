## ADDED Requirements

### Requirement: Changed relations preserve resource semantics
Relations affected by `0.16.0` response changes SHALL continue to use their existing unpaged, offset, cursor/query, aggregate-envelope, mapping, cache, refresh, invalidation, and bounded-prefetch strategies with typed immutable results.

#### Scenario: Bound and unbound paths agree
- **WHEN** the same approved relation is loaded through a client resource and a bound entity
- **THEN** both paths SHALL use the approved operation and SHALL return equivalent typed immutable values

#### Scenario: Pagination terminates safely
- **WHEN** a target page is empty, repeats a cursor/offset, omits continuation state, or returns malformed continuation state
- **THEN** relation loading SHALL terminate or raise the approved typed error within the bounded call count and SHALL NOT cache a partial result as complete

### Requirement: Issue blocker and stage topology remains exact
Issue relations and models SHALL preserve direct blocker IDs, blocked-by lists, stage values, parent identity, and handoff/workflow fields without inferring transitive dependency edges or status from stage.

#### Scenario: Direct blockers decode without transitive expansion
- **WHEN** an issue response contains direct blockers and a stage
- **THEN** the SDK SHALL expose exactly the returned direct blockers and stage and SHALL NOT synthesize transitive blockers or workflow status

#### Scenario: Omitted stage remains absent
- **WHEN** a baseline-compatible or single-work-package issue payload omits stage
- **THEN** the SDK SHALL preserve absence rather than defaulting to a numbered stage

### Requirement: Mutation invalidation and atomic replacement remain scoped
Changed mutation responses SHALL invalidate or replace only the relation/entity state governed by the approved operation, preserving unrelated fields and prior complete state when a mutation fails.

#### Scenario: Successful partial update preserves unrelated fields
- **WHEN** an approved partial update changes one field and returns a target response
- **THEN** the resulting immutable entity SHALL contain the changed field and preserve unrelated approved fields from the authoritative response

#### Scenario: Failed refresh preserves prior complete state
- **WHEN** a refresh or mutation fails before an authoritative replacement is decoded
- **THEN** the previously complete cached value SHALL remain available and no partial target payload SHALL replace it

### Requirement: Concurrency does not cross entity boundaries
Concurrent relation loads and partial updates SHALL keep per-entity cache, lock, and invalidation state isolated and SHALL not lose unrelated successful updates.

#### Scenario: Concurrent entity access remains isolated
- **WHEN** two entities or two independent relation keys are loaded or updated concurrently
- **THEN** each result SHALL reflect its own approved calls and no cache or field state SHALL leak between them
