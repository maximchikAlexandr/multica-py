## Delivery contract

- Change: `update-multica-0-14-0`
- Planning issue: `MYL-676`
- Base: `b268e3bec0436fe51727fda50583344f57663284`
- Target: Multica `0.14.0`, release `466094981`, commit `3d2dbf62ad2030b0617ce0db2ba1d88496f94e69`
- Estimate source: planning-issue properties `Estimate, hours`, `Estimate min, hours`, and `Estimate max, hours`; numeric totals intentionally live only there.
- Estimate basis: remaining active developer work for one experienced project-familiar developer without AI acceleration; medium confidence because current seams and complete audits are inspectable, while the accumulated mapping volume and live access/privacy behavior retain bounded uncertainty. Tests were not run while estimating.
- Delivery mode: `dag`; the authoritative `Estimate, hours` property exceeds the single-WP threshold and stages 2 and 3 contain genuine write-safe parallel fronts.

## Ponytail gates

Before design, scope was reduced to the existing approved contract, generator, resources/models/wires, frozen tables, E2E harness, docs, and CI. No runtime dependency, second generator/runner, graph cache, document resource, or generic generated public method is planned.

After E2E planning, live scope remains only hidden-blocker privacy, one authoritative same-workspace cycle, handoff round-trip, task-document attribution/access, and rerun-task. Cross-workspace and all mapping/presence/error cases remain lower-level. Every addition has a unique requirement/risk and existing seam in `design.md`; duplicate version adapters and decorative evidence are omitted.

## E2E decision and environment

`e2e_required=true` because fake CLI and contract fixtures cannot establish real backend visibility, graph lifecycle, routing round-trip, or authorization behavior. The test repository URL is the project-description resource `https://github.com/maximchikAlexandr/multica-py`. Private deployment values remain parameters: `<compose-project>`, `<database-boundary>`, `<frontend-port>`, `<api-port>`, `<stand-url>`, and `<primary-test-cli>`.

Tester SHALL use a fresh `<tester-checkout>` at candidate SHA, the declared isolated stand, and its single dedicated `multica-test` profile/daemon and data namespace. The primary Multica profile/daemon and containers are out of scope. The project context does not provide a second wrapper-owned identity. E2E-01P SHALL therefore remain blocked unless the stand operator separately supplies `<restricted-test-cli>`, its distinct non-personal identity, and isolated `<restricted-profile-handle>`/`<restricted-daemon-handle>` in the same `<test-workspace>`. Resolved URLs, ports, identity IDs, credentials, handles, and hostnames SHALL stay out of Git and sanitized evidence.

The project context also does not provide an immutable document fixture. E2E-03A/D SHALL remain blocked unless the operator separately supplies one read-only fixture with `<doc-fixture-issue-id>`, `<doc-fixture-task-id>`, `<doc-fixture-run-id>`, `<doc-fixture-version>`, `<doc-fixture-state-hash>`, and `<doc-fixture-access-descriptor>`. It SHALL be `kind=doc_comment`, readable by the declared test identity and, for E2E-03D, denied to the separately supplied restricted identity. Tester/harness SHALL not mutate, rerun, cancel, edit, or delete it.

Readiness SHALL fail closed before mutation unless checkout SHA, the declared `multica-test` CLI version/profile/daemon/data bindings, stand health, outside-Git output, and macOS PNG renderer are proven. E2E-01P additionally requires a separately supplied restricted identity with distinct CLI/profile/daemon bindings in the same workspace. E2E-03A/D additionally require every fixture input and matching version/hash; E2E-03D also requires the restricted identity and proven denial. Absence of any such material input SHALL be reported as a blocked mandatory case, not treated as an executable or passing case. The harness SHALL not provision infrastructure, identities, or the document fixture. Cleanup SHALL remove/read-back only recorded test-owned resources; fixture reset means proving unchanged version/hash. Cleanup failure blocks completion but retains sanitized IDs for recovery.

