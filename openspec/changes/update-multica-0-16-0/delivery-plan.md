# Delivery Plan: update-multica-0-16-0

## Delivery Contract

- Planning issue: `MYL-678`
- Approved base: `b268e3bec0436fe51727fda50583344f57663284`
- Branch: `feat/MYL-678-update-multica-0.16.0`
- OpenSpec change: `update-multica-0-16-0`
- Target repository: `https://github.com/maximchikAlexandr/multica-py`
- Target Multica: stable `0.16.0`, release `482872918`, source commit `122478446817690efd8a94fa4af77927ed048be3`
- Estimate source of truth: the planning issue custom properties `Estimate, hours`, `Estimate min, hours`, and `Estimate max, hours`; numeric totals SHALL NOT be duplicated here.
- Planning artifacts are authoritative for scope. This file compiles their implementation and verification ownership without changing requirements.

## Minimality Gate (`ponytail full`)

| Required addition | Unique requirement or risk | Existing seam | Why the seam alone is insufficient |
|---|---|---|---|
| Approved contract delta | Complete 305-node/196-response disposition and exact provenance | `contracts/sdk-contract.json`; `tools/upstream_contract` | The seam exists, but its current data and validation stop at `0.7.1`. |
| Generated/runtime adaptation | Approved command, presence, response, error, and compatibility changes | `src/multica_py/_generated/approved_sdk.py`; resource builders/decoders | Existing generated/runtime code cannot represent target differences until the approved contract and directly affected handwritten adapters change. |
| Shared and focused verification | Omission/null/open-value/secret/lifecycle/error and removal migration risks | `ArgvCase`, `DecodeCase`, `CommandCase`, canonical operation tables, pytest layers | Existing cases prove the baseline, not the reviewed `0.16.0` mappings and boundaries. |
| Prepared-target smoke | Packaged SDK and exact target executable/profile integration | `tests/live/test_smoke.py`; `.github/workflows/live-smoke.yml` | Lower-level tests cannot prove the packaged client invokes and decodes the verified target binary in an isolated real profile. |
| Documentation/package release | Direct migration, compatibility, removal, wheel/sdist correctness | Existing docs, packaging tests, release workflow | Baseline text and package assertions do not describe or prove the new target. |

No additional API namespace, version-specific client, generator, contract store, test framework, evidence repository, or E2E runner is justified. The 97 new CLI nodes remain deferred unless the OpenSpec explicitly approves them.

## E2E Decision

`e2e_required=true`.

The target is a direct multi-release CLI compatibility jump that changes real command inventory, concrete sources behind most supported responses, presence/secret-sensitive inputs, lifecycle fields, typed errors, and packaging compatibility. Unit/contract/component checks remain primary and cover the full matrix, but they cannot alone prove that the built SDK invokes and decodes the exact verified `0.16.0` executable through an isolated authenticated profile. The live scope is therefore limited to representative retained public paths and reuses the existing live smoke infrastructure.

The Tester SHALL use an isolated checkout of `https://github.com/maximchikAlexandr/multica-py`, the project-provided `multica-test` profile and daemon, and the isolated test workspace. Private hostnames, credentials, personal data, and profile contents SHALL NOT enter Git or public logs. The Tester SHALL NOT use the primary Multica profile, daemon, containers, or workspace.

## Verification Matrix

