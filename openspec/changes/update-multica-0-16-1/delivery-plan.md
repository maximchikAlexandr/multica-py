## Delivery contract

- Change: `update-multica-0-16-1`
- Planning base: `b268e3bec0436fe51727fda50583344f57663284`
- Upstream baseline: Multica `0.7.1` at `aec9b0b1699939a6d993da9ca2ebd2c62900a8e0`
- Upstream target: Multica `0.16.1` release `484593708` at `c0409c2666eeb36b8f8cad3ff52a5b09aa55f31b`
- Estimate source of truth: root planning issue properties `Estimate, hours`, `Estimate min, hours`, and `Estimate max, hours`; numeric totals are intentionally absent here.
- Estimate basis: full remaining implementation for one experienced developer familiar with the stack, without AI acceleration. Confidence is medium and calibration is unavailable; uncertainty is driven by the breadth of semantic response adaptation and exact live-target readiness. The estimate permits DAG delivery, while actual parallelism is limited to the independent test and documentation work after runtime stabilization.
- Delivery mode: `dag`, permitted because `Estimate, hours` is above the topology threshold and stage 4 contains the independent write-safe siblings `WP-04-tests` and `WP-05-docs`.
- Planning authority: proposal, design, delta specs, and tasks in this change. Operational status and assignee state remain in Multica.

## Ponytail minimality record

The affected flow was traced through `contracts/sdk-contract.json`, `tools/upstream_contract`, `src/multica_py/_generated/approved_sdk.py`, resource command builders, `_internal` decoders/presence/error seams, frozen models/entities, shared `ArgvCase`/`DecodeCase`/`CommandCase` tables, `tests/live/test_smoke.py`, Makefile, and GitHub workflows. These seams are sufficient.

Required additions and unique risks are: approved contract rows for the closed 306-node/196-response review; generated and handwritten adaptations only where approved semantics differ; shared table rows and focused tests for wire/presence/secret/lifecycle risks; documentation/package/CI updates; and one focused packaged-SDK live walkthrough. New namespaces, a second contract/generator, version-specific clients, generic response maps, new test frameworks, and a second E2E runner are omitted because they add no distinct accepted behavior.

## E2E decision

`e2e_required=true`.

Lower-level checks can prove command construction, decoding, validation, generation, and packaging in isolation, but cannot prove the packaged SDK and exact `0.16.1` executable/profile interoperate after the direct multi-release jump. The minimal live scope reuses the project-described isolated `multica-test` profile/daemon/workspace and existing `tests/live/test_smoke.py`. It does not use the primary profile, direct HTTP, a new runner, or the private Odoo test repository.

Readiness SHALL verify exact product/package/test revisions, `multica-test version --output json` matching target version/commit, isolated daemon/profile/workspace, owned fixture prefix, existing live runner, cleanup permissions, and renderer availability when visible output requires images. Automated suites expected over ten minutes SHALL run unsplit in GitHub Actions on the published exact revision. Manual independent walkthrough is not subject to that automated-suite limit.

## Verification matrix

| Case ID | OpenSpec requirement / scenario | Gap and decision | Public boundary | Script / independent steps | CI disposition | Assertions | Artifacts / images |
|---|---|---|---|---|---|---|---|
| V161-01 | Exact provenance; closed 306-node and 196-response review; deterministic projection | Lower-level contract checks are sufficient | Approved contract and generated projection | No new local script. Run validate/render/check and source-link audit from fresh checkout; inspect repeated-render cleanliness and deferred `agent skills remove` | Extend existing `contract-check` job | Exact pins, counts, pending zero, unique dispositions, no generated public deferred method, byte stability | Command/exits, SHA and CI links in Multica; no image |
| V161-02 | Complete adapted argv, presence, constraints, secrets, and typed errors | Shared unit/component tables are sufficient and safer than live secrets | Public SDK eager/command methods and subprocess boundary | Extend existing `ArgvCase`/`CommandCase`; independent agent inspects full argv/stdin/timeout/no-call assertions and sanitized failures | Existing quality/types jobs | Omitted/null/empty/zero/false differ as approved; invalid combinations do not execute; secrets absent from argv/errors | Focused outputs and file/commit links in Multica; no image |
| V161-03 | Typed decoding, open values, lifecycle and relation behavior | Shared decode/component checks cover exhaustive variants; one live representative remains in V161-05 | Frozen models, decoders, bound/unbound resources | Extend `DecodeCase` and focused lifecycle/pagination/concurrency tests; independent inspection of blocker/stage/handoff/workflow and unknown-open cases | Existing quality job | Typed parity, precision, safe pagination termination, scoped cache replacement, legacy omission | Focused outputs and links; no image |
| V161-04 | Removed rerun migration, docs, package and clean import | Packaging and documentation checks are sufficient | Public exports, wheel/sdist, compatibility preflight | Build/install package in clean environment, import before CLI invocation, inspect metadata/`py.typed`/projection and migration docs | Extend packaging/release checks in CI | Removed method absent, successor documented, interval enforced, artifacts complete | Package/CI/commit links and exits; no image |
| V161-05 | Representative exact-target compatibility and structured failure | Real CLI/package interaction is the remaining E2E gap | Packaged SDK through `multica-test` against isolated prepared stand | Extend `tests/live/test_smoke.py`; independent agent separately creates/reads/updates an owned disposable resource, checks typed lifecycle fields and one approved failure, then cleans up | Extend existing live-smoke facility; no new framework | Exact CLI version/commit, typed results, presence behavior, expected typed failure, no secret exposure, cleanup complete | Actual text, calls, exits, resource IDs, revisions and cleanup in Multica. Baseline/candidate PNG only if visible output changed |
| V161-06 | Full quality/release and evidence publication | Consolidated exact-revision proof is required | GitHub CI and Multica | Verify remote SHA equality, CI jobs, evidence comment and attachment read-back | Existing jobs extended by implementation tasks | Local/remote/product/test/CI revisions reconcile; attachments readable; diagnostics untracked | CI/MR/commit/file links and conditional images in Multica |

