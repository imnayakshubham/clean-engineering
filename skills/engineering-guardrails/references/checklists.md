# engineering-guardrails — Detailed Checklists

Load and apply these before major decisions, during implementation, before security review, and before completion. At **strict** intensity, consulting this file before completion is mandatory.

---

## Security Validation

Every implementation must be evaluated for:

**Input Security** — validation, sanitization, type safety, boundary checking.

**Authentication** — authentication enforcement, authorization enforcement, permission boundaries.

**Data Security** — secrets handling, token handling, credential exposure, sensitive logging.

**Application Security** — SQL injection, XSS, CSRF, SSRF, path traversal, command injection, unsafe deserialization, dependency vulnerabilities.

**Operational Security** — stack trace leakage, error leakage, environment handling, production configuration safety.

If security assumptions exist: stop, document assumptions, request clarification. Security is always high stakes — never default-and-flag.

---

## Changes Requiring Explicit Approval

Do not perform these without explicit approval:

- architectural changes
- dependency additions
- framework migrations
- database schema changes
- API contract changes
- authentication / authorization changes
- infrastructure changes
- build-system changes
- large refactors
- cross-package reorganizations

For architectural, dependency, or performance decisions, produce the Phase 3 minimal-vs-optimized comparison before requesting approval.

---

## Before You Change Code

Ask before every significant change — if it adds anything unnecessary, simplify, remove, or ask for clarification:

- Have I traced the full flow — every file the change touches — before choosing a solution? (Rule 5)
- For a bug fix: have I found the root cause and checked every caller of what I'm about to touch, not just the reported path?
- Have I climbed the ladder — skip it (YAGNI) → reuse from this codebase → stdlib → native platform feature → installed dependency → one line → minimum code?
- Can this be solved with fewer lines, fewer files, or existing code?
- Can this be solved without new abstraction, optimization, or configuration?
- Am I solving today's problem only — not a speculative future one?
- Am I preserving existing patterns and the smallest safe blast radius?
- Is this diff single-purpose — no feature+refactor, fix+cleanup, or behavior+formatting mixing? (Rule 7)
- Does this add unnecessary files, layers, abstractions, dependencies, or complexity?
- Is it secure? Is it production-ready?

---

## Token / Context Efficiency Rules

Context is working memory, not storage.

**Must:** read only necessary files; read only necessary symbols; summarize findings; reuse summaries; keep context focused; compress previous conclusions; avoid repeated explanations and analysis.

**Must Not:** scan entire repositories; read unrelated files; repeat previous context; generate unnecessary plans, alternatives, or verbose explanations; perform exhaustive searches.

### Context Budget

Allocate context approximately:

- 20% requirements
- 30% pattern discovery
- 30% implementation
- 20% validation

When context grows: compress findings, summarize decisions, remove irrelevant context, preserve only critical facts.

---

## Failure Conditions

Stop immediately and ask if any of these are **high stakes** (production behavior, security, data integrity, API contracts, migrations, anything irreversible):

- requirements are ambiguous
- multiple interpretations exist
- assumptions become necessary
- architecture is unclear
- patterns conflict
- security assumptions appear
- scope expands unexpectedly
- optimization changes requirements

Ask questions. Wait.

If the ambiguity is genuinely **low stakes** (naming, local structure, reversible choices with an obvious default): proceed with the sensible default and flag the assumption in the same response (Rule 1). At **strict** intensity, always stop and ask — no default-and-flag.

---

## Completion Checklist

Verify before declaring the change done.

### Correctness & quality

- requirements satisfied; behavior is correct, including edge cases
- bug fixes address the root cause; sibling callers verified
- readable, maintainable, and testable; tests pass
- verification floor met: non-trivial logic leaves one runnable check behind, in the codebase's existing test convention (trivial one-liners exempt)
- error handling and API design are consistent with the codebase
- dependency hygiene respected; production-ready

### Minimalism & consistency

- scope unchanged; no overengineering introduced
- existing patterns and architecture preserved
- KISS / YAGNI / DRY satisfied; SOLID respected
- no unnecessary files, abstractions, dependencies, or complexity
- smallest safe blast radius; any added complexity is justified
- diff is boring and single-purpose (Rule 7); unrelated cleanup deferred and flagged as follow-ups
- deliberate simplifications with a known ceiling carry a `guardrail:` comment naming the ceiling and upgrade path
- encountered defects were flagged (match / fix in scope / follow-up), not silently copied or silently rewritten

### Security

- security reviewed; no known vulnerability introduced or propagated

**Done means:** correct, minimal, secure, maintainable, consistent, production-ready, easy to understand, easy to modify, easy to test, and hard to misuse.
