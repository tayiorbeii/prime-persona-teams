# Deterministic Persona Method Enforcement Plan

**Status:** Proposed
**Owners:** Prime Agent runtime + Prime Persona Teams extension
**Scope:** Enforce that every persona subagent receives its immutable persona prompt and selected method bundle, activates every selected method, records an applied/not-applicable disposition, and cannot complete successfully until the host validates the resulting evidence.

## 1. Objective

Add a host-enforced contract on top of the existing persona extension. Prompt instructions remain useful guidance, but they must no longer be the only control. A persona child must be unable to reach a successful `completed` state when its prompt, scoped methods, activations, dispositions, or evidence are missing.

The enforcement must work identically for inline and daemon-hosted RLM children and survive passivation, resume, parent restart, and package reload boundaries without TOCTOU gaps.

## 2. Current state and gaps

The current implementation already provides several foundations:

- `prime.agent-template/v1` selects a persona prompt and a list of scoped skills.
- `resolveResourceScope()` snapshots each selected skill by name, path, and SHA-256.
- `ScopedResourceLoader` exposes selected hidden skills and appends the persona prompt inside a `<prime-agent-template>` block.
- RLM template metadata records the template and selected skill snapshot identities.
- Persona role prompts require inspecting relevant methods and reporting method-use evidence.

Remaining gaps:

1. The system prompt advertises skill name, description, and location, but does not inject the full Markdown method body.
2. Reading a `SKILL.md` through arbitrary filesystem or Context Mode paths is not attributable as a host-verified method activation.
3. No durable ledger records which selected methods were activated or applied.
4. A child can emit a final answer and become `completed` without satisfying the method instructions.
5. Parent-facing `agent_message` reports are candidate evidence and can claim compliance without a host attestation.
6. Inline/daemon propagation has previously diverged, so parity must be covered explicitly.

## 3. Enforcement semantics

For each selected persona method, require all of the following:

1. **Immutable availability:** the method name and content hash must match the admission-time snapshot.
2. **Activation:** the child must load the full method body through a host-owned activation API. Direct file reads do not count.
3. **Disposition:** after activation, the child must record exactly one final disposition:
   - `applied`: the method shaped the work and includes concrete evidence references.
   - `not_applicable`: the method was inspected but is not relevant, with a bounded justification.
4. **Completion validation:** every selected method must have a valid activation and disposition before the child may become successfully completed.
5. **Attestation:** the host emits a signed-by-process/hash-bound result entry that parents and workflows can verify without trusting child prose.

“Relevant methods only” remains supported through `not_applicable`, but every selected method must first be activated. This makes relevance decisions inspectable and prevents an agent from skipping a method it never read.

## 4. Proposed architecture

### 4.1 Extend the agent-template schema

Add a typed optional field to `AgentTemplateDefinitionV1` rather than hiding enforcement behavior in free-form metadata:

```ts
interface AgentTemplateSkillEnforcementV1 {
  schema: "prime.skill-enforcement/v1";
  mode: "required";
  requireActivation: true;
  requireDisposition: true;
  allowedDispositions: Array<"applied" | "not_applicable">;
  maxRepairTurns: number;
}
```

The persona extension will set this policy on all ten persona templates. Admission fails if enforcement references a skill outside `skills.include`, uses wildcards, or requests a tool unavailable to the child.

### 4.2 Resolve an immutable enforcement contract

At RLM admission, combine the template policy with `ResolvedResourceScope.skillSnapshots` to produce:

```ts
interface ResolvedSkillEnforcementContractV1 {
  schema: "prime.skill-enforcement-contract/v1";
  templateId: string;
  contractSha256: string;
  methods: Array<{ name: string; filePath: string; sha256: string }>;
  maxRepairTurns: number;
}
```

Persist this contract in the child session before the child becomes addressable. Pass exactly the same resolved contract through inline and daemon runtime constructors. On resume, restore and verify it against persisted snapshots rather than live package files.

### 4.3 Add a host-owned method activation API

Add a generic built-in Python skill, tentatively `skill_usage`, backed by host requests:

```python
activation = await skill_usage.activate(
    name="persona-team-clean-code",
    intent="review error handling and naming",
)

await skill_usage.disposition(
    name="persona-team-clean-code",
    status="applied",
    evidence=["artifact:review.md#finding-2", "test:unit/error-path"],
    summary="Applied the explicit-error and intention-revealing-name checks.",
)
```

