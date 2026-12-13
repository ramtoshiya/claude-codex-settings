---
name: test-audit
description: This skill should be used when the task is to "write a test", "change tests", "review test quality", "audit tests", "prune low-value tests", or "find duplicate tests". Apply automatically when authoring or modifying tests, or when the requested deliverable evaluates test quality, duplication, brittleness, or test-only production seams. Use the current task or delegated assignment, not a parent workflow's later implementation phase. Reading tests as evidence for research, source review, diagnosis, packaging, validation planning, or future coverage recommendations is not a test-quality audit. Do not invoke merely to inspect or run tests, explain behavior, or recommend tests without authoring them or assessing existing test quality.
---

# Test Audit

- Authoring gates each new/changed test; it never expands into an existing-suite audit.
- Audits: evaluate test quality within the requested scope, including read-only reviews;
  remove low-value proof in coherent owner batches; never chase deletion counts.
- Tests read as evidence for another task do not start an audit or cleanup campaign.
- Whole-subsystem campaign: read [references/campaign.md](references/campaign.md) first.

## Authoring gate

Before adding test, answer:

1. Protected observable behavior, invariant, or independent contract?
2. Credible regression that makes it fail?
3. Why existing proof misses it? Each contract: one primary owner at strongest
   boundary. Another layer needs distinct transport/lifecycle risk. Extend
   tables/shared fixtures; consolidate repeated setup.
4. Export, flag, wrapper, injection hook with no production caller needed?
   Move proof to real boundary instead.

- Use the repository testing guide for boundary and cost decisions.
- Regressions must fail pre-fix for intended reason, pass after repair; report
  unavailable baseline proof.
- One owner regression covers bug; never replay at every crossed layer.
- Behavior-preserving refactors should not break test.

## Junk patterns

- Reject self-comparisons, copied inventories, source greps,
  implementation/call-shape assertions, duplicate contracts, test-only seams,
  subject-generated expected values, mocks supplying asserted behavior.
- Fixtures must not fabricate owner receipts/order or claim persistence path
  never writes.
- Negative controls must fail at intended guard; names must match exercised behavior.
- Tests asserting a feature is off or excluded for a case must name the blocking
  precondition (name or adjacent comment), so lifting it fails the test.
- Auditing candidates: use [full checklist](references/audit.md#junk-patterns).

## Retention bar

- Keep independent API, SDK, protocol, config, migration, storage, security,
  platform, default, prompt-byte, generated-language, package, release,
  architecture, observable-ordering contracts. Static/slow ≠ disposable.
- Source inspection must survive identifier-only refactors and guard independent
  user-facing contract.
- Baseline failures may be bugs to repair, not tests to delete.

## Structural and anti-drift contract tests

- Keep architectural guards that stop a retired surface or cross-layer drift
  from returning: retired-surface tombstones, exhaustive allow/deny
  classification maps, single-seam AST checks, registry-to-QA or
  registry-to-doc parity tests. They own a contract, unlike copied inventories
  or source greps.
- Each guard must:
  - Assert a non-zero scanned file count (`scanned > 0`), so a walk that skips
    its root (`.`) or an empty glob fails.
  - Compare against canonical exported symbols, never a duplicated hardcoded list.
  - Keep exemptions narrow: tests and historical migrations only.
  - Name the canonical replacement in each tombstone.

## Audit and validation

- Start discovery with [candidate surfacing](references/surfacing.md), then apply its audit lessons.
- Before audit edit: read [candidate evidence and workflow](references/audit.md#candidate-evidence);
  inspect full owners/callers/history; record remaining proof before deletion.
- Delete obsolete production seams with tests; never optimize for deletion counts.
- Follow the repository testing guide; preserve active test checkouts;
  run owner and sibling tests plus required checks, then review the full diff.
- Report causes, retained contracts, proof/cost, production versus test LOC,
  follow-ups. Commit/push/land only with task authority.