## Scripts, fixtures, and independent actions

- Product repository: project GitHub repository. No separate test repository is required.
- Implementation SHALL extend existing test paths and `tests/live/test_smoke.py`; it SHALL NOT add a task-specific shell/Python runner unless the existing live entrypoint cannot express an approved case, in which event the specification requires revision.
- Fixtures SHALL use isolated workspace resources with a unique run prefix and `ExitStack`/equivalent failure-safe cleanup. Tester SHALL record created IDs before mutation and inspect deletion afterward.
- The independent walkthrough SHALL invoke public SDK calls from the built package, inspect returned model types and selected fields, and inspect system state via a separate public read. Re-running pytest alone is not the independent action.
- Baseline/candidate text and PNG are conditional on changed visible output. Capture SHALL use equivalent fixtures, fixed locale and width, explicit TTY/output mode, and a confirmed renderer on Mac. Redirected output SHALL not be described as terminal-rendered ANSI/progress evidence.
- Published evidence SHALL include product SHA, test-code SHA, package identity, CLI version/commit, commands/exits, assertions, CI links, cleanup, and image attachments where mandatory. Logs, JSON diagnostics, hashes, and images remain in Multica, not Git.
- Cleanup removes disposable stand data and processes owned by the verification run while preserving evidence branch, commits, CI, and links. Merge, branch deletion, and MR/PR closure require separate authorization.

## Work-package DAG

### Stage mapping

| WP | Stage | Direct dependencies | OpenSpec task coverage |
|---|---:|---|---|
| `WP-01-contract` | 1 | none | 1.1–1.6 |
| `WP-02-projection` | 2 | `WP-01-contract` | 2.1–2.3 |
| `WP-03-runtime` | 3 | `WP-02-projection` | 3.1–3.7 |
| `WP-04-tests` | 4 | `WP-03-runtime` | 4.1–4.4 |
| `WP-05-docs` | 4 | `WP-03-runtime` | 5.1 |
| `WP-06-release` | 5 | `WP-04-tests`, `WP-05-docs` | 4.5–4.6, 5.2–5.3 |
| `WP-07-evidence` | 6 | `WP-06-release` | 6.1–6.4 |

Stages are contiguous topological levels. Stage 4 is the single real parallel frontier: tests and documentation have non-conflicting primary write zones after the runtime contract stabilizes. Stage 3 contains only `WP-03-runtime`, which proceeds after the generated contract shape exists; stage 5 fans in after both stage-4 siblings before package/live/CI consolidation.

### WP-01-contract

- **Deliverable:** complete approved target contract with exact provenance, 306-node plus removed-node dispositions, 196 response records, mappings, constraints, policy, and validators.
- **Owned responsibility scope:** `contracts/sdk-contract.json`, contract schema/validator/source-link tooling and directly coupled contract fixtures/docs.
- **Critical shared files:** contract and validator tooling; downstream WPs treat generated contract shape as read-only.
- **Contract surface:** provenance, inventories, operation IDs, source URLs, destination/presence/constraint/enum/secret decisions, response actions, compatibility/removal policy.
- **DoD/evidence:** counts and pending-zero assertions pass; no deferred command promoted; contract-only focused checks and source-link audit pass.
- **Parallel safety:** foundation predecessor; no sibling writes these authorities.

### WP-02-projection

