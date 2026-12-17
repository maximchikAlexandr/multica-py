## Context

`origin/main` at `b268e3bec0436fe51727fda50583344f57663284` approves Multica `0.7.1` at `aec9b0b1699939a6d993da9ca2ebd2c62900a8e0`. The target is stable Multica `0.16.1`, release `484593708`, source commit `c0409c2666eeb36b8f8cad3ff52a5b09aa55f31b`, archive SHA-256 `1850793494939b5985165213d99558331c00a611efb4ac94264ec1e4eccf9042`, and Darwin arm64 executable SHA-256 `316401c79d8e59e03e89b670d11068df14f976bc28f93a9cb6428d97ab5bb1d0`.

The reviewed inventory grows from 209 to 306 CLI nodes: 98 added, one removed, and 208 with changed help. All 196 supported response work items have a disposition: 175 reference changed concrete sources and 21 are byte-equal. The baseline's dynamic `issue wakeup checkin` is reconciled from its action-loop source. Source-file change is only a review signal; `contracts/sdk-contract.json` remains the sole production generator input.

Existing seams are sufficient: approved contract; `tools/upstream_contract`; generated projection; resource command builders and decoders; shared typed errors and presence sentinel; frozen models and relation adapters; shared case tables; root Makefile, GitHub workflows, and prepared live smoke. Planning runs no product tests and changes no production file.

## Goals / Non-Goals

**Goals:**

- Establish exact direct provenance and closed disposition for every command node and supported response work item.
- Adapt only approved public operations, models, mappings, constraints, errors, and compatibility behavior affected by `0.16.1`.
- Preserve wire distinctions, forward-compatible open values, secret boundaries, and deterministic generation.
- Specify complete implementation, CI, packaging, and independent exact-revision verification.

**Non-Goals:**

- Automatically exposing `doc`, `environment`, `inbox`, `issue-status`, `quick-action`, `view`, `workflow`, chat-wakeup, `agent skills remove`, or any other newly added command.
- Depending on active lower-target branches or modifying their issues.
- Generating from collector/audit evidence, source diffs, release notes, or binaries.
- Adding another contract, generator, compatibility registry, test framework, model hierarchy, or live runner.
- Running implementation or verification during planning.

## Decisions

### 1. Treat 0.16.1 as one direct reviewed target

The contract SHALL retain exact `0.7.1` baseline identity and advance directly to exact `0.16.1`. Intermediate releases SHALL remain review context, not implementation stages or branch dependencies. Compatibility SHALL retain the approved minimum, set `0.16.1` maximum tested, and set the next stable boundary as an exclusive ceiling.

Sequential intermediate implementations were rejected because no compatibility constraint requires them and they duplicate contract, generation, and release work.

### 2. Require disposition before runtime change

Every target node SHALL be `adapt`, `retain`, `support`, `remove`, `defer`, or `not_sdk_surface`; every supported response item SHALL retain exact old/target links and concrete SDK/test/doc action. Removed `issue rerun` SHALL map to documented `issue rerun-task`. All other added nodes, including `agent skills remove`, SHALL remain deferred unless explicitly approved.

Inferring public expansion from Cobra nodes or changed files was rejected because mapping, presence, constraints, enum policy, and operation scope require approval.

### 3. Keep one contract and one projection

Only `contracts/sdk-contract.json` SHALL govern generated signatures, values, validators, response registry, docs metadata, fixtures, and runtime projection. Existing validate/render/check SHALL reject incomplete inventory, unresolved links, duplicates, pending decisions, stale output, and non-determinism. Evidence and transient output SHALL remain outside Git.

### 4. Adapt at existing seams

Approved differences SHALL use current command builders, sentinel, frozen models, decoders, relation adapters, shared standard-error handling, and eager/command pairs. New fields SHALL be optional or open only where baseline omission and upstream ownership require it. No version-specific wrapper or generic mapping fallback SHALL be introduced.

### 5. Preserve presence and secrets explicitly

Every adapted argument SHALL have reviewed path/query/body/header/multipart/stdin/local-control destination. Omitted, null/`None`, empty, zero, and false SHALL remain distinct when upstream observes presence. Secrets SHALL stay in approved non-argv channels and SHALL be redacted from previews, failures, fixtures, and evidence.

### 6. Reuse shared tests first

Repeated command, decode, error, and component cases SHALL extend existing frozen tables. Focused tests SHALL be limited to distinct lifecycle, atomicity, pagination, concurrency, generation, packaging, or migration risks not clearly expressible as rows.

### 7. Use focused prepared-target E2E

`e2e_required=true`. Lower-level tests prove mappings but cannot alone prove the packaged SDK against exact `0.16.1` CLI/profile after a nine-minor-version direct jump. The smallest live scope SHALL reuse `tests/live/test_smoke.py`, the isolated `multica-test` profile/daemon/workspace from the project description, and existing CI facilities. It SHALL cover representative retained mapping/decoding, presence/lifecycle, structured failure, and cleanup; no parallel runner SHALL be added.

Human-facing output is not intentionally redesigned, so decorative images are excluded. WHEN an adapted operation changes table/read/log/progress/summary output, THEN Tester SHALL attach equivalent baseline/candidate text and PNG at fixed width, locale, fixture, and output mode. Renderer availability SHALL be a readiness gate; unavailable capture blocks that visual assertion.

### 8. Ponytail full gate

The minimum complete package is approved contract update, generated projection, directly affected adapters/models, shared case rows, focused risk tests, docs, packaging/release checks, and representative live compatibility. New namespaces, generic APIs, version layers, evidence repositories, and per-release implementations have no unique accepted requirement and are omitted.

## Risks / Trade-offs

- Wide source range can conceal semantic changes behind stable names: require exact traces and no pending item.
- Changed source does not prove changed wire behavior: record factual semantic action for every response item.
- Open values and omitted fields can break strict decoders: preserve open strings and test omission/null/empty variants.
- Secret options can leak via argv/evidence: assert transport channel and redaction.
- Live stand can drift: gate on exact binary, isolated profile/daemon/workspace, fixture ownership, renderer readiness, and cleanup.
- Full automation may exceed ten minutes locally: stop only the owned process and run the unsplit suite in GitHub Actions on exact published revision.
- Generated and handwritten code can diverge: require repeated render equality and clean check mode.

## Migration Plan

1. Update approved provenance, compatibility bounds, complete dispositions, mappings, constraints, and test references.
2. Validate and render the existing projection; prove byte-identical repeat rendering and clean check mode.
3. Adapt existing resource/model/transport seams and shared tables; add only focused risk tests.
4. Update compatibility, migration, API, coverage, service usage, changelog, contributing, packaging, and release documentation.
5. Run focused local gates; publish exact revision and use GitHub Actions for automated suites expected to exceed ten minutes.
6. Independent Tester verifies packaged SDK against exact `0.16.1`, posts sanitized evidence and conditional images only in Multica, confirms read-back, and cleans isolated resources.
7. Release only after human approval; rollback reverts implementation commits and restores the previous contract/projection without data migration.

## Open Questions

None. Added namespaces remain deferred, `issue rerun` has a reviewed successor, and upstream-owned extensible values remain open.

