## 1. Approved contract foundation

- [ ] 1.1 Update `contracts/sdk-contract.json` with exact `0.14.0` provenance, retained compatibility floor, maximum-tested `0.14.0`, exclusive `0.14.1` ceiling, and exact old/target source links.
- [ ] 1.2 Close dispositions for all `278` target command nodes and removed `issue rerun`, including args, flags, defaults, aliases, presence, constraints, and approved/deferred mappings.
- [ ] 1.3 Close all `196` response work items with shape, nullability, omission, pagination, privacy, error, SDK, test, and documentation decisions.
- [ ] 1.4 Extend existing contract validation/generation only where approved fields require it, then regenerate tracked runtime solely from the approved contract.

## 2. Issue blockers and rerun replacement

- [ ] 2.1 Add presence-aware blocker wire/public models for `blocked_by`, `blocking`, `blocked_count`, and open reference kind, preserving older omission and hidden-count privacy.
- [ ] 2.2 Add eager/command blocker mutations and bound relations through existing issue seams, with local self/type/blank/max-100 validation, authoritative typed errors, and scoped invalidation.
- [ ] 2.3 Remove public `issue rerun` and implement `issue rerun-task` exact signatures, presence behavior, result decoding, exports, and migration boundary.
- [ ] 2.4 Extend frozen unit/contract/component/type cases for positive, negative, omission/null/empty, manual/stage/unknown, hidden-count, cycle/cross-workspace/max-100, rerun, privacy, and typed-error behavior.

## 3. Squad handoff and task document attribution

- [ ] 3.1 Add squad `handoff_mode` to approved models and create/update/get/list adapters with closed `leader|direct`, legacy omission defaulting to `leader`, and typed rejection of unknown values.
- [ ] 3.2 Add task-run document identity, kind, and actor/source attribution through existing private wires and public task/run models without a document resource or inaccessible metadata leakage.
- [ ] 3.3 Preserve delete `ActionResult[None]` and shared redaction/error behavior for reviewed cleanup/access deltas.
- [ ] 3.4 Extend frozen unit/contract/component/type tables for handoff known/unknown/omitted values, task document nullability/omission/access, delete side effects, and malformed payloads.

## 4. Retained command and response adaptation

- [ ] 4.1 Apply every remaining approved `adapt`, `retain`, `support`, `remove`, `defer`, and `not_sdk_surface` decision without adding deferred public commands.
- [ ] 4.2 Update canonical operation cases, response fixtures, fingerprints, completeness assertions, and source refs so contract, runtime, tests, and docs have exact set equality.
- [ ] 4.3 Add rows for every changed presence/constraint/response/error semantic, including pagination and unknown open values, without parallel case hierarchies.

## 5. Verification implementation

- [ ] 5.1 Extend `scripts/e2e/verify_multica_test.py` and existing unit fixtures with case selection, parameterized declared stand/profile/daemon bindings, optional operator-provided second-identity support, and optional operator-provided read-only document-fixture inputs; retain current gates, sanitizer, manifest, resource registry, and cleanup, and fail readiness for E2E-01P or E2E-03A/D when their material inputs are absent.
- [ ] 5.2 Extend existing CI tests/fixtures for mappings, deterministic generation, source links, privacy, compatibility, packaging, and live-test collection exclusion; add no CI framework.
- [ ] 5.3 Run focused offline checks and repository gates within the local automatic-test limit; move longer suites to existing GitHub Actions on the published exact revision and record commands/exits.

## 6. Documentation and migration

- [ ] 6.1 Update README, API, compatibility, CLI coverage, migration, changelog, and release docs for direct `0.7.1→0.14.0`, blocker privacy, handoff, task attribution, rerun-task migration, deferred commands, and value policy.
- [ ] 6.2 Update typed examples/fixtures and release/package metadata without unsupported commands, private stand coordinates, or generated evidence.

## 7. Independent exact-revision evidence

- [ ] 7.1 Publish normally, verify remote SHA equality, and prove readiness for the declared isolated project stand, single dedicated `multica-test` profile/daemon and data namespace, and capture renderer; record E2E-01P and E2E-03A/D as blocked unless the operator separately provides and proves their missing second identity/document fixture inputs.
- [ ] 7.2 Have an independent Tester run the focused script and a separate public-SDK walkthrough, capture normalized text plus genuine baseline/candidate PNGs for changed read output, and retain failed diagnostics without claiming PASS.
- [ ] 7.3 Attach sanitized commands, exits, assertions, hashes/revisions, GitHub branch/commit/file links, an optional GitHub PR link only when a PR exists, images, blocked-input findings, and cleanup result to Multica with read-back; preserve the evidence branch/commits and any PR, and do not merge, close, or delete them without authorization.
