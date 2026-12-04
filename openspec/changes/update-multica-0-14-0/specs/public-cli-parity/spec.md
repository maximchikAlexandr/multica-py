## MODIFIED Requirements

### Requirement: Reviewed target commands govern public parity

Every approved retained, adapted, supported, removed, deferred, or non-SDK command SHALL have an explicit disposition; public methods SHALL exist only for approved operations.

#### Scenario: Changed command mappings are exact

- **WHEN** canonical cases preview and execute each approved changed command
- **THEN** positional args, flags, order, defaults, aliases, omission/explicit values, constraints, mode, stdin, timeout, and decoder equal the approved target mapping

#### Scenario: Deferred commands stay non-public

- **WHEN** exports, resources, generated inventories, docs, and operation tables are inspected
- **THEN** workflow, view, inbox, quick-action, chat-wakeup, issue-status, squad-brief, and every other deferred family have no public SDK method while dispositions remain recorded

#### Scenario: Retained commands do not drift

- **WHEN** help-identical approved nodes and unchanged response rows are checked
- **THEN** canonical vectors, signatures, and regression fixtures remain stable except for reviewed compatibility metadata

### Requirement: Update-style presence is explicit

Approved update operations SHALL distinguish omission from explicit empty, false, zero, and null whenever upstream semantics differ.

#### Scenario: Omission and explicit values produce distinct plans

- **WHEN** a changed operation is called with omission and each meaningful explicit value
- **THEN** preview emits exact distinct behavior and invalid combinations fail locally or with the documented typed CLI error

### Requirement: Public operation inventory is closed

The approved contract, generated projection, public methods, canonical cases, response fixtures, and docs SHALL agree exactly.

#### Scenario: Inventory mismatch fails offline

- **WHEN** approval, public methods, canonical vectors, removed methods, or duplicate vectors disagree
- **THEN** the offline contract gate fails with the mismatched operation identity
