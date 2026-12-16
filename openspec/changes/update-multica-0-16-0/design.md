## Context

`origin/main` at `b268e3bec0436fe51727fda50583344f57663284` approves Multica `0.7.1` at `aec9b0b1699939a6d993da9ca2ebd2c62900a8e0`. The target is stable Multica `0.16.0`, release `482872918`, source commit `122478446817690efd8a94fa4af77927ed048be3`, archive SHA-256 `364d46e6e3fb39cdd78a2f25eed74b91156b46c76400f6bf718344b866430dbd`, and Darwin arm64 executable SHA-256 `567029f5b10ec8c2817b67f5bd1c53d8859299932438fdfe6b10f5eda41d610a`.

The reviewed inventory grows from 209 to 305 CLI nodes: 97 added, one removed, and 208 with changed help. All 196 currently supported response work items have a disposition: 175 reference changed concrete sources and 21 are byte-equal. Source-file change is only a review signal; the approved contract remains the sole production generator input. The baseline's dynamically constructed `issue wakeup checkin` is reconciled from its action-loop source rather than treated as missing.

The existing seams are sufficient: `contracts/sdk-contract.json`; `tools/upstream_contract` validation, rendering, inventory, and generation; `src/multica_py/_generated/approved_sdk.py`; resource command builders and decoders; shared typed errors; `ArgvCase`, `DecodeCase`, `CommandCase`, and canonical operation tables; and the root `Makefile`/GitHub workflows. Planning does not run tests or modify production files.

## Goals / Non-Goals

**Goals:**

- Establish exact `0.7.1` to `0.16.0` provenance and a closed disposition for every command node and supported response work item.
- Adapt only approved public operations, models, mappings, constraints, and compatibility behavior affected by the target.
- Preserve omission/null/empty/false semantics, open-value forward compatibility, secret boundaries, typed errors, and deterministic generation.
- Specify complete table-driven implementation and independent exact-revision verification, including CI treatment for suites expected to exceed ten minutes locally.
- Keep one coherent release and rollback path without intermediate-version implementation dependencies.

**Non-Goals:**

- Automatically exposing `doc`, `environment`, `inbox`, `issue-status`, `quick-action`, `view`, `workflow`, chat-wakeup, or other newly added upstream commands.
- Depending on active lower-target planning/implementation branches or modifying their issues.
- Generating runtime behavior from collector/audit evidence, source diffs, release notes, or binaries.
- Adding a second contract, generator, compatibility registry, test framework, model hierarchy, or live-test orchestration layer.
- Running implementation, automated tests, live E2E, or publishing evidence artifacts during planning.

## Decisions

### 1. Treat `0.16.0` as one direct reviewed target

The contract SHALL retain exact `0.7.1` baseline identity and advance directly to exact `0.16.0`. Intermediate releases remain provenance/review context, not implementation stages or branch dependencies. Compatibility fields SHALL express the retained minimum, `0.16.0` maximum tested, and the next stable boundary as an exclusive ceiling.

Alternative: land every intermediate release sequentially. Rejected because no compatibility constraint requires intermediate runtime artifacts and this would duplicate review, generation, and release work without changing the final approved contract.

### 2. Use an explicit disposition gate before runtime changes

Every target command node SHALL be classified as `adapt`, `retain`, `support`, `remove`, `defer`, or `not_sdk_surface`; every supported response work item SHALL retain exact old/target source links and a concrete SDK/test/doc action. The 97 added nodes are deferred unless the delta explicitly approves an operation. Removed `issue rerun` SHALL map to a documented `issue rerun-task` migration rather than a silent alias.

Alternative: infer SDK expansion from new Cobra nodes or changed source files. Rejected because repository rules require semantic tracing and human/agent approval of destination mapping, presence, constraints, enum policy, and operation scope.

### 3. Keep one approved contract and one deterministic projection

Only `contracts/sdk-contract.json` SHALL govern generated signatures, enums, validators, response registry, docs metadata, fixtures, and runtime projection. The existing validate/render/check path SHALL reject incomplete inventory, unresolved source links, duplicate operations, stale output, and non-deterministic rendering. Evidence and transient output remain outside Git.

Alternative: introduce an upgrade manifest or generate directly from the reviewed evidence bundle. Rejected because it would create a second authority and bypass the established approval boundary.

### 4. Adapt at existing resource/model/transport seams

Approved differences SHALL be implemented through existing command builders, presence sentinels, frozen typed models, decoders, relation adapters, shared standard-error handling, and command-preview/eager pairs. New fields SHALL be optional or open only where baseline omission and upstream ownership require it. Blocker, stage, handoff, workflow, pagination, timestamp, numeric, and error semantics SHALL be verified at their existing boundaries.

