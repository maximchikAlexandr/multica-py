## Context

The planning base is SDK commit `b268e3bec0436fe51727fda50583344f57663284`, whose approved target is Multica `0.7.1` at commit `aec9b0b1699939a6d993da9ca2ebd2c62900a8e0`. The verified target is stable Multica `0.14.0`, release `466094981`, commit `3d2dbf62ad2030b0617ce0db2ba1d88496f94e69`. Binary help grows from `209` to `278` nodes, one node is removed, `39` nodes change, and all `196` supported response work items have a reviewed disposition.

The SDK already has one approved JSON contract, deterministic generation, direct resources plus command previews, frozen/open msgspec models, presence-aware private wires, shared typed-error decoding, and frozen table-driven cases. This change extends those seams rather than adding an architecture.

## Goals / Non-Goals

**Goals:**

- Deliver one direct `0.7.1` to `0.14.0` migration with exact release/source/binary provenance.
- Preserve older supported payload omission while exposing reviewed target semantics.
- Make blocker privacy/lifecycle, squad handoff, task document attribution, and rerun migration explicit and testable.
- Keep generated artifacts deterministic and verification reproducible from an exact revision.

**Non-Goals:**

- Publishing all newly discovered commands or delivering intermediate releases separately.
- Depending on unpublished lower-target planning branches.
- Generating public behavior from collector output, heuristics, or live evidence.
- Changing upstream Multica or adding a second generator, runner, graph cache, or model hierarchy.

## Decisions

### 1. Preserve one approved-contract lineage

`contracts/sdk-contract.json` SHALL remain the only production generator input. The implementation SHALL append exact `0.14.0` provenance, retain validated history and the current minimum, set maximum tested to `0.14.0`, and set the exclusive ceiling to `0.14.1`. Collector and audit files SHALL remain review-only and untracked.

### 2. Add blockers through existing issue seams

Issue decoding SHALL expose ordered `blocked_by` and `blocking` references plus privacy-safe `blocked_count`. Missing arrays SHALL decode empty; malformed explicit values SHALL fail. Hidden blockers SHALL affect count without synthesizing identity. Manual/stage references SHALL use an open kind value.

Mutations SHALL use existing eager/command pairs, typed issue references, shared transport/errors, and scoped invalidation. Local validation SHALL reject self-reference, malformed values, and over 100 references before spawning; cycle, cross-workspace, visibility, and lifecycle rejection SHALL remain authoritative typed CLI errors.

### 3. Replace legacy rerun without an alias

The public `issue rerun` operation SHALL be removed from contract, runtime, cases, exports, and docs. `issue rerun-task` SHALL be the sole successor with exact argv, presence, output, and typed-error behavior. A compatibility alias is rejected because upstream removed the command.

### 4. Review values narrowly and defer new families

Squad `handoff_mode` SHALL preserve closed `leader|direct` values; omission SHALL decode to `leader`, and unknown values SHALL fail typed decoding. Blocker/document kinds SHALL remain open where reviewed. Task document attribution SHALL extend existing task/run models without creating a document resource. Every new command other than `issue rerun-task` SHALL remain a recorded deferred or non-SDK disposition.

### 5. Preserve action-result and privacy boundaries

Delete operations SHALL retain `ActionResult[None]` despite upstream cleanup side effects. Models SHALL not infer inaccessible blocker/document identity from counts, errors, logs, or adjacent relationships. Existing redaction and malformed-success behavior SHALL remain shared.

### 6. Ponytail full gate before design

- Blockers are required by privacy/lifecycle acceptance; seams: `src/multica_py/entities/issues.py`, `resources/issues.py`, and `_internal/issue_wires.py`. Existing relations lack blocker kind/count semantics.
- Handoff mode is required by squad routing; seams: `entities/squads.py` and `resources/squads.py`. Existing squads lack the field and default policy.
- Task document attribution is required by run provenance/access; seams: `models/agents.py` and `_internal/agent_wires.py`. Existing wires cannot retain the fields.
- Rerun replacement is required by upstream removal; seams: issue resources and operation tables. Retention would execute a missing command.
- Contract/generator/tests/docs are required to keep the reviewed contract authoritative; their existing seams are sufficient.

Duplicate version adapters, a graph cache, generic inventory-generated public methods, a document resource, and a parallel test framework are omitted.

### 7. Use lower-level coverage plus focused live evidence

Contract mappings, presence/nullability/open values, deterministic rendering, and typed errors SHALL be proved by existing offline tables and CI. Live E2E SHALL be limited to real-backend behavior unavailable to fake CLI fixtures: hidden blocker count without identity leakage, one same-workspace cycle, handoff round-trip, task document attribution/access, and rerun-task replacement. Cross-workspace rejection stays lower-level because the SDK-observable assertion is typed propagation.

The existing `scripts/e2e/verify_multica_test.py` harness SHALL be extended; no second runner SHALL be created. It SHALL retain exact-SHA/version gates, sanitization, manifest, resource registry, nonzero failure, and failure-safe cleanup. The project context supplies one isolated `multica-test` profile/daemon and stand, but it does not supply a second test identity or an immutable document fixture. Those two inputs SHALL be explicit operator-provided parameters, not inferred resources. E2E-01P and E2E-03A/D SHALL remain blocked at fail-closed readiness until their required inputs are provided and proven; the package SHALL NOT claim those mandatory privacy/access scenarios are execution-ready. Scripts and safe fixture contracts belong in the GitHub repository; resolved stand coordinates, credentials, IDs, logs, diagnostics, hashes, and images SHALL be published only in Multica.

## Risks / Trade-offs

- Accumulated delta: require closed `278 + 1` command and `196/196` response registries before generation.
- Privacy/access regression: keep identity separate from counts and test both lower and live boundaries.
- Older omissions: use presence-aware wires and explicit absent/null/empty cases.
- Future values: keep only reviewed open fields open; closed handoff values fail typed decoding.
- Live leakage/flakiness: readiness gates, isolated profiles/data, sanitization, retained failure evidence, and test-owned cleanup.
- Parallel conflicts: common contract foundation precedes disjoint issue, squad/task, and remaining-mapping work.

## Migration Plan

1. Update and validate the approved contract and deterministic projection from pinned evidence.
2. Implement issue blocker/rerun, squad/task-run, and retained mapping changes on that foundation.
3. Extend lower-level cases, the existing live harness, documentation, migration notes, and package/release checks.
4. Run focused local checks within the automatic-test limit and longer suites in GitHub Actions on the published exact revision.
5. Independently verify the exact revision on the isolated stand, attach evidence, and stop before merge/release unless separately authorized.

Rollback is a normal revert before release. The SDK introduces no database migration.

## Open Questions

None. Public support, compatibility, enum policy, deferred candidates, and evidence boundaries are resolved.
