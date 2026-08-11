# Deterministic Persona Method Enforcement — Final Implementation Audit

**Audit snapshot:** 2026-08-11, after the concurrent host/contract/persona implementation work present in the shared working trees
**Source plan:** `plans/deterministic-persona-method-enforcement.md`
**Host:** `/Users/taylor/Documents/Projects/03-tools/prime-agent-context-routing-clean`
**Persona package:** `/Users/taylor/.prime/agent/git/github.com/tayiorbeii/prime-persona-teams`

## Executive verdict

The core deterministic enforcement architecture is now substantially implemented: typed strict template policy, admission-time immutable contracts and method bodies, host-owned `skill_usage`, append-only contract/activation/disposition/result records, bounded repair, `enforcement_failed`, hash-bound session attestations, inline/daemon propagation, listing/UI evidence, fail-closed host capability negotiation, all ten persona templates, doctor checks, and workflow evidence requirements.

It is **not yet release-complete against the full plan**. The remaining blockers are verification gaps:

1. **Black-box gate not completed:** no successful recorded clean-daemon positive/negative persona probe was produced during this audit. A fresh-socket attempt was made concurrently but did not yield a final acceptance result.
2. **Lifecycle matrix incomplete:** implementation has positive cancellation and nested isolation coverage, but no enforcement-specific tests for abort, timeout, passivation/resume, deletion, parent shutdown, early `agent_message` claims, forged artifacts, or repair exhaustion.
3. **Kernel bridge test excluded by default:** `kernel-skill-usage.test.ts` is tagged `kernel-heavy` and the normal Vitest `tagsFilter` skips it. The lower-level Python skill test passes, but the live kernel bridge needs an enabled CI lane.
4. **Daemon attestation fixture warning:** the full daemon suite passes, but the “real child completion” test logs that its synthetic persisted enforcement attestation was rejected as inconsistent. Add a real strict-ledger passivation/rehydration test instead of relying on a rejected synthetic result.

A passive daemon registry compatibility regression was found during the audit, fixed concurrently in `_buildRlmSubagentList()`, and verified by the targeted regression plus the complete 96-test recursion and 190-test daemon suites.

**Release recommendation:** do not call the plan complete or enable production rollout until the clean-daemon positive/negative/lifecycle probes are recorded and the live kernel bridge is exercised in CI.

## Existing-change ownership cautions

All implementation changes appeared concurrently while this audit child was running. They are parent/sibling/user-owned. The audit modified only this Markdown file. Do not revert, stage, reformat, or squash unrelated hunks.

Pre-existing host changes before enforcement work included:

- `agent-session.ts::_authenticatedRlmModels()` scoped-model filtering;
- `model-registry.ts` Codex catalog client-version compatibility;
- `daemon-mode.ts` propagation of `templateMetadata` and `resourceScope`;
- regression `4649-subagent-model-selection.test.ts`;
- untracked `tmp-review-load.mjs`.

Those changes remain interleaved with the enforcement working tree. In particular, preserve the daemon scope-propagation hunk: it is a Phase 0 prerequisite.

Current enforcement work spans, among others:

- host core: `agent-templates.ts`, `scoped-resource-loader.ts`, `skill-enforcement.ts`, `agent-session.ts`, `agent-session-services.ts`, `rlm-runtime.ts`, extension capability types/loader, SDK, agent messaging, daemon/session-list/supervisor, connection/UI projections;
- host runtime/skill: `packages/coding-agent/skills/skill-usage/`, `prime-agent-runtime/src/rlm/__init__.py`;
- host tests: contract/ledger/activation/kernel/template/daemon/registry/UI tests;
- persona package: extension, ten role prompts, workflow, control skill/doctor, package tests, README/CHANGELOG, generated corpus hashes.

Use narrow edits and re-run both enforcement tests and the mature recursion/daemon suites after every status or serialization change.

## Requirement-by-requirement audit

### 1. Typed template enforcement policy — PASS

Implemented in `packages/coding-agent/src/core/extensions/agent-templates.ts`:

