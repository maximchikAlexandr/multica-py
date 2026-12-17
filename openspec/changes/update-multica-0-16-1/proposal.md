## Why

The SDK's reviewed ceiling is Multica `0.7.1`, while stable Multica `0.16.1` expands the command inventory from 209 to 306 nodes and changes concrete sources behind 175 of 196 supported response work items. A direct, evidence-backed upgrade is required so the approved Python surface remains typed, deterministic, and explicit about compatibility instead of inheriting unreviewed upstream behavior.

## What Changes

- Pin the approved target to Multica `0.16.1` release `484593708` at commit `c0409c2666eeb36b8f8cad3ff52a5b09aa55f31b`, with verified archive, executable, and version identities, while retaining exact `0.7.1` baseline provenance.
- Close disposition for all 306 target CLI nodes plus removed `issue rerun`, and for all 196 supported response work items, with exact old/target source links and no pending item.
- Adapt only approved SDK operations whose command, destination, presence, constraint, response, error, or compatibility contract changed; retain byte-equal operations, remove obsolete `issue rerun` in favor of reviewed `issue rerun-task`, and defer every other added command, including `agent skills remove`, until separately approved.
- Preserve omission versus `None`/null/empty/zero/false semantics, forward-compatible open values, secret transport channels, typed errors, and blocker/stage/handoff/workflow fields.
- Generate solely from `contracts/sdk-contract.json`; extend existing table-driven unit, contract, component, packaging, CI, and prepared-target live coverage; update compatibility, migration, API, coverage, changelog, and release documentation.
- **BREAKING**: raise maximum-tested CLI to `0.16.1`, establish the next-release exclusive compatibility ceiling, and remove the public compatibility path for upstream `issue rerun` with migration to `issue rerun-task`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `upstream-contract`: Pin direct `0.7.1` to `0.16.1` provenance, complete command/response disposition, compatibility interval, reviewed mappings, and deterministic projection.
- `sdk-surface`: Adapt retained public operations and typed models to approved target behavior without automatic namespace expansion.
- `subprocess-transport`: Preserve exact argv, presence, secret-channel, timeout, error, and process behavior for adapted commands.
- `bound-resource-relations`: Preserve typed blocker, stage, handoff, workflow, and relation behavior across changed responses.
- `verification-and-release`: Require complete table-driven coverage, exact-revision CI and independent evidence, packaging, source-link, documentation, and release gates.

## Impact

- Approved contract and generated projection: `contracts/sdk-contract.json`, `src/multica_py/_generated/approved_sdk.py`, existing generator/validator code, source references, and compatibility checks.
- Existing resource methods, frozen models, decoders, validators, relation adapters, error mapping, and exports for retained supported operations; no automatic API expansion for the 98 added CLI nodes.
- Existing `ArgvCase`, `DecodeCase`, `CommandCase`, operation tables, contract/component fixtures, packaging checks, GitHub workflows, and `tests/live/test_smoke.py`; no new framework.
- Compatibility, migration, API, CLI coverage, service usage, changelog, contributing, packaging, and release documentation.
- No production implementation, evidence bundle, downloaded binary, or transient report is included in this planning change.