| Case ID | OpenSpec requirement/scenario | Verification gap / local E2E decision | Public boundary | Script / command | Independent Tester steps | CI disposition | Assertions | Artifacts / images |
|---|---|---|---|---|---|---|---|---|
| V160-01 | Exact provenance; closed 305-node and 196-response review; deterministic projection | Lower-level check sufficient; no live case | Approved contract/generator | `uv run python scripts/upstream_contract.py validate --approved contracts/sdk-contract.json --source-checkout <PINNED_SOURCE>`; render/check; source-link audit | Inspect pins and disposition counts, render twice in a fresh checkout, compare tracked diff | Extend existing contract/offline job | Exact identities; unique closed inventories; pending zero; byte-identical repeat render; clean check | Commands, exits, exact SHA, CI/file links in Multica; no image |
| V160-02 | Approved surface only; removed `issue rerun`; deferred namespaces absent | Lower-level check sufficient | Python public symbols and canonical cases | Focused canonical/public-surface pytest selection | Compare generated operations, public discovery, canonical rows, removed method, and deferred namespaces | Existing offline CI with updated rows | One canonical row per supported method; no removed/deferred method; eager/command signature equality | Focused output and links in Multica; no image |
| V160-03 | Presence, constraints, complete argv, and secret-channel/redaction behavior | Lower-level check sufficient; live secrets would add exposure without additional semantic proof | Resource command preview and fake CLI component boundary | Focused unit/component pytest selection over `ArgvCase`/`CommandCase` | Inspect omitted/null/empty/false cases; invoke one valid and one invalid fake-CLI case; inspect redacted diagnostics | Existing offline CI with updated fixtures | Exact argv/method/stdin/timeout; invalid input makes zero transport calls; no secret in argv/output | Sanitized command/output and file links; no image |
| V160-04 | Typed response, open values, lifecycle fields, relation isolation/termination | Lower-level matrix plus one representative live read flow | Public SDK issue/project/agent/autopilot/resource reads | Focused decode/relation pytest selection; existing `tests/live/test_smoke.py` entry command | On candidate package, read prepared uniquely owned resources through public SDK; inspect blocker/stage/handoff/workflow and an unknown/open field fixture separately | Extend existing offline and `live-smoke` jobs | Typed values preserved; omission differs from null where specified; pagination bounded; no cache leakage | Typed assertion summary, IDs, commands, exits, CI links; image only if visible output changed |
| V160-05 | Packaged exact-target compatibility and retained mutation flow | Local E2E required | Built wheel + exact `multica-test` CLI/profile | Existing live-smoke entry command against candidate wheel | Verify target version/commit; create/update/get/list one uniquely named disposable resource through public SDK; compare typed result; clean it | Extend existing `live-smoke` job; do not add a runner | Candidate wheel imports; exact target used; mutation and read agree; cleanup succeeds; no primary profile access | Package SHA, product SHA, created IDs, commands/exits, CI/MR links; conditional before/after text+PNG |
| V160-06 | Structured validation/CLI error remains typed and sanitized | Local E2E required for one target-owned error envelope | Public SDK invalid/conflicting action through exact CLI | Existing live-smoke entry with one focused negative case | Submit approved non-destructive invalid/conflicting input; inspect typed error; confirm no resource mutation | Extend existing `live-smoke` job | Expected type/code/status/details; secret-free output; zero unintended mutation | Sanitized error text, command/exit, revision links; no decorative image |
| V160-07 | Packaging, clean import, release docs, rollback | Lower-level/package/CI sufficient | Wheel/sdist and docs | Existing package/release commands and workflow | Install wheel in clean environment, import before CLI invocation, inspect metadata/`py.typed`/generated projection and migration docs | Extend package/release jobs | Build/check/import pass; docs state direct migration, compatibility, deferred/removal policy, rollback | Package/job/file links and exits; no image |

## Scripts, Fixtures, and Readiness

- Implementation-owned automated coverage stays in the existing test destinations: shared case tables under `tests/unit/resources/` and `tests/component/resources/cases.py`, focused tests in the existing unit/contract/component/packaging modules, and representative real-boundary checks in `tests/live/test_smoke.py`.
- The live entry command SHALL use the repository's existing documented live-smoke invocation and `.github/workflows/live-smoke.yml`; implementation SHALL NOT introduce a task-specific shell/Python runner or duplicate validator.
- Fixtures SHALL use uniquely prefixed disposable resources and the existing shared factories/identity fixtures. They SHALL record created IDs for failure-safe cleanup and SHALL never rely on personal or production data.
- Before a live attempt, the Tester SHALL verify: candidate product SHA and clean checkout; candidate package/test SHA; exact Multica version/commit; isolated `multica-test` profile/daemon/workspace; required auth without printing it; free bindings; fixture ownership; focused offline/contract/packaging results; and cleanup commands.
- Automated suites expected to exceed ten minutes SHALL run unsplit in GitHub Actions on the published exact revision. If a local automated run reaches ten minutes, only that run's owned test process is stopped and the result is recorded. Manual Tester walkthroughs are not subject to that automated-suite limit.
- A failed live case SHALL preserve diagnostics and return to deterministic lower-level repair before another live attempt. A PASS remains valid only for the same product revision and material fixtures; a new revision requires case-level impact assessment.