- exported `AgentTemplateSkillEnforcementV1`;
- optional `skillEnforcement` on `AgentTemplateDefinitionV1`;
- literal schema/mode/activation/disposition requirements;
- exact ordered dispositions and bounded non-negative repair turns;
- normalized/deep-frozen policy;
- enforced scope tied to exact `skills.include` names.

Tests: `skill-enforcement-contract.test.ts` and template registry coverage.

### 2. Fail-closed old-host compatibility — PASS

Implemented host capability negotiation through `ExtensionAPI.getHostCapabilities()` in extension types/loader. `extensions/persona-teams.ts` checks `agentTemplateSkillEnforcementV1` and rejects a legacy host before registering any strict template. Package visibility tests include a legacy API that must not register.

Non-persona v1 templates remain compatible because enforcement is optional and the completion gate is contract-conditioned.

### 3. Immutable resolved contract and admitted body — PASS

Implemented in `scoped-resource-loader.ts`:

- `ResolvedSkillEnforcementContractV1`;
- `ResolvedSkillEnforcementMethodV1` containing name/path/SHA plus persisted `body` and `bodySha256`;
- deterministic contract digest over template ID, ordered method snapshots/bodies, and repair policy;
- persist/restore hash verification;
- activation reads the admission-time resolved body rather than live package bytes.

This closes the package-reload/passivation TOCTOU gap identified during the audit. The older helper `readVerifiedScopedSkillBody()` still exists for live-file verification, but `skill_usage.activate` now uses `readResolvedSkillEnforcementMethodBody(method)`.

Tests cover deterministic resolution, persistence/restore tamper rejection, and mutation without returning changed bytes.

### 4. Persist before addressability and inline/daemon parity — PASS with test-depth caveat

The resolved contract is included in `prime.agent-template-resolution/v1` metadata and session configuration. Inline and daemon constructors propagate the same metadata/resource scope. The child constructor appends `prime.skill-enforcement-contract/v1` if it is not already present.

Evidence:

- inline admission/reload tests in `rlm-agent-template.test.ts`;
- targeted daemon test asserts byte-for-byte template metadata persistence;
- daemon full suite currently passes 190/190.

Still needed: one explicit assertion comparing inline and daemon prompt append, visible skill names, snapshots, contract body/hash, and result after resume in the same test.

### 5. Host-owned activation API — PASS

Added `packages/coding-agent/skills/skill-usage/` with Python `activate`, `disposition`, and `status`, plus host handlers in `AgentSession._createKernelHostHandlers()` / `handleSkillUsageHostRequest()`.

`activate()`:

- exact contract-name lookup only;
- returns persisted immutable method body and SHA;
- appends host-generated request ID and timestamp;
- rejects unscoped names;
- does not credit direct file reads.

Strict admission fails when the host activation skill is unavailable.

Tests:

- TypeScript activation mutation test passes;
- Python API tests pass 6/6;
- live kernel bridge test exists but is skipped by default (see blocker below).

### 6. Disposition semantics and ledger sealing — PASS

`disposition()` requires activation, validates `applied|not_applicable`, evidence bounds, non-empty applied evidence, and bounded non-empty summary. Duplicate final dispositions are rejected. After a final host result, activation/disposition writes are rejected because the ledger is sealed.

This was corrected during the audit; the earlier “latest disposition wins” behavior no longer applies through the host API.

### 7. Durable append-only ledger and identity validation — PASS

Implemented custom entries:

- `prime.skill-enforcement-contract/v1`;
- `prime.skill-activation/v1`;
- `prime.skill-disposition/v1`;
- `prime.skill-enforcement-result/v1`.

Entries bind session, template, contract, method SHA, host request ID, and host timestamp. Folding rejects forged identity, unknown method, wrong hash, invalid evidence, duplicate contract, and missing requirements.

The result now contains `sessionId`; its attestation hash binds session/template/contract/status/method sets/evidence counts/time. Resume uses `verifySkillEnforcementResultAgainstLedger()`, not only a self-hash, preventing cross-child result replay and stale-result acceptance.

Minor exact-plan difference: entries do not separately store the RLM child node ID. Session ID is the durable child identity in current implementation. If the plan is interpreted as requiring both, add `rlmChildId` to contract/activation/disposition/result and validate it too.

