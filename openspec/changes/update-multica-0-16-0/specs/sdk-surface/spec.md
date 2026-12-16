## ADDED Requirements

### Requirement: Approved operations adapt without automatic surface expansion
The SDK SHALL adapt every retained approved operation whose `0.16.0` command, input, response, error, or compatibility contract changed, retain byte-equal operations, and SHALL NOT expose newly added upstream commands without an explicit approved operation record.

#### Scenario: Approved changed operation resolves
- **WHEN** an approved operation is discovered from the generated contract
- **THEN** its public symbol, normalized signature, eager/command pair, return model, and canonical case SHALL resolve exactly once

#### Scenario: Deferred namespace is absent
- **WHEN** public resources and exports are inspected
- **THEN** deferred `doc`, `environment`, `inbox`, `issue-status`, `quick-action`, `view`, `workflow`, and chat-wakeup commands SHALL NOT appear solely because upstream added them

### Requirement: Response decoding preserves wire distinctions
Typed models and decoders SHALL preserve documented field names, envelopes, pagination, timestamp and numeric precision, omission, nullability, empty containers, false/zero values, and upstream-owned open values for every adapted response.

#### Scenario: Omitted and null remain distinct
- **WHEN** an adapted response omits an optional field and a comparison fixture explicitly returns null
- **THEN** the decoder SHALL apply the approved omission default and null mapping without treating the two payloads as interchangeable where the contract distinguishes them

#### Scenario: Unknown open value decodes
- **WHEN** an upstream-owned open enum-like field contains an unknown future string
- **THEN** the typed response SHALL preserve the value without rejecting the complete response

#### Scenario: Numeric and timestamp values do not lose precision
- **WHEN** adapted responses contain boundary numeric values or RFC3339 timestamps
- **THEN** decoding SHALL preserve the approved integer/decimal and timezone-aware timestamp semantics

### Requirement: Lifecycle and relation fields remain typed
Issue, project, agent, autopilot, runtime, wakeup, workflow, and related response models SHALL preserve approved blocker, stage, handoff, workflow, parent, assignee, pagination, task, and error fields through bound and unbound resource paths.

#### Scenario: Issue lifecycle payload round-trips
- **WHEN** an issue payload contains blocker, stage, handoff, workflow, parent, and assignee data
- **THEN** eager, command, bound, list, and get paths SHALL expose the same approved typed values without hidden I/O or field loss

#### Scenario: Legacy compact payload remains decodable
- **WHEN** a baseline-compatible payload omits fields introduced after `0.7.1`
- **THEN** the SDK SHALL decode it using approved optional defaults and SHALL NOT fabricate identifiers or lifecycle state

### Requirement: Typed errors remain stable
The SDK SHALL map approved `0.16.0` failure envelopes and process failures to existing typed error boundaries while preserving status, code, message, details, stderr/redaction policy, and retry-relevant data.

#### Scenario: Structured CLI failure is decoded
- **WHEN** an adapted operation returns an approved structured error envelope
- **THEN** the SDK SHALL raise the matching typed error with preserved non-secret fields

#### Scenario: Unknown error code remains observable
- **WHEN** the target returns an unrecognized error code in the standard envelope
- **THEN** the SDK SHALL preserve the code and details through the open typed error path rather than fail decoding