## Independent Tester Walkthrough

1. Check out the published candidate revision independently and prove local SHA equals remote SHA.
2. Read the accepted OpenSpec and map each matrix row to final tests, fixtures, and CI jobs; do not edit implementation tests.
3. Run focused contract/generation, public-surface, command/presence/secret, decode/relation, and packaging checks. Record commands and exits without publishing environment dumps.
4. Pass the live readiness gate, then install the candidate wheel and verify `multica-test version --output json` reports exact `0.16.0`/target commit.
5. Execute V160-04 through V160-06 through public SDK calls only. Do not call backend HTTP directly and do not use the primary profile/daemon/workspace.
6. Inspect typed return values and state independently from pytest output, including the created resource through a separate public read action. A second invocation of the same automated test is not the independent walkthrough.
7. Clean only created resources and confirm they are absent. Preserve the evidence branch/MR/commits; do not merge, close, or delete them without separate authorization.
8. Post the final evidence comment in Multica with MR/commit/file/CI links, product/package/test revisions, commands/exits, assertions, created IDs, cleanup outcome, and required attachments; read the comment and attachment list back.

## Image Contract

No image is required for unchanged internal/generated behavior or SDK return objects. For any adapted operation whose human-facing CLI table, read output, log, progress display, or final summary actually changes, completion requires genuine baseline and candidate captures:

- baseline text: `v160-<case>-baseline.txt` from exact `0.7.1` with the equivalent fixture;
- candidate text: `v160-<case>-candidate.txt` from exact `0.16.0`;
- PNGs: `v160-<case>-baseline.png` and `v160-<case>-candidate.png`;
- fixed locale, terminal width, output mode, equivalent fixture, and reset between revisions;
- a confirmed renderer available before the live attempt, with ANSI/TTY/progress limitations recorded honestly.

Rendered captured text SHALL be labelled as a render, not a terminal screenshot. Missing baseline, renderer, or mandatory capture blocks that visual assertion. Images and source text are attached only in Multica and are never committed.

## Evidence and Cleanup Contract

- GitHub retains only normal development results: implementation/tests/fixtures, required generated code/docs, and real commits produced by the verified Git utility. Functional result and test changes use separate commits only when the implementation workflow produces a meaningful separate result.
- Multica retains commands, exit codes, actual logs/output, diagnostic JSON, hashes/SHA, provenance, assertions, CI/MR/commit/file links, created IDs, cleanup status, and images. Read-back is mandatory.
- Evidence SHALL identify product revision separately from test/evidence revision. Sanitization removes credentials, private URLs/hostnames, personal data, tokens, and profile contents.
- Cleanup removes the isolated stand resources created by the cases and transient local evidence, but preserves the evidence MR/branch/commits. No automatic merge, MR close, or branch deletion is authorized.

## Estimate Interpretation

The authoritative weighted, optimistic, and pessimistic totals are stored only in the planning issue properties named above. The threshold property places this change in the `dag` delivery mode. Confidence is **medium** and calibration is **uncalibrated** for one experienced developer familiar with the Python SDK stack, without AI acceleration. Tests were not run for the estimate.

The evidence base is the complete OpenSpec package, base revision, the 42k-line approved contract, generated projection, existing contract/generation tooling, resource and relation seams, shared case tables, live-smoke workflow, packaging/release setup, and the historical `0.7.1` upgrade diff. Material uncertainty is coupled across semantic review of changed upstream sources, model/transport adaptation, and repair iterations; release notes are not an exhaustive compatibility statement. Human approval queues, unattended CI time, provider availability, and external stand outages are excluded from developer-hours.

The estimate becomes invalid if newly added upstream namespaces are promoted into public SDK scope, if the 196-response review is reopened, if the verified target or base revision changes, if a second compatibility lineage/generator is required, or if the prepared target cannot support the specified representative smoke without new infrastructure.

## Delivery Topology