Alternative: version-specific clients, response wrappers, or generic mapping returns. Rejected because they duplicate the existing architecture and weaken public typing.

### 5. Preserve secret and presence semantics explicitly

Each adapted argument SHALL have reviewed path/query/body/header/multipart/stdin/local-control destination. Omitted, null/`None`, empty string, zero, and false SHALL be distinct where upstream observes presence. Secrets SHALL remain in the established non-argv channel and SHALL be redacted from command previews, failures, and evidence.

Alternative: rely on matching names/defaults or normalize all absent-like Python values. Rejected because the target contains presence-sensitive and secret-bearing flows where that shortcut changes behavior or leaks data.

### 6. Extend shared test tables before adding focused tests

Repeated command, decode, error, and component cases SHALL be rows in existing frozen case tables. Focused test functions/files are reserved for distinct lifecycle, atomicity, pagination, concurrency, generation, or packaging risks that a row cannot express clearly. No new dependency or test framework is introduced.

Alternative: create version-specific test modules for every changed source. Rejected because it duplicates shared setup and obscures canonical coverage completeness.

### 7. E2E planning uses lower-level and CI evidence plus focused real-boundary checks

`e2e_required=true` because the direct multi-release jump changes real CLI compatibility, secret/presence handling, lifecycle fields, typed errors, and packaging; lower-level tests prove mappings but cannot alone prove the packaged SDK against the verified `0.16.0` executable/profile. The smallest live scope is a prepared, isolated `multica-test` walkthrough of representative retained operations and error/omission behavior, reusing `tests/live/test_smoke.py` and the existing `live-smoke` workflow rather than adding a parallel runner.

Human-facing CLI output is not redesigned, so decorative screenshots are excluded. If changed read-command/table/log output is observed or required by an adapted operation, the Tester SHALL capture equivalent baseline/candidate text and PNG with fixed width, locale, fixture, and renderer readiness; absent renderer support blocks that visual assertion rather than permitting synthetic evidence.

### 8. Ponytail full gate

The minimum complete package is the approved contract update, generated projection, directly affected adapters/models, shared table rows, focused risk tests, docs, packaging/release checks, and one representative live compatibility pass. New namespaces, generic APIs, version layers, evidence repositories, and per-release implementations have no unique accepted requirement or uncovered risk and are omitted.

## Risks / Trade-offs

- **The wide source range can conceal semantic changes behind stable command names** → Require exact old/target source traces, destination/presence review, and no pending command or response item.
- **A source-file change can be mistaken for a wire change** → Record a semantic action per work item; unchanged behavior remains `retain` even when neighboring source changed.
- **Open enums and omitted fields can break strict decoders** → Keep upstream-owned vocabularies open and test unknown values plus omission/null/empty variants.
- **Secret-bearing options can leak through argv or evidence** → Assert transport channels and redaction in unit/component tests; sanitize Multica evidence and never commit it.
- **Direct migration can hide intermediate compatibility assumptions** → Keep release-chain provenance and validate the final contract against both exact baseline and target sources.
- **The prepared live stand may be unavailable or drifted** → Gate the live attempt on exact binary/profile/workspace readiness; treat unavailable required infrastructure as blocked, not skipped.
- **Full automated verification may exceed ten minutes locally** → Run focused checks locally and execute the full exact published revision in GitHub Actions without splitting the suite to evade the limit.
- **Generated and handwritten code can diverge** → Require repeated render equality and check-mode cleanliness from the approved contract only.

## Migration Plan

1. Update approved provenance, compatibility bounds, complete command/response disposition, source links, operation mappings, constraints, and test references in `contracts/sdk-contract.json`.
2. Validate and render the existing generated projection; prove a second render is byte-identical and check mode is clean.
3. Adapt existing resource/model/transport seams and shared case tables for approved changes; add only focused tests for distinct lifecycle, atomicity, pagination, packaging, or generation risks.
4. Update compatibility, migration, API, coverage, service usage, changelog, contributing, packaging, and release documentation.
5. Run focused local gates; publish the exact revision and use GitHub Actions for any automated suite expected to exceed ten minutes.
6. On the isolated prepared stand, have an independent Tester verify representative packaged SDK flows against exact Multica `0.16.0`, publish commands/exits/assertions/links and any mandatory images only in Multica, and read back attachments.
7. Release only after human approval. Roll back by reverting implementation commits and restoring the prior approved contract/generated projection; no persistent data migration is introduced.

## Open Questions

None. Newly added upstream namespaces remain deferred, `issue rerun` has the explicit reviewed successor, and upstream-owned extensible values remain open rather than delegated to implementation-time judgment.
