## ADDED Requirements

### Requirement: Adapted command mappings are source-traced
Every adapted positional argument and flag SHALL have reviewed source evidence and an approved destination of path, query, JSON body, header, multipart body, standard input, or local process control; matching names alone SHALL NOT establish a mapping.

#### Scenario: Complete argv and destination are asserted
- **WHEN** an adapted operation builds and runs its command
- **THEN** its canonical case SHALL assert the complete argv, transport method, standard input, timeout, execution mode, and result against the approved destination mapping

### Requirement: Presence-sensitive inputs preserve intent
Adapted create/update operations SHALL preserve approved distinctions among omitted, explicit `None`/null, empty string/container, zero, and false, using the existing unset sentinel where `None` has a distinct meaning.

#### Scenario: Omitted value emits nothing
- **WHEN** a presence-sensitive optional input is omitted
- **THEN** the generated command SHALL omit the corresponding flag/body field exactly as approved

#### Scenario: Explicit clear is transmitted
- **WHEN** the contract permits explicit null, empty, zero, or false to clear or replace a value
- **THEN** the generated command SHALL transmit that value through the approved channel and SHALL NOT collapse it to omission

#### Scenario: Invalid combination fails before execution
- **WHEN** inputs violate an approved requires, conflicts, exactly-one, at-least-one, required-together, range, or custom constraint
- **THEN** validation SHALL raise the existing typed validation error and SHALL NOT invoke the transport

### Requirement: Secret channels and redaction remain safe
Secret-bearing values SHALL use only their approved non-argv transport channel and SHALL be absent from command previews, exception text, debug output, committed fixtures, and published evidence.

#### Scenario: Secret is not present in argv
- **WHEN** an adapted secret-bearing operation is previewed or executed
- **THEN** complete argv and rendered diagnostics SHALL contain only the approved placeholder or non-secret reference and never the secret value

#### Scenario: Failure remains sanitized
- **WHEN** a secret-bearing operation fails in validation, spawn, timeout, or structured CLI handling
- **THEN** the raised error and captured evidence SHALL preserve useful non-secret diagnostics while redacting the secret

### Requirement: Generated command behavior is deterministic
Command signatures, validators, enums, mappings, and runtime metadata SHALL be rendered solely from the approved contract and SHALL be byte-identical across repeated renders on the same revision.

#### Scenario: Repeated render is stable
- **WHEN** the generator renders twice from the same approved contract
- **THEN** the second render SHALL produce no tracked diff and check mode SHALL report the projection current