## Scenario-to-check matrix

OpenAPI is `N/A`: this repository wraps CLI subprocesses and has no OpenAPI client. Contract references are CLI nodes and response IDs in `contracts/sdk-contract.json`. Implementer extends repository tests; Tester verifies and publishes evidence.

| Ref | Requirement/scenario | Verification disposition and assertion | Live case |
|---|---|---|---|
| UC-1 | Exact provenance and compatibility | `contract-check`, `tests/contract/test_sdk_contract.py`; exact pins, lineage, ceiling | none |
| UC-2 | `278 + 1` command closure | contract/source-link audit; exact set, one disposition, zero pending | none |
| UC-3 | `196/196` response closure | contract audit; exact rows, old/target URLs, zero pending | none |
| UC-4 | Deterministic approved generation | validate/render/check twice; byte equality and clean tree | none |
| SDK-1 | Visible blocker decode/mutation | issue model and operation tables; order, kind, count, exact argv/invalidation | E2E-01V |
| SDK-2 | Omission/malformed/privacy | legacy/malformed fixtures; defaults, typed failure, no synthesized identity | E2E-01P |
| SDK-3 | Local/authoritative failures | unit fake-CLI rows; no-spawn local failures and typed/redacted errors | E2E-01G for cycle only |
| SDK-4 | Rerun replacement | operation/public-surface tables; exact successor and old symbol absent | E2E-04R |
| SDK-5 | Handoff policy | squad model/operation tables; `leader|direct`, omission default, unknown failure | E2E-02H |
| SDK-6 | Document attribution/access | task/run wire fixtures; optional identity/kind and no inaccessible metadata | E2E-03A/D |
| SDK-7 | Changed response presence | frozen response tables; omitted/null/empty/populated/false/zero/open values | none |
| CLI-1 | Exact changed mappings | unit/component operation cases; argv/mode/stdin/timeout/decoder | none |
| CLI-2 | Deferred families absent | public-surface/docs inventory; no public operation/export | none |
| VR-1 | Layered table-driven checks | test-structure guards and frozen rows; no parallel hierarchy | none |
| VR-2 | Backend-free offline gate | existing CI quality/compatibility/contract/package jobs; live nodes excluded | none |
| VR-3 | Readiness and cleanup | harness/unit fixtures; all material inputs pre-mutation and nonzero cleanup failure | all live |
| VR-4 | Independent walkthrough | fresh public SDK/CLI actions distinct from script rerun | all live |
| VR-5 | Genuine sanitized evidence | actual text/PNG, manifest hashes, attachment read-back | changed read cases |
| VR-6 | Ten-minute automatic limit | record stop/partial result; continue unchanged suite in exact-SHA CI | none |

## Selected live cases

All cases extend `scripts/e2e/verify_multica_test.py` via repeatable `--case`, its outside-Git `--output`, exact SHA/version gate, sanitizer, manifest/hash writer, resource registry, nonzero failure, and `finally` cleanup. Existing `tests/unit/test_e2e_verification.py` fixtures are extended; no second runner/schema is added.

