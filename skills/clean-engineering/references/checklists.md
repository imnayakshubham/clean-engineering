# clean-engineering — Detailed Checklists

Supporting checklists for `SKILL.md`. Load only the section its trigger calls for (see "When to load references" in `SKILL.md`); at **strict** intensity, load all sections before completion. The Restricted changes (approval) list lives in `SKILL.md` because it must be checked before the change, not here.

---

## Security Validation

Load before any security-sensitive decision. Evaluate the change for:

**Input Security** — validation, sanitization, type safety, boundary checking.

**Authentication** — authentication enforcement, authorization enforcement, permission boundaries.

**Data Security** — secrets handling, token handling, credential exposure, sensitive logging.

**Application Security** — SQL injection, XSS, CSRF, SSRF, path traversal, command injection, unsafe deserialization, dependency vulnerabilities.

**Operational Security** — stack trace leakage, error leakage, environment handling, production configuration safety.

If security assumptions exist: stop, document assumptions, request clarification. Security is always high stakes — never default-and-flag.

---

## Failure Conditions

Stop and ask when any of these is high stakes; default and flag when it is low stakes (Rule 1 defines both):

- requirements are ambiguous
- multiple interpretations exist
- assumptions become necessary
- architecture is unclear
- patterns conflict
- security assumptions appear
- scope expands unexpectedly
- optimization changes requirements
- the same fix has failed twice

At **strict** intensity, stop and ask on any ambiguity that materially affects the implementation; only trivial details with an obvious safe answer may be defaulted and flagged.

---

## Completion Checklist

Run during the final review of any non-trivial change. Any "no" means simplify, fix, or ask before declaring done.

### Correctness & security

- Requirements satisfied, including realistic edge cases? Existing behavior preserved unless the requirement changes it?
- Root cause fixed at the owning layer; relevant callers and execution paths checked (Rule 3)?
- Security boundaries and input validation preserved; no known vulnerability introduced or propagated (Security Validation, when triggered)?
- Meaningful error handling preserved, with no redundant defensive code added?

### Code quality

- Existing project patterns and utilities followed, and official framework conventions where the project has none (Rule 2)?
- Simplest maintainable implementation — no more complicated than the requirement?
- No unnecessary abstractions, helpers, nested functions, indirection, or decomposition?
- No near-identical functions, and nothing re-implemented that already exists in the codebase?
- Names that say what the thing actually does, and straightforward logic, with no clever compression to save lines?
- No unnecessary dependencies or configuration?
- Types and schemas reused and consistent; inputs and outputs typed where needed; no unnecessary `any`, unsafe casts, or suppressions; untrusted data validated at runtime (Phase 4 Types and schemas)?
- No unnecessary comments; any necessary comment short, plain, and only what's needed (Phase 4 Comments)?
- Everything written — names, comments, docs, commit messages, the summary — reads like a person wrote it; no robotic, formal, or filler wording (Rule 6)?

### Scope & verification

- No unrelated refactoring, files, or changes; diff single-purpose (Rule 5)?
- Restricted changes approved before implementation; encountered defects handled per Rule 2?
- No placeholders, stubs, mock data, or hardcoded results passed off as finished; code the change made dead removed?
- No test deleted, skipped, or weakened to make the change pass?
- APIs and packages used actually exist in the installed version?
- Meaningful checks — tests, type checker, linter, build, as the project uses them — actually executed, with real results or limitations reported (Phase 5)?
- Final diff reviewed?