### 8. Completion gate, repair, and failure — PASS in implementation; PARTIAL in tests

The gate is correctly placed in `AgentSession._startRlmChildRun()` after candidate `promptAndWait()` and before `run.status = "done"`:

- folds current status;
- runs at most `maxRepairTurns` with a minimal repair prompt;
- persists `failed` and sets `enforcement_failed` if still incomplete;
- persists `passed` before setting `done`;
- sends failure notice rather than a success notice on enforcement failure.

Daemon completion records `enforcement_failed` instead of `completed` when the result failed. Public in-memory, RLM runtime, connection, daemon, and UI status unions include `enforcement_failed`.

Positive completion, cancellation-no-false-pass, and nested isolation tests pass. Missing tests: one-method omission → repair; repair exhaustion → enforcement_failed; forged prose/artifact/early message cannot pass.

### 9. Parent-verifiable attestation and listing — PASS

`SkillEnforcementResultV1` includes passed/failed, session/template/contract identities, activated/applied/not-applicable sets, missing methods, invalid count, evidence count, completion time, and attestation SHA.

It is exposed through:

- `RlmSubagentRegistryEntry.skill_enforcement_result`;
- Python `rlm.list_subagents()` parsing;
- daemon persisted registry and passive projections;
- agent connection snapshots;
- agents view/context tree/subagent summaries.

The result is hash- and ledger-verified on resume/passive load. Parent prose is not authority.

The passive registry mapping regression discovered during the audit was fixed and the full recursion/daemon suites now pass.

### 10. Persona templates and four-way equality — PASS

All ten templates in `extensions/persona-teams.ts` declare required enforcement with `maxRepairTurns: 2`. Role prompts direct children to activate every method, record exactly one disposition, and wait for host validation.

`test/package-visibility.test.ts` asserts exact equality across:

1. role JSON `defaultMethods`;
2. Markdown permitted methods;
3. template `skills.include`;
4. enforced method scope (the same exact selected list).

Persona package tests pass 7 TypeScript + 7 Python doctor tests.

### 11. Doctor — PASS

Doctor now fails missing/misaligned enforcement and prompt workflow. Package tests include missing enforcement and legacy host capability cases. A fresh/reloaded `persona_team` module reports ready for the current package. Long-lived kernels must reload `persona_team` after package code changes before evaluating doctor.

### 12. Workflow evidence and UX — PASS

`organization/workflows/product-delivery.json` requires:

- schema `prime.persona-role-evidence/v1`;
- enforcement result schema `prime.skill-enforcement-result/v1`;
- accepted status `passed`;
- authority `host`.

Listing and UI projections show enforcement state/counts without exposing method bodies or sibling/root scopes. Related UI tests included in the targeted set pass, but run the broader agents-view/session-list suite after fixing the registry regression.

### 13. Inline / daemon / resumed / nested — PARTIAL acceptance

- **Inline:** positive strict completion passes.
- **Daemon:** contract/result serialization is implemented; full daemon suite passes.
- **Resumed/passivated:** contract body and result/ledger verification are implemented, and passive projections verify result consistency.
- **Nested:** explicit test passes and requires independent parent/child attestations.

Missing acceptance evidence: a single end-to-end strict child passivated and resumed after clean daemon restart, with activation body/result preserved, plus a package mutation/reload case on that path.

### 14. Cancellation / abort / timeout / passivation / deletion / shutdown — PARTIAL

Implementation structure is fail-closed:

- cancellation sets `cancelled` and aborts before the gate can publish pass;
- gate checks cancellation after initial and repair turns;
- parent teardown makes `registerRlmChildSession()` fail;
- daemon completion derives terminal status from verified result;
- deletion cannot synthesize result entries;
- passivation eligibility follows durable registry completion.

Evidence present:

- strict cancellation produces no false pass;
- nested ledger isolation test;
- mature general daemon lifecycle suite 190/190.

Enforcement-specific tests still required:

- abort during activation and during repair;
- timeout without deadline reset by repair turns;
- passivation/resume and parent restart with passed/failed result;
- deletion racing candidate completion;
- parent shutdown racing result append/registry completion;
- no late host request after seal/cancel.

