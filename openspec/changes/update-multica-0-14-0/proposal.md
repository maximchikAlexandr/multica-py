## Why

The published SDK approves Multica `0.7.1`, while stable Multica `0.14.0` changes retained commands and response contracts used by SDK callers. A direct, evidence-backed upgrade is required without automatically promoting every newly discovered CLI command into the public Python API.

## What Changes

- Advance the approved target directly from Multica `0.7.1` to stable `0.14.0`, release `466094981`, commit `3d2dbf62ad2030b0617ce0db2ba1d88496f94e69`, with verified archive and Darwin arm64 executable provenance.
- Reconcile all `278` target binary-help nodes, the removed `issue rerun` node, and all `196` supported response work items against exact old/target source references.
- Add typed issue blocker projections and mutations, squad handoff mode, and task-run document attribution through existing resource/model/wire seams.
- **BREAKING** Remove obsolete public `issue rerun`; support `issue rerun-task` as the sole reviewed successor.
- Preserve existing public surfaces for retained operations and explicitly defer every other new command family, including workflow, view, inbox, quick-action, chat-wakeup, issue-status, and squad-brief commands.
- Regenerate production artifacts only from `contracts/sdk-contract.json`; extend table-driven unit, contract, component, live, documentation, packaging, and release verification.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `upstream-contract`: Pin the direct provenance, complete command/response dispositions, compatibility interval, and deterministic projection.
- `sdk-surface`: Add reviewed blocker, handoff, and task-run fields; remove legacy rerun; preserve omission, privacy, enum, and error behavior.
- `public-cli-parity`: Govern changed command mappings, the rerun replacement, deferred candidates, and exact transport vectors.
- `verification-and-release`: Require table-driven offline coverage, focused isolated live evidence, documentation, packaging, CI, and exact-revision proof.

## Impact

- Contract/generation: `contracts/sdk-contract.json`, `src/multica_py/_generated/approved_sdk.py`, `scripts/upstream_contract.py`, and existing checks.
- Runtime: issue, squad, task/run models and wires, resource adapters, exports, compatibility metadata, and typed errors.
- Verification: frozen operation/response cases, fake CLI fixtures, the existing focused E2E harness, CI jobs, source-link audit, package checks, and release documentation.
- No new runtime dependency, generator, transport, resource hierarchy, or public API for deferred command families.