| Case | Public action and assertions | Independent observation | Cleanup and evidence |
|---|---|---|---|
| E2E-01V | Primary creates isolated blocker/blocked/dependent issues, add/remove links, read get/list; assert order, `manual|stage`, count and `blocking` | Inspect equivalent public SDK state and remove one manual blocker | Remove links/issues/project with read-back; actual text and `blockers-visible-before.png`, `blockers-visible-after.png` |
| E2E-01P | **Blocked until material input is provided:** declared identity creates hidden blocker plus visible blocked issue; separately supplied restricted identity reads visible issue; assert count exceeds visible refs without hidden ID/title | After readiness proves the missing restricted identity, compare role-labelled primary/restricted reads; without it publish BLOCKED, not PASS | Primary removes/deletes owned data; restricted final read; sanitized texts and `blockers-primary.png`, `blockers-restricted.png` |
| E2E-01G | Create A/B, link A→B, attempt B→A; assert typed redacted cycle failure and unchanged state | Inspect error and post-failure graph; self/max/cross-workspace remain lower-level | Remove link/resources; manifest error and state, no decorative image |
| E2E-02H | Create squad, read default, update `direct`, restore `leader`, list each state | Inspect both round-trips and unchanged fields | Delete squad/read-back; texts and `handoff-leader.png`, `handoff-direct.png` |
| E2E-03A | **Blocked until material input is provided:** declared identity reads separately supplied immutable task/run/messages fixture; assert document IDs, `kind=doc_comment`, attribution, pagination | After readiness proves the missing fixture, inspect named rows without document content; without it publish BLOCKED, not PASS | No fixture mutation; prove version/hash unchanged; text, `task-doc-accessible.png`, manifest hashes |
| E2E-03D | **Blocked until both material inputs are provided:** separately supplied restricted identity queries the separately supplied fixture; assert documented omission/typed denial and no title/content/URL | After readiness proves fixture and restricted identity/denial, inspect independently; without either publish BLOCKED, not PASS | No fixture mutation; prove unchanged; redacted text and `task-doc-restricted.png` only when changed read output exists |
| E2E-04R | Create a test-owned runnable task, invoke rerun-task, inspect successor task and absence of legacy surface | Preview exact argv then inspect resulting task via public SDK | Cancel/delete only test-owned tasks/issues; command/result text, no image unless read output changed |

PNG capture SHALL use equivalent baseline/candidate fixtures, locale, terminal width, and output mode. The renderer SHALL be proven before attempt; captured redirected text is labelled a render if not a terminal screenshot. Unsupported ANSI, TTY, and progress states SHALL be disclosed. Images, logs, JSON diagnostics, hashes, commands/exits, provenance, and assertions SHALL be attached in Multica only. The declared GitHub repository SHALL retain only scripts, safe fixtures, generated functional output, and normal commits. Tester SHALL publish GitHub branch/commit/file links and a PR link only when a PR actually exists, read back the final Multica comment/attachments, and preserve the evidence branch/commits and any existing PR; cleanup SHALL not merge, close, or delete them.

## Work packages

### WP-1 — Approved contract and deterministic foundation

- stage: `1`
- tasks: `1.1`, `1.2`, `1.3`, `1.4`
- depends_on: none
- deliverable: closed reviewed contract and reproducible generated projection for `0.14.0`.
- responsibility: `contracts/sdk-contract.json`, generator/schema/validators, generated projection, provenance/source-link fixtures and directly related tests; no feature runtime.
- contract surface: release hashes, compatibility bounds, `278 + 1` command registry, `196` response registry, generated operation/model metadata.
- DoD/evidence: validate/render/check and source-link/contract tests prove zero pending, deterministic clean-tree output, and exact pins.
- parallel safety: sole owner of shared contract/generated foundation consumed by stage-2 siblings.

### WP-2 — Issue blockers and rerun-task

- stage: `2`
- tasks: `2.1`, `2.2`, `2.3`, `2.4`
- depends_on: `WP-1`
- deliverable: privacy-safe blockers and sole rerun-task successor through issue surfaces.
- responsibility: issue entities/resources/private wires, issue-owned tests/fixtures/types; excludes shared contract/generated files and squad/task paths.
- contract surface: blocker identity/kind/count/presence, eager/command mutations, validation/errors/invalidation, rerun-task signature/result.
- DoD/evidence: focused unit/contract/component/type cases cover positives, omission, malformed/privacy/lifecycle/max, exact argv, and removed symbol.
- parallel safety: issue-owned runtime/tests are disjoint from WP-3; central cross-resource tables belong to WP-4.

### WP-3 — Squad handoff and task document attribution