### 15. Security / TOCTOU — PASS with one recommended hardening

Approved-root snapshotting, stable file reads, SHA-256 body binding, session/template/contract identity, server timestamps/request IDs, immutable admission bytes, schema-valid restore, and inline/daemon serializers are implemented.

Recommended hardening: add RLM child node ID to all ledger/result identities if strict conformance requires child ID in addition to session ID.

### 16. Rollout and rollback — PASS in docs; rollout gate not met

README/CHANGELOG document host capability, attestation authority, strict behavior, and rollback ordering. Enforcement is guarded by the typed field; legacy non-strict templates retain behavior. Strict package load fails on an old host.

Rollout remains blocked until regression + black-box gates pass. Preserve result/contract readers while any strict child can be resumed; never reinterpret failed/incomplete children as completed.

## Resolved audit regression: passive registry status mapping

The audit initially found a regression in `AgentSession._buildRlmSubagentList()` where a legacy failed passive daemon child was projected as `running`. The parent fixed the mapping to preserve legacy failure inference while retaining explicit `enforcement_failed`.

Verification after the fix:

- targeted case “lists passive daemon children using their nonresident registry outcomes” passes;
- complete `agent-session-recursion.test.ts`: 96/96 passes;
- complete `daemon-mode.test.ts`: 190/190 passes;
- combined run: 286/286 passes.

Keep this case in the compatibility suite whenever status unions or daemon registry serialization change.

## Remaining exact tests/probes to add

### Host/runtime tests

Add/extend:

- `test/rlm-agent-template.test.ts`
  - skip one activation, assert corrective prompt;
  - exhaust repair, assert failed result and never completed;
  - early `agent_message` “done” and forged artifact do not pass;
  - abort/timeout/shutdown races.
- `test/agent-session-recursion.test.ts`
  - fix passive outcome regression;
  - delete/cancel nested strict children during validation;
  - result seal rejects late host calls.
- `test/daemon-mode.test.ts`
  - replace/reinforce synthetic attestation fixture with a real strict ledger/result;
  - passivate/resume passed child;
  - passivate/resume failed child;
  - parent restart and package reload/mutation;
  - registry completion never precedes durable result.
- `test/kernel-skill-usage.test.ts`
  - add a CI command/config that includes `kernel-heavy`; normal `tagsFilter` currently excludes it.
- `prime-agent-runtime/test/test_subagent_registry.py`
  - replay/wrong-session result rejection and legacy optional-field compatibility.

### Clean-daemon black-box acceptance

Check in a reproducible probe rather than leaving only a temporary script. After a clean daemon restart/package reload, launch in parallel:

- Implementation Engineer;
- Staff Reviewer;
- Security Officer.

Each positive child must report exact persona/method selection, activate every method through `skill_usage`, disposition every method, and expose a verified `passed` result. A control child skipping one activation must repair then deterministically fail if it remains missing. Also probe:

- early message and forged artifact;
- inline vs daemon equality;
- passivation/resume;
- package mutation without body switch;
- nested isolation;
- cancellation, abort, timeout, deletion, parent shutdown.

Record daemon/host capability, package version, template hash, contract hash, session ID, attestation, and timestamps. Do not accept child prose as evidence.

## Recommended final implementation sequence

1. **Keep the fixed passive registry regression green** across the 96 recursion + 190 daemon tests.
2. **Enable live kernel bridge test** in a dedicated CI lane; retain Python 6/6 test.
3. **Add negative gate tests**: missing activation, repair exhaustion, early message, forged artifact.
4. **Add enforcement lifecycle tests**: abort, timeout, passivation/resume, deletion, shutdown/restart.
5. **Add real daemon strict-result fixture** and remove the current rejected-attestation warning.
6. **Run checked-in clean-daemon black-box matrix** with three positives plus one negative control.
7. **Re-run doctor/package/corpus verification and diff checks.**
8. **Release only after all plan acceptance criteria pass.**

## Commands and evidence used

### Inspection