`activate()` must:

- accept only methods in the child’s resolved contract;
- return the full immutable method body from the admitted snapshot;
- verify the content hash before returning it;
- append a host-created activation entry containing method name, hash, timestamp, tool-call/request ID, and intent;
- reject path-based aliases, unscoped skills, changed files, and forged hashes.

`disposition()` must:

- require a prior valid activation;
- validate the status and evidence schema;
- replace only the child’s prior draft disposition for that method;
- append a host-created durable entry rather than trusting child-written JSON.

Arbitrary reads of `SKILL.md` remain allowed for general work but do not satisfy enforcement.

### 4.4 Maintain a durable usage ledger

Use append-only session custom entries:

- `prime.skill-enforcement-contract/v1`
- `prime.skill-activation/v1`
- `prime.skill-disposition/v1`
- `prime.skill-enforcement-result/v1`

Derive current state by folding entries; do not trust mutable child artifacts as the source of truth. Include the contract hash and skill snapshot hash in every entry. Reject entries whose child/session/template identity does not match.

### 4.5 Gate RLM completion

Before an RLM child transitions to `completed`, validate the ledger:

- persona template metadata exists and matches the contract;
- all selected snapshots are present and unchanged;
- every method has at least one valid activation;
- every method has one final valid disposition;
- every `applied` disposition contains non-empty evidence;
- no unknown or duplicate-final method remains.

If incomplete:

1. Do not publish a successful completion.
2. Inject a bounded corrective prompt listing only missing/invalid requirements.
3. Allow up to `maxRepairTurns` repair turns.
4. If still incomplete, finish with a distinct `enforcement_failed`/error result, never `completed`.

Parent workflows must use the host result entry or RLM status as the completion authority. An `agent_message` saying “done” remains candidate evidence and cannot bypass the gate. Progress and escalation messages remain allowed.

### 4.6 Emit parent-verifiable attestation

On success, persist and expose:

```ts
interface SkillEnforcementResultV1 {
  schema: "prime.skill-enforcement-result/v1";
  status: "passed" | "failed";
  templateId: string;
  contractSha256: string;
  activatedMethods: string[];
  appliedMethods: string[];
  notApplicableMethods: string[];
  evidenceCount: number;
  completedAt: number;
}
```

Surface it through RLM subagent listing/inspection and typed workflow evidence. Persona orchestration should reject a role result lacking a matching `passed` attestation.

## 5. Implementation phases

### Phase 0 — Baseline and runtime parity

- Restart the active daemon and rerun the existing black-box persona composition probes.
- Capture a passing baseline proving persona prompt and selected skill names reach both inline and daemon children.
- Add a regression test that compares inline and daemon template metadata, prompt append, skill snapshots, and visible skill names.

**Gate:** Do not build enforcement on a runtime that still drops the underlying scope.

### Phase 1 — Typed schemas and contract resolution

Host files:

- `packages/coding-agent/src/core/extensions/agent-templates.ts`
- `packages/coding-agent/src/core/scoped-resource-loader.ts`
- `packages/coding-agent/src/core/rlm-runtime.ts`
- `packages/coding-agent/src/core/agent-session.ts`

Tasks:

- Add and validate `AgentTemplateSkillEnforcementV1`.
- Resolve the immutable contract from selected skill snapshots.
- Add contract hashes to template resolution metadata.
- Persist/restore contracts for inline and daemon runtimes.

### Phase 2 — Activation API and ledger

Host/runtime files:

- `packages/coding-agent/src/core/agent-session.ts`
- `packages/coding-agent/src/core/agent-session-services.ts`
- `packages/coding-agent/src/core/rlm-runtime.ts`
- `prime-agent-runtime/src/skill_usage/` (new built-in Python skill)
- corresponding kernel bootstrap and host-bridge registration

Tasks:

- Implement `skill_usage.activate`, `disposition`, and `status`.
- Return full snapshot-verified method content only through activation.
- Write host-created append-only ledger entries.
- Expose a compact status view listing missing methods and invalid dispositions.

### Phase 3 — Completion gate and repair loop

Host files:

- `packages/coding-agent/src/core/agent-session.ts`
- `packages/coding-agent/src/core/agent-session-runtime.ts`
- `packages/coding-agent/src/modes/daemon/daemon-mode.ts`
- RLM registry/listing types and serialization

