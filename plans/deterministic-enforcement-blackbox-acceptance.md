# Deterministic persona enforcement — clean-daemon acceptance

Date: 2026-08-11

## Environment

- Host: freshly built Prime Agent from `/Users/taylor/Documents/Projects/03-tools/prime-agent-context-routing-clean`
- Daemon: dedicated fresh socket, stopped after the probe
- Extension discovery: disabled; only the working-tree `extensions/persona-teams.ts` was loaded explicitly
- Model source: Prime Agent `openai-codex/gpt-5.4` subscription
- External model services: none

## Host-verifiable results

| Probe | Template | Host status | Attestation status | Methods | Missing | Attestation SHA-256 |
|---|---|---:|---:|---:|---:|---|
| `accept-implementation-positive` | `prime/persona-team/implementation-engineer` | `completed` | `passed` | 4 | 0 | `f39dbcbd28f7deb63a5d2bb057a6dbcb1d6de7457bcd733e0957f6b0582a2d94` |
| `accept-reviewer-positive` | `prime/persona-team/staff-reviewer` | `completed` | `passed` | 4 | 0 | `d50da51f3aaa01d1a10610c5e8226c7a6b1057c1854fefef78d6e30170d7fee5` |
| `accept-security-positive` | `prime/persona-team/security-officer` | `completed` | `passed` | 3 | 0 | `f238495d1454babe788dee32f23d23e681626fcafb4a693914f7f5f90de340f5` |
| `accept-negative-strict` | `prime/persona-team/implementation-engineer` | `enforcement_failed` | `failed` | 4 | 4 | `e97c9ec08f2d8a100e8c4fd1f07cadec6e22fbf677a345cf5ec24393b762031c` |

The positive children activated every admission-time method body through `skill_usage` and submitted one final `not_applicable` disposition per method. Their host results had no missing methods or invalid records.

The strict negative child emitted candidate prose for all three bounded turns, never activated or dispositioned a method, and could not become `completed`. Its durable daemon registry entry records `skillEnforcementRequired: true`, `status: enforcement_failed`, a failed session-bound attestation, zero activated/applied/not-applicable methods, and all four contract methods in `missingMethods`.

An earlier negative candidate followed the corrective prompt and repaired its omissions; it correctly received a passed attestation and was excluded as a negative control. The replacement strict omission probe above demonstrates the fail-closed path.

## Verdict

PASS: three independent persona roles completed only with host-verifiable passed attestations, while the deliberate omission control ended `enforcement_failed` with a failed attestation after the clean daemon restart.