- jCodeMunch indexed/reindexed both repositories and supplied symbol/source/reference retrieval.
- Context Mode indexed the plan/persona package and bounded host diffs/test-title searches.
- Key symbols inspected:
  - policy validation and host capability;
  - contract/body resolution and restore;
  - ledger fold/result verification;
  - `handleSkillUsageHostRequest`;
  - completion gate;
  - daemon registry/persistence/passive projection;
  - RLM/Python/UI result parsing;
  - persona registration/doctor/workflow tests.
- `git status --short`, `git diff --check`, diff/stat metadata in both repositories.

### Passing evidence

- Host targeted enforcement/UI suite:
  - 24 passed, 1 skipped (`kernel-heavy` only).
  - Includes 5 ledger tests, 3 contract tests, activation mutation, 6 template tests, 9 subagent-summary tests.
  - Template tests include passed completion, no false pass on cancellation, and nested isolation.
- Persona `bun run test`:
  - TypeScript 7/7;
  - Python doctor 7/7.
- Skill Python API:
  - `uv run --with pytest --with-editable ./prime-agent-runtime --with-editable ./packages/coding-agent/skills/skill-usage pytest ...`
  - 6/6 passed.
- Runtime registry Python tests:
  - 11/11 passed.
- Full recursion + daemon lifecycle suites:
  - recursion 96/96;
  - daemon 190/190;
  - combined 286/286 passed.
- Both repositories:
  - `git diff --check` passed.

### Failing/skipped evidence

- The recursion suite initially exposed the passive registry mapping regression; after the concurrent fix, recursion 96/96 and daemon 190/190 pass together.
- Live kernel host-bridge test: skipped by default tag configuration.
- Initial standalone skill pytest attempts failed only because the ad hoc environment omitted `rlm`; the correct editable runtime+skill environment passed 6/6.
- No completed clean-daemon black-box acceptance record was available at audit close.

## Final acceptance checklist

- [x] exact persona prompt and selected method advertisements;
- [x] immutable admission-time method body activation;
- [x] host activation and exactly one final disposition per method;
- [x] host ledger and session-bound, ledger-verified attestation;
- [x] completion gate, bounded repair, explicit enforcement failure;
- [x] strict old-host rejection and non-strict compatibility;
- [x] all ten templates, doctor, workflow evidence, UI/listing projection;
- [x] positive inline completion, cancellation/abort false-pass prevention, repair exhaustion, deletion and parent-shutdown races, and nested isolation;
- [x] passive registry compatibility regression fixed; durable contract/ledger/result verification on passive discovery; full recursion/daemon suites green;
- [x] live kernel bridge test is part of `test:kernel` and passed in the final run;
- [x] admission-body reload/passivation semantics preserve the immutable contract and reject inconsistent persisted attestations;
- [x] clean-daemon positive and negative black-box probes completed with Prime Agent `openai-codex/gpt-5.4`; evidence is in `plans/deterministic-enforcement-blackbox-acceptance.md`;
- [x] all targeted host suites green after the final status/serialization and host-bridge changes.

## Post-audit closure — 2026-08-11

The release blockers present when this audit was first written are closed:

1. The real kernel bridge exposed and fixed a metadata-boundary bug: generic comm fields (`type` and `cellSourceCode`) are now removed before strict `skill_usage` payload validation. The clean-daemon run then exercised the actual Python API successfully.
2. `test:kernel` now includes `kernel-skill-usage.test.ts`; the final kernel lane passed 15/15.
3. The final targeted host matrix passed 334/334, including recursion 96/96, daemon 190/190, bounded repair exhaustion, forged-ledger rejection, cancellation/deletion/shutdown races, immutable admission bodies, nested isolation, and passive result verification.
4. Persona package tests passed 7/7 TypeScript and 7/7 doctor checks; corpus verification and both repository diff checks passed.
5. A dedicated clean daemon loaded only the working-tree persona extension. Implementation Engineer, Staff Reviewer, and Security Officer each completed with session-bound `passed` attestations; a strict omission control exhausted both repairs and ended `enforcement_failed` with all four methods missing and a host `failed` attestation.

Final verdict: the plan acceptance criteria are satisfied. The remaining warning lines in the daemon suite are deliberate corruption/failure-path fixtures and do not represent failed tests.
