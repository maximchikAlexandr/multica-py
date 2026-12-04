## MODIFIED Requirements

### Requirement: Issue blockers preserve identity, kind, count, and privacy

Issue values SHALL expose ordered blocker relationships, open reference kind, and server count without manufacturing invisible identities.

#### Scenario: Visible blocker collections decode

- **WHEN** payloads contain empty or populated `blocked_by` and `blocking` arrays with `manual`, `stage`, or future kind values
- **THEN** immutable bound references preserve order, identity, open kind, and client without hydration

#### Scenario: Older omission remains compatible

- **WHEN** an older payload omits blocker arrays, count, or kind
- **THEN** collections decode empty, metadata uses documented defaults, and unrelated fields remain unchanged

#### Scenario: Hidden blockers do not leak

- **WHEN** count exceeds visible `blocked_by`
- **THEN** count is preserved and representations, errors, logs, and traversal expose no synthesized hidden identity

#### Scenario: Malformed blocker payload fails typed decoding

- **WHEN** blocker arrays, identities, counts, or kinds have invalid shape
- **THEN** existing output-shape error is raised and no partial issue is returned

### Requirement: Issue blocker mutations enforce local and authoritative constraints

Issue resources and bound entities SHALL provide matching eager/command add/remove operations through existing execution options.

#### Scenario: Valid mutation has exact transport and invalidation

- **WHEN** a caller adds or removes a distinct visible blocker
- **THEN** preview/eager calls use exact argv, return approved shape, and invalidate only affected relation state

#### Scenario: Local failures avoid transport

- **WHEN** self, blank/malformed, wrong entity type, or more than 100 references are supplied
- **THEN** `TypeError` or `ValueError` occurs before subprocess execution

#### Scenario: Authoritative graph failures remain typed

- **WHEN** CLI rejects a cycle, cross-workspace, closed, hidden, or other lifecycle constraint
- **THEN** shared typed CLI error preserves redacted status/code/message and no mutation is cached

### Requirement: Removed issue rerun has one migration target

The SDK SHALL remove legacy `issue rerun` and support `issue rerun-task` as its sole successor.

#### Scenario: Replacement executes exact target command

- **WHEN** rerun-task is previewed/executed with each approved presence combination
- **THEN** argv, stdin, timeout, model, and errors match the approved contract

#### Scenario: Legacy surface is absent

- **WHEN** symbols, resources, inventories, cases, docs, and type fixtures are scanned
- **THEN** no callable legacy alias remains and migration docs point to rerun-task

### Requirement: Squad handoff mode follows reviewed closed policy

Squad payloads and create/update operations SHALL preserve `leader|direct`; older omission SHALL default to `leader`.

#### Scenario: Known modes round-trip

- **WHEN** create, update, get, or list returns `leader` or `direct`
- **THEN** the public squad preserves mode and exact presence semantics

#### Scenario: Omitted and unknown modes follow reviewed policy

- **WHEN** mode is omitted or unreviewed
- **THEN** omission decodes `leader` and unreviewed values raise the typed output-shape error

### Requirement: Task-run document attribution remains typed and access-safe

Existing task/run models SHALL decode approved document attribution without a public document resource or access bypass.

#### Scenario: Accessible attribution decodes

- **WHEN** task/run payload contains document identity, kind, and actor/source attribution
- **THEN** exact identity, open kind, nullability, and omission are preserved

#### Scenario: Inaccessible document does not leak

- **WHEN** caller lacks document access
- **THEN** SDK preserves omission or typed error and infers no title, owner, content, or URL

### Requirement: Retained responses remain backward and forward decodable

Changed approved responses SHALL preserve names, types, nullability, omission, pagination, privacy, and standard errors.

#### Scenario: Presence matrix is complete

- **WHEN** fixtures exercise omitted, null, empty, populated, false, zero, and allowed unknown values
- **THEN** each row produces the approved model or typed failure without incompatible coercion