- **Deliverable:** deterministic generated projection and compatibility preflight matching the approved contract.
- **Owned responsibility scope:** generator/render path, `src/multica_py/_generated/approved_sdk.py`, compatibility boundary and directly coupled tests.
- **Critical shared files:** generated projection consumed read-only by runtime/test WPs.
- **Contract surface:** signatures, validators, values, response registry, compatibility interval, removed-operation metadata.
- **DoD/evidence:** two renders are byte-equal, check mode clean, compatibility cases pass, no transient evidence tracked.
- **Parallel safety:** predecessor because downstream implementation depends on stable generated interfaces.

### WP-03-runtime

- **Deliverable:** retained public SDK operations interoperate with approved `0.16.1` command/response contracts.
- **Owned responsibility scope:** affected resources, models, entities, `_internal` argv/wire/decoder/presence/error/relation seams, exports, and directly coupled focused tests.
- **Critical shared files:** public resources/models and shared internal adapters; stage-4 siblings do not modify them except directly coupled test fixtures owned by `WP-04`.
- **Contract surface:** eager/command parity, typed returns/errors, wire distinctions, secret channels, lifecycle/relation behavior.
- **DoD/evidence:** focused runtime and typing checks pass; no `Any`, generic fallback, hidden I/O, or deferred public namespace.
- **Parallel safety:** single owner for interdependent runtime seams avoids model/decoder conflicts.

### WP-04-tests

- **Deliverable:** exhaustive table-driven and focused regression coverage for approved behavior.
- **Owned responsibility scope:** unit/contract/component case tables, fixtures, completeness assertions, and focused risk tests; no product runtime or docs ownership.
- **Critical shared files:** shared test resource tables and test configuration.
- **Contract surface:** canonical operation coverage, argv/decode/error variants, generation/lifecycle/atomicity/concurrency/pagination risks.
- **DoD/evidence:** focused suites, collection/completeness assertions, Ruff, and tests mypy pass; repeated cases are rows rather than duplicate functions.
- **Parallel safety:** can run with `WP-05-docs`; test and documentation write zones do not overlap.

### WP-05-docs

- **Deliverable:** coherent direct-migration, API, coverage, service, changelog, contributor, packaging, release, and rollback documentation.
- **Owned responsibility scope:** documentation and release notes only, including directly coupled generated docs metadata if contract-owned output does not cover it.
- **Critical shared files:** public docs indices/changelog; no tests or runtime files.
- **Contract surface:** compatibility interval, approved/deferred/removed policy, presence/open-value behavior, rerun successor, commands and rollback.
- **DoD/evidence:** docs checks and link review pass; statements match exact contract and do not claim unrun evidence.
- **Parallel safety:** independent stage-4 sibling to `WP-04-tests` with disjoint writes.

### WP-06-release

- **Deliverable:** packaged exact revision with live-smoke/CI integration and all repository gates configured and passing or running on published SHA as required.
- **Owned responsibility scope:** `tests/live/test_smoke.py`, live fixtures, CI workflows, packaging/release configuration, and consolidated gate repairs not owned by completed predecessors.
- **Critical shared files:** GitHub workflows, package metadata, live tests, Makefile only when an existing target must be minimally extended.
- **Contract surface:** exact CLI/package compatibility, clean install, build artifacts, full offline/typing/lint/contract/package/live gates.
- **DoD/evidence:** wheel/sdist and clean import pass; focused local checks respect ten-minute rule; long suites run unsplit in CI; exact SHA is pushed normally.
- **Parallel safety:** fan-in after test/docs siblings so release integration cannot race their changes.

### WP-07-evidence

- **Deliverable:** independent exact-revision verification, sanitized Multica evidence, attachment read-back, and isolated cleanup.
- **Owned responsibility scope:** fresh checkout, independent public-boundary actions, Multica comments/attachments/read-back, and owned stand cleanup. Tester does not edit product, tests, fixtures, CI, or docs.
- **Critical shared files:** none in product repository; evidence remains external.
- **Contract surface:** exact revisions, packaged SDK walkthrough, typed assertions, conditional captures, cleanup.
- **DoD/evidence:** every matrix case has PASS/finding tied to exact revision; mandatory attachments are readable; created resources removed; branch/commits/CI preserved.
- **Parallel safety:** final independent successor with no repository write zone.

## Coverage reconciliation

Every task is owned exactly once: `WP-01` owns `1.1`–`1.6`; `WP-02` owns `2.1`–`2.3`; `WP-03` owns `3.1`–`3.7`; `WP-04` owns `4.1`–`4.4`; `WP-05` owns `5.1`; `WP-06` owns `4.5`, `4.6`, `5.2`, `5.3`; `WP-07` owns `6.1`–`6.4`. Directly related tests, fixtures, snapshots, docs, generated files, and support files belong to the owning WP unless assigned to an active sibling above.

