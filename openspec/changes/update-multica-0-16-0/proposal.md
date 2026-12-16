## Why

The SDK's reviewed ceiling is Multica `0.7.1`, while stable Multica `0.16.0` changes the command inventory from 209 to 305 nodes and changes concrete sources behind 175 of 196 supported response entrypoints. A direct, evidence-backed upgrade is required so the approved Python surface remains typed, deterministic, and explicit about compatibility rather than inheriting unreviewed upstream behavior.

## What Changes

- Pin the approved target to Multica `0.16.0` release `482872918` at commit `122478446817690efd8a94fa4af77927ed048be3`, with the verified archive, executable, and version identities, while retaining the exact `0.7.1` baseline.
- Close disposition for all 305 target CLI nodes plus removed `issue rerun`, and for all 196 supported response work items, with exact old/target source links and no pending review item.
- Adapt only already-approved SDK operations whose command, mapping, presence, constraint, response, error, or compatibility contract changed; retain byte-equal operations, remove the obsolete `issue rerun` mapping in favor of the reviewed successor, and defer every other new upstream command until separately approved.
- Preserve omission versus `None`/null/empty/zero/false semantics, forward-compatible open values, secret transport channels, typed errors, blocker/stage/handoff/workflow fields, and deterministic generation solely from `contracts/sdk-contract.json`.
- Extend existing table-driven unit, contract, component, packaging, and CI coverage; update compatibility, migration, API, coverage, changelog, and release documentation; keep collected evidence and transient renders untracked.
- **BREAKING**: raise the maximum-tested CLI to `0.16.0`, establish the next-release exclusive compatibility ceiling, and remove the public compatibility path for upstream `issue rerun` where the approved migration is `issue rerun-task`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `upstream-contract`: Pin the direct `0.7.1` to `0.16.0` provenance, complete command/response disposition, compatibility interval, reviewed mappings, and deterministic projection.
- `sdk-surface`: Adapt retained public operations and typed models to approved `0.16.0` request/response behavior while excluding unapproved new upstream namespaces.
- `subprocess-transport`: Preserve exact argv, presence, secret-channel, timeout, error, and process behavior for every adapted command.
- `bound-resource-relations`: Preserve typed blocker, stage, handoff, workflow, and relation behavior across changed issue/project/agent/autopilot responses.
- `verification-and-release`: Require complete table-driven positive/negative coverage, exact-revision CI and independent evidence, documentation, packaging, source-link, and release gates.

## Impact

- Approved contract and generated projection: `contracts/sdk-contract.json`, `src/multica_py/_generated/approved_sdk.py`, existing generator/validator code, source references, and compatibility checks.
- Existing resource methods, frozen models, decoders, validators, relation adapters, error mapping, and exports for the retained 196 response work items; no automatic public API expansion for the 97 new CLI nodes.
- Existing `ArgvCase`, `DecodeCase`, `CommandCase`, operation tables, contract/component fixtures, packaging checks, and GitHub workflows; no new test framework.
- Compatibility, migration, API, CLI coverage, service usage, changelog, contributing, packaging, and release documentation.
- No production implementation, evidence bundle, downloaded binary, or transient report is included in this planning change.