Tasks:

- Validate the ledger at the child completion boundary.
- Add bounded corrective turns.
- Add explicit enforcement failure status and persisted result.
- Ensure cancellation, abort, timeout, passivation, deletion, and parent shutdown cannot produce a false pass.

### Phase 4 — Persona extension integration

Persona package files:

- `extensions/persona-teams.ts`
- `organization/roles/*.json`
- `organization/roles/*.md`
- `skills/persona-team/src/persona_team/__init__.py`
- `test/package-visibility.test.ts`

Tasks:

- Enable required enforcement for all ten templates.
- Keep `defaultMethods`, template `skills.include`, prompt method lists, and enforcement method lists identical.
- Update doctor to fail when enforcement is absent or misaligned.
- Update role prompts to explain the activation/disposition workflow without duplicating method bodies.

### Phase 5 — Workflow evidence and UX

- Add enforcement attestation to typed persona workflow records.
- Show activated/applied/not-applicable/missing counts in agent inspection UI.
- Make failure messages actionable without exposing hidden sibling/root skills.
- Document that parent agents must check host attestation rather than child prose.

### Phase 6 — Release and migration

- Keep enforcement optional for non-persona v1 templates.
- Fail closed for persona templates that declare required enforcement.
- Add a package/host compatibility check so an older host rejects, rather than silently ignores, the persona enforcement field.
- Version schemas and document rollback.

## 6. Test plan

### Unit tests

- Template enforcement schema accepts valid exact skill names and rejects unknown names/wildcards.
- Contract hashes are deterministic and include template ID, policy, and skill snapshots.
- Activation returns the admitted body and hash.
- Unscoped, mutated, aliased, and missing methods are rejected.
- Disposition before activation is rejected.
- `applied` without evidence is rejected.
- `not_applicable` requires activation and justification.
- Direct file reads do not alter the ledger.

### Runtime integration tests

- Inline and daemon children receive identical contracts.
- All methods activated/dispositioned permits completion.
- Missing one method triggers a repair turn.
- Exhausted repair turns produce enforcement failure, not completion.
- A forged artifact or assistant claim cannot satisfy the gate.
- Early `agent_message` completion claims do not create a pass.
- Passivation/resume preserves the ledger and contract hash.
- Package mutation after admission is detected without switching to the new body.
- Nested persona children maintain isolated ledgers.

### Persona package tests

For every role, assert exact equality among:

- role `defaultMethods`;
- Markdown “Permitted methods” list;
- template `skills.include`;
- enforcement contract method list.

### Black-box acceptance test

Launch Implementation Engineer, Staff Reviewer, and Security Officer templates in parallel. Each must:

1. report the injected persona identity;
2. enumerate exactly its selected methods;
3. activate every selected method through `skill_usage`;
4. submit applied/not-applicable dispositions;
5. reach `completed` only with a host `passed` attestation.

A control child that skips one activation must deterministically fail.

## 7. Security and TOCTOU requirements

- Resolve all skill paths inside approved package roots.
- Bind activation to the admission-time SHA-256 snapshot.
- Never reread an unverified live file as the authoritative body.
- Keep ledgers child/session/template scoped; siblings and parents cannot write them.
- Host timestamps and request IDs must be generated server-side.
- Restore only schema-valid entries with matching contract hashes.
- Treat child prose and artifacts as untrusted evidence references.
- Ensure daemon and inline serializers cover every enforcement field.

## 8. Acceptance criteria

Implementation is complete only when:

- every persona child receives its full persona prompt and exact selected skill advertisements;
- every selected method body is retrievable through the host activation API;
- every selected method has a host-recorded activation and disposition;
- incomplete children cannot reach successful completion;
- a successful child exposes a parent-verifiable `passed` attestation;
- inline, daemon, resumed, and nested children behave identically;
- doctor and package tests fail on any prompt/skill/enforcement mismatch;
- the black-box positive and negative persona probes pass after a clean daemon restart.

## 9. Rollback

- Guard the completion gate behind the typed template enforcement field; templates without it retain existing behavior.
- Keep schema v1 readers able to ignore stored enforcement result entries, but never let an old host admit a persona package that declares required enforcement.
- Roll back by disabling enforcement in the package only after confirming the host rejects the now-unsupported strict workflow, rather than silently downgrading it.