- stage: `2`
- tasks: `3.1`, `3.2`, `3.3`, `3.4`
- depends_on: `WP-1`
- deliverable: closed handoff behavior and access-safe task/run attribution.
- responsibility: squad entities/resources, task/run models/private wires, related tests/fixtures/types; excludes issue and shared contract files.
- contract surface: handoff presence/default/validation; document identity/kind/actor attribution, access omission/errors, retained action result.
- DoD/evidence: focused cases prove known/unknown/omitted modes, attribution/access/malformed shapes, and no document resource.
- parallel safety: write zone is disjoint from WP-2 and WP-4 central inventories.

### WP-4 — Remaining command/response reconciliation

- stage: `2`
- tasks: `4.1`, `4.2`, `4.3`
- depends_on: `WP-1`
- deliverable: every remaining disposition reflected in runtime and closed inventories.
- responsibility: non-issue/non-squad/task adapters, canonical operation/response tables, fingerprints, guards, related fixtures; excludes sibling feature files and contract/generated files.
- contract surface: exact plans, update presence, pagination, open values, response/error shapes, public/deferred set equality.
- DoD/evidence: target tables and inventory guards pass with no deferred public method or duplicate canonical vector.
- parallel safety: owns central tables so WP-2/WP-3 retain feature-local tests.

### WP-5 — Verification harness and CI coverage

- stage: `3`
- tasks: `5.1`, `5.2`, `5.3`
- depends_on: `WP-2`, `WP-3`, `WP-4`
- deliverable: repeatable focused stand cases, CI/lower-level coverage, and exact-revision repository gates.
- responsibility: existing E2E harness/tests/fixtures, CI/test extensions, and tooling docs; excludes product runtime and release prose.
- contract surface: case inputs/assertions/cleanup, CI commands, source-link/determinism/privacy/package gates, time-limit handling.
- DoD/evidence: harness self-checks, CI config validation, and repository gates record commands/exits; no planning-time live run.
- parallel safety: begins after runtime convergence and is disjoint from WP-6 docs.

### WP-6 — Documentation and migration

- stage: `3`
- tasks: `6.1`, `6.2`
- depends_on: `WP-2`, `WP-3`, `WP-4`
- deliverable: coherent direct-upgrade, API, privacy, compatibility, migration, and release narrative.
- responsibility: README/docs/changelog/examples/type-doc fixtures/release prose; excludes CI/scripts/runtime.
- contract surface: rerun migration, blocker privacy, handoff/attribution, open/deferred policy, compatibility bounds.
- DoD/evidence: docs/type/package checks pass with no unsupported command or private stand detail.
- parallel safety: docs-only zone is independent of WP-5.

### WP-7 — Independent exact-revision verification

- stage: `4`
- tasks: `7.1`, `7.2`, `7.3`
- depends_on: `WP-5`, `WP-6`
- deliverable: published exact revision with independent scripted/manual evidence and attachment read-back.
- responsibility: verification execution and Multica publication only; Tester does not edit product/CI tests.
- contract surface: readiness including missing-input blockers, tested revisions, assertions, captures, GitHub links, attachments, cleanup, findings.
- DoD/evidence: remote equality, focused script, independent walkthrough, required genuine text/PNG, links/hashes, read-back, cleanup report.
- parallel safety: consumes consolidated candidate and has no sibling writes.

## Topology and coverage audit

- Graph: `WP-1 -> {WP-2, WP-3, WP-4} -> {WP-5, WP-6} -> WP-7`.
- Stage mapping: `WP-1 -> 1`; `WP-2 -> 2`; `WP-3 -> 2`; `WP-4 -> 2`; `WP-5 -> 3`; `WP-6 -> 3`; `WP-7 -> 4`.
- Stages are consecutive and every predecessor has a lower stage.
- Parallel fronts exist at stage 2 and stage 3 with non-conflicting sibling write zones.
- Task coverage is exact and one-time: WP-1 owns `1.x`; WP-2 `2.x`; WP-3 `3.x`; WP-4 `4.x`; WP-5 `5.x`; WP-6 `6.x`; WP-7 `7.x`.