`delivery_mode=dag`. Stages are contiguous topological layers. The only parallel frontier is stage 4: `WP-04` owns automated test code while `WP-05` owns prose documentation, so their critical write zones do not overlap. WIP limits are operational and are not encoded as dependencies.

| WP | Stage | OpenSpec task coverage | Direct `depends_on` | Independent deliverable |
|---|---:|---|---|---|
| `WP-01-contract` | 1 | `1.1`–`1.6` | none | One validated approved contract containing exact provenance, complete command/response disposition, source traces, migration policy, and required validation extensions. |
| `WP-02-projection` | 2 | `2.1`–`2.3` | `WP-01-contract` | Deterministic generated projection and compatibility behavior rendered exclusively from the approved contract. |
| `WP-03-runtime` | 3 | `3.1`–`3.7` | `WP-02-projection` | Complete existing-seam runtime adaptation for command, presence, secret, model, relation, lifecycle, concurrency, and typed-error behavior. |
| `WP-04-tests` | 4 | `4.1`–`4.4` | `WP-03-runtime` | Shared table rows and focused offline tests proving every approved runtime and completeness requirement. |
| `WP-05-docs` | 4 | `5.1` | `WP-03-runtime` | Coherent direct-migration, compatibility, API, coverage, service, changelog, contributing, packaging, release, and rollback documentation. |
| `WP-06-release` | 5 | `4.5`, `4.6`, `5.2`, `5.3` | `WP-04-tests`, `WP-05-docs` | Prepared-target live-smoke extension, CI integration, built/validated distributions, and complete repository gate results on the published implementation revision. |
| `WP-07-evidence` | 6 | `6.1`–`6.4` | `WP-06-release` | Independently verified exact revision with Multica-only evidence/read-back and failure-safe cleanup. |

Stage mapping: `WP-01-contract -> 1`; `WP-02-projection -> 2`; `WP-03-runtime -> 3`; `WP-04-tests -> 4`; `WP-05-docs -> 4`; `WP-06-release -> 5`; `WP-07-evidence -> 6`.

### WP-01-contract

- **Owned responsibility scope:** `contracts/sdk-contract.json`; directly coupled contract schema/validator/source-link code and its contract-focused fixtures/tests. Evidence collectors and transient render output remain untracked.
- **Critical shared files:** the approved contract and `tools/upstream_contract` validation/inventory modules. No sibling is active in stage 1.
- **Contract surface:** exact baseline/target identities; 305 target nodes plus removed node; 196 response records; destination/presence/constraint/enum/secret/test references; removal/defer policy.
- **DoD/evidence:** contract validates; counts and uniqueness reconcile; pending is zero; source links resolve; dynamic baseline node is documented; no public runtime is changed by evidence directly.
- **Parallel safety:** foundation predecessor; downstream packages consume its accepted contract and do not write it concurrently.

### WP-02-projection

- **Owned responsibility scope:** generated projection, generation/check code, compatibility preflight/errors, and directly coupled generation/compatibility tests and fixtures.
- **Critical shared files:** `src/multica_py/_generated/approved_sdk.py`, `tools/upstream_contract/generation.py`, compatibility modules. Contract edits return to `WP-01-contract` rather than being silently folded here.
- **Contract surface:** generated signatures/validators/enums/registry/test metadata, retained minimum, tested target, exclusive ceiling, removed-operation projection.
- **DoD/evidence:** render succeeds twice byte-identically; check mode is clean; compatibility boundary tests pass; no second generator or version client is introduced.
- **Parallel safety:** sole stage-2 writer of projection and compatibility seams.

### WP-03-runtime

- **Owned responsibility scope:** directly affected resource builders, command/eager pairs, sentinels/validators, wire models/decoders, bound relations, cache/invalidation/concurrency behavior, typed errors, and coupled focused fixtures/tests needed while developing these seams.
- **Critical shared files:** affected modules under `src/multica_py/resources/`, `src/multica_py/models/`, and `src/multica_py/_internal/`. Shared case-table expansion belongs to `WP-04-tests` after this package is accepted.
- **Contract surface:** exact argv and channels; presence semantics; frozen/open typing; lifecycle/relation fields; pagination bounds; atomic replacement; redacted typed errors.
- **DoD/evidence:** affected public symbols resolve; focused seam tests pass; no public `Any`, deferred namespace, secret leak, hidden I/O, or version-specific abstraction appears.
- **Parallel safety:** sole stage-3 writer of runtime seams; it is accepted before test/docs siblings start.

### WP-04-tests

- **Owned responsibility scope:** shared `ArgvCase`, `DecodeCase`, `CommandCase`, canonical operation, compatibility, contract-diff, unit/contract/component/packaging test fixtures and completeness assertions, excluding live-smoke/CI files owned by `WP-06-release`.
- **Critical shared files:** test case tables and count/completeness assertions under `tests/`. It does not write prose docs or live-smoke/CI files.
- **Contract surface:** all positive/negative/omission/null/open-value/secret/lifecycle/error cases; canonical one-to-one coverage; deferred/removed absence.
- **DoD/evidence:** focused and offline applicable checks pass; computed counts match final tables; duplicate/dead/tautological cases are absent; new focused tests each name a distinct risk.
- **Parallel safety:** runs in parallel with `WP-05-docs`; test and documentation write zones are disjoint.

### WP-05-docs

- **Owned responsibility scope:** `README.md`, `CHANGELOG.md`, and directly affected files under `docs/`, including compatibility, migration, API, coverage, service usage, contributing, packaging/release, and rollback text.
- **Critical shared files:** prose documentation only; generated docs metadata remains owned by upstream predecessors.
- **Contract surface:** direct migration, approved/deferred/removed policy, presence/open-value behavior, compatibility interval, exact review/generation flow, package/release validation, rollback.
- **DoD/evidence:** every required topic is present and consistent with accepted contract/runtime behavior; commands reference the approved contract; no private host or evidence payload is committed.
- **Parallel safety:** runs in parallel with `WP-04-tests`; it does not edit test code, runtime, contract, or CI.

### WP-06-release

- **Owned responsibility scope:** `tests/live/test_smoke.py`, `.github/workflows/live-smoke.yml`, directly coupled CI fixtures/jobs, packaging/release checks, and any support files required for the existing runner; it executes the consolidated repository gates.
- **Critical shared files:** live-smoke and CI workflow files, package metadata/build outputs (outputs remain untracked). Accepted offline tests/docs are consumed, not rewritten except for a finding routed back to their owner.
- **Contract surface:** representative exact-target live cases V160-04–V160-06, clean wheel/sdist import/metadata, CI ten-minute policy, full validate/type/lint/offline/package/release commands.
- **DoD/evidence:** candidate distributions validate; exact target/profile readiness is asserted; focused live flow and cleanup pass; local/CI command outcomes and exact SHA are available for independent review.
- **Parallel safety:** fan-in after both stage-4 siblings, preventing CI/live/package work from racing their test/docs changes.

### WP-07-evidence

- **Owned responsibility scope:** independent checkout and verification actions plus Multica comments/attachments/read-back and isolated stand cleanup. Tester does not edit implementation, tests, fixtures, CI, or docs.
- **Critical shared files:** none in the product repository; evidence remains in Multica and normal evidence links point to preserved GitHub artifacts.
- **Contract surface:** exact local/remote/product/package/test/CI revisions; public SDK walkthrough; typed assertions; sanitized logs; conditional images; cleanup.
- **DoD/evidence:** all matrix cases have PASS/finding status tied to exact revision; mandatory attachments are readable; created resources are removed; evidence branch/MR/commits remain preserved.
- **Parallel safety:** final independent successor after the consolidated release package; no product write zone.

## Coverage Reconciliation

Every OpenSpec checkbox is owned exactly once: `WP-01` owns `1.1`–`1.6`; `WP-02` owns `2.1`–`2.3`; `WP-03` owns `3.1`–`3.7`; `WP-04` owns `4.1`–`4.4`; `WP-05` owns `5.1`; `WP-06` owns `4.5`, `4.6`, `5.2`, `5.3`; and `WP-07` owns `6.1`–`6.4`. Directly related tests, fixtures, snapshots, docs, generated files, and support files belong to the owning WP unless explicitly assigned to an active sibling above.
