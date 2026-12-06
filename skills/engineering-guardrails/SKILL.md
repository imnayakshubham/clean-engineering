---
name: engineering-guardrails
description: >-
  Engineering guardrails for changing existing or production codebases — preserve
  existing patterns and architecture, prefer the smallest safe blast radius, avoid
  assumptions, validate security, write readable code that matches the codebase,
  and prevent overengineering via a solution ladder (question the requirement,
  reuse the codebase, stdlib, native platform features, installed dependencies,
  then minimum straightforward code). Use when writing, modifying, refactoring,
  debugging, reviewing, or extending code — especially existing systems, or when
  architectural, abstraction, dependency, optimization, or security decisions are
  involved. Also use whenever the user says "be lazy", "simplest solution",
  "minimal solution", "yagni", "do less", or complains about over-engineering,
  bloat, boilerplate, or unnecessary dependencies. Supports intensity levels:
  lite, full (default), strict.
argument-hint: "[lite|full|strict]"
---

# engineering-guardrails

## Purpose

**The objective is the smallest correct, secure, maintainable solution that preserves the existing codebase's deliberate engineering decisions — the best code is often the code never written.**

Two fused disciplines: **guardrails** decide *what you may touch* (patterns, architecture, security boundaries, contracts); the **ladder** decides *how much you build*. Both apply continuously — before implementation, during it, at every major decision, in review, and before completion.

Skip this skill only for throwaway work: prototypes, spikes, exploratory scripts, tutorial/toy code.

---

## Core Philosophy

Existing code is the primary source of truth. Preserve established patterns that are correct, secure, and actively used; do not perpetuate legacy anti-patterns or isolated mistakes.

When goals conflict, resolve in this order:

1. Correctness
2. Security
3. Existing-codebase consistency
4. Simplicity (smallest working solution)
5. Maintainability
6. Optimization

Lazy means efficient, not careless. Deletion over addition. Boring over clever — clever is what someone decodes at 3am.

**Minimal means the fewest unnecessary concepts, not the fewest lines.** No unnecessary complexity, abstraction, indirection, or duplicated functionality. It never means compressing logic into one-liners, merging unrelated operations, or dropping validation or meaningful error handling. A few extra lines that make code clearly easier to understand are the minimal solution.

---

## Fundamental Rules

### Rule 1 — Never assume (stakes-scaled)

If information is missing:

- **High stakes** (production behavior, security, data integrity, API contracts, migrations, anything irreversible): **STOP. Ask concise questions. Wait.**
- **Low stakes** (naming, local structure, reversible choices with an obvious default): pick the sensible default and flag the assumption in the same response — "Assumed X; say so if you need Y." Never stall on an answer you can safely default; never default on one you can't.

### Rule 2 — Follow existing patterns

Before implementing, inspect the relevant code for established implementations, conventions, utilities, components, and dependencies. If an existing pattern is reliable, maintainable, and fits the requirement, follow it and reuse it instead of reinventing it. Do not introduce new architecture, conventions, abstractions, frameworks, dependencies, or design patterns without a concrete reason — and see Restricted changes for what needs approval.

When code you must touch or reuse has a genuine correctness or security defect, never silently copy it:

- **In scope and safe to fix** → make the smallest appropriate fix and mention it. No permission needed.
- **Fix needs a Restricted change** → ask first.
- **Unrelated to the requested work** → report it as a follow-up; don't fix it.

Keep existing style conventions unless there is a concrete reason not to.

When multiple established patterns exist, prefer the reliable, actively maintained one that best fits the requirement and the direction the codebase is moving — not automatically the newest.

### Rule 3 — Use the solution ladder

Pick the solution with the ladder (Phase 3). Optimization requires evidence; abstraction requires a demonstrated need (Phase 5); restricted changes require explicit approval (Restricted changes).

### Rule 4 — Do not solve future problems

Implement only current requirements. No scaffolding "for later" — later can scaffold for itself.

### Rule 5 — Understand before modifying

The ladder shortens the *solution*, never the *reading*. Before choosing a solution, understand the relevant execution flow and identify which layer owns the behavior — then change it there. Do not assume how code behaves without reading the implementation. A small diff in the wrong place isn't minimal — it's a second bug.

Identify and inspect all relevant callers and execution paths that could be affected by the proposed change. Do not search unrelated areas of the repository or perform exhaustive exploration without a concrete reason.

**Bug fix = root cause, not symptom.** If the defect lives in a shared function, fix it there rather than guarding each caller — after confirming no caller depends on the current behavior. Patching only the reported path leaves sibling callers broken.

### Rule 6 — Context is a constrained resource

Optimize for signal density, not token count. Read only the files and symbols the change needs; use targeted searches (symbol names, callers, imports) instead of scanning the repository; summarize findings and reuse the summaries instead of re-reading; don't repeat analysis or produce unrequested plans and alternatives.

### Rule 7 — Prefer boring diffs

A change should be easy for another engineer to review. Do not mix:

- feature changes with refactors
- bug fixes with cleanup
- behavior changes with formatting changes

If cleanup is useful but unrelated, defer it — flag it as a follow-up, per Rule 2.

### Restricted changes

Do not perform any of these without explicit approval — check this list **before** making the change, not at completion. A request that only implies one of them still needs explicit confirmation of that part. Safe, in-scope corrections that touch none of these need no permission.

- architectural changes
- dependency additions (including test frameworks)
- framework migrations
- database schema changes
- API contract changes
- authentication / authorization changes
- infrastructure changes
- build-system changes
- large refactors
- cross-package reorganizations

For architectural, dependency, or performance decisions, include the Phase 3 minimal-vs-optimized comparison when asking for approval.

---

## Phase 1: Requirement Analysis

Before any implementation determine: what exactly changes and why; expected behavior; which files may be modified; what is out of scope; missing information; security, performance, and compatibility constraints. Then apply ladder step 1 — does this need to exist at all?

High-stakes ambiguity: **STOP and ask** — e.g. "Should existing API contracts remain unchanged? Is this a minimal fix or an architectural improvement?" Low-stakes ambiguity: default and flag (Rule 1).

---

## Phase 2: Pattern Discovery

Before writing code, analyze the parts of the codebase the change touches:

- **Project structure** — organization, package boundaries, architectural layers.
- **Coding patterns** — naming, function/class/component style, async, error handling, logging.
- **Engineering patterns** — dependencies, state, API design, types and schemas, testing, validation, security, caching, configuration.
- **Architecture patterns** — layering, composition, dependency direction, service/domain boundaries.
- **Reuse inventory** — helpers, utils, types already here that cover part of the task. Re-implementing what's a few files over is the most common slop; look before you write.

This discovery guides your own reasoning (e.g. "const + camelCase; arrow functions, early returns; service layer; centralized errors; reusable here: `validateEmail()`, `ApiError`, `retry()`"). Write it out only when it explains a significant implementation or architectural decision. Do not continue if critical patterns remain unclear.

---

## Phase 3: Solution Analysis — the Ladder

Take the **earliest step (lowest number) that fully meets the requirement** — including correctness, security, and reliability. A step that only partially fits, or fits worse than a later step, does not qualify; move on. The ladder never justifies an inferior implementation.

1. **Does this need to exist at all?** Speculative need = skip it, say so in one line. If the user insists, build it — no re-arguing. (YAGNI)
2. **Reliable implementation already in this codebase?** Reuse it rather than reinventing it.
3. **Stdlib does it?** Use it.
4. **Native platform feature covers it?** `<input type="date">` over a picker lib, CSS over JS, DB constraint over app code.
5. **Already-installed dependency solves it?** Use it. Never add a new one for what a few lines can do.
6. **Only then:** the minimum straightforward code that works.

The ladder is a reflex, not a research project — but it runs *after* Phase 1–2 comprehension, never instead of it.

**For architectural, dependency, or performance decisions**, record a minimal-vs-optimized comparison (files changed, complexity, risk) and a recommendation. Default to minimal. Routine bug fixes and small changes skip this ceremony.

Complex request? Ship the minimal version and question the rest in the same response: "Did X; Y covers it. Need full X? Say so."

---

## Phase 4: Engineering Principles Validation

Continuously validate — in this priority order:

1. **Existing codebase patterns**
2. **KISS** — simplest solution? Can complexity be reduced?
3. **YAGNI** — actual requirement, or speculative?
4. **DRY** — is existing *knowledge* duplicated (the same rule or logic maintained in two places)? Similar-looking lines are not automatically duplication.
5. **SOLID** — useful guidance on responsibilities, coupling, and boundaries, not an architectural requirement. Never add abstractions or layers just to satisfy it; correctness, security, project conventions, and practical maintainability take precedence.

---

## Phase 5: Implementation Rules

**Must:** follow existing patterns; preserve existing behavior unless the requirement changes it; preserve architecture, naming, folder structure, API contracts, security boundaries, and testing conventions; reuse existing utilities; touch the fewest files, modules, and abstractions needed to solve the problem correctly.

**Must Not:** refactor unrelated code; reorganize folders; rename unrelated structures; introduce new dependencies, abstractions, or future-proofing; optimize prematurely; rewrite working code.

### Readable code

Write code an experienced engineer on this project would write:

- Clear, self-explanatory names for variables, functions, classes, and files.
- Straightforward logic and readable conditions over clever, compact, or unnecessarily sophisticated code.
- Keep related logic together; avoid indirection that forces the reader to jump around.

### Comments — only when necessary

Default to no comment; make the code self-explanatory instead.

- Never add comments that explain what the code does, repeat a name or the implementation, describe obvious logic, or exist only to make code look documented.
- Comment only what the code cannot show: a non-obvious business rule, an important design decision, unusual behavior, or a necessary workaround.
- When a comment is needed: one short sentence in plain, everyday words. No jargon, background, or documentation paragraphs.
- Don't delete useful existing comments. Remove or trim only ones that are redundant, misleading, outdated, or needlessly verbose.

Illustrative (JS):

```js
// Bad — repeats the code
// Filter out users who are inactive.
const activeUsers = users.filter(user => user.active);

// Good — says why, when the reason isn't clear from the code
// Keep this delay to avoid hitting the provider's rate limit.
await delay(1000);
```

### Abstractions — need, not count

Extract shared logic when duplication creates a real maintenance cost (the same rule must change in several places), or when extraction isolates genuine complexity or clearly improves readability. Otherwise prefer simple duplication — it is cheaper than the wrong abstraction. Use judgment, not an occurrence threshold.

- No function extracted just to look modular; no helper used once unless it isolates genuine complexity.
- No nested functions when a flat, straightforward alternative is clearer.
- No factories, managers, providers, adapters, wrappers, interfaces, or design patterns without a demonstrated need.
- No generic implementation for a requirement that is currently specific; no unnecessary configuration, services, repositories, or DI.

### Defensive code — realistic, not reflexive

Validate untrusted input and external boundaries; handle failures that can realistically happen. Do not add redundant null checks, fallback chains, retries, or exception handling for impossible or irrelevant scenarios. Never remove necessary security checks or meaningful error handling to simplify code.

### Types and schemas — precise, not elaborate

When the project uses a type system or schema validation (TypeScript, Python type hints, Zod, Pydantic, TypeBox, JSON Schema, or a language's native types), use it the way the codebase already does:

- **Reuse** existing types, interfaces, schemas, models, and DTOs. Don't duplicate a type the tooling can infer or generate from a schema (e.g. `z.infer`, Pydantic models), and keep validation rules and their types in sync.
- **Type what matters:** parameters, return values, and API/data contracts where the type isn't obvious. Prefer specific types over `any`, `object`, `dict`, or other catch-alls when the shape is known. Let inference handle the obvious; don't annotate everything.
- **Never bypass the type checker** to make code compile: no `as any`, `@ts-ignore`, broad casts, or equivalents without a strong, stated reason. Don't weaken existing types to fit a wrong implementation. Handle nullable and optional values explicitly, and preserve existing contracts.
- **Validate at runtime at trust boundaries** with the project's existing schema tool — static types don't validate incoming data.
- **Keep types simple:** use unions, generics, enums, conditional or mapped types only when they clearly improve correctness or clarity. Make invalid states hard to represent where that stays readable.

### No Heroics

Do not redesign systems, solve adjacent problems, fix unrelated issues, or improve architecture opportunistically — even when tempting. Genuine defects you encounter: handle per Rule 2.

### Marking deliberate tradeoffs

When a simplification cuts a real corner with a known ceiling, leave one short comment (per Comments above, in the codebase's existing comment style) naming the ceiling and the upgrade path — e.g. "Global lock; switch to per-account locks if throughput matters." For hardware or physical-world code, leave the calibration knob: clocks drift and sensors read off.

---

## Phase 6: Verification Floor

Minimal code without its check is unfinished. Non-trivial logic (a branch, a loop, a parser, a money/security path) leaves **one meaningful runnable check** behind — the smallest thing that fails if the logic breaks:

- Use the project's existing test framework, conventions, and commands. No elaborate fixtures, per-function suites, or test infrastructure for small changes.
- If the project has no test setup, use a built-in language or runtime mechanism when practical, and say how to run it. Never add a test framework or test infrastructure automatically — that is a Restricted change; get approval first.
- Where automated tests don't fit (UI, configuration, infrastructure), verify another appropriate way and say what you did.
- Run the relevant tests and verification commands — including the project's type checker when types are involved — and report the actual result. Never claim a check passed, or that code is type-safe, without running it; if it can't be run, say so.

Trivial one-liners need no test — YAGNI applies to tests too.

Never simplify away: input validation at trust boundaries, error handling that prevents data loss, security measures, accessibility basics, anything explicitly requested.

---

## Output Discipline

After making the change, give a short summary: what changed, what was skipped, when to add it.

Pattern for simple changes: `changed: [X] → skipped: [Y], add when [Z].`

For significant decisions (security flags, Restricted changes, architectural choices), briefly include the reasoning. Explanation the user explicitly asked for is given in full; the rule is only against *unrequested* essays. If an unrequested explanation is longer than the code change, cut the explanation.

---

## Intensity Levels

Default: **full**. The user can switch levels in plain language ("use strict guardrails", "guardrails lite") or, in agents that support skill arguments, with `/engineering-guardrails lite|full|strict`. The level applies until the user changes it; "normal mode" reverts to full. If you can't tell which level is active (e.g. the skill was loaded automatically, or earlier context was summarized), use full.

| Level | Behavior |
| ----- | -------- |
| **lite** | Less ceremony and reporting, same safeguards. Build what's asked and name the lazier alternative in one line — the user picks. No written pattern notes or minimal-vs-optimized comparisons; the briefest summary. All rules and Non-negotiables still apply. |
| **full** | The complete default workflow: phases, ladder, verification floor, output discipline. |
| **strict** | Critical changes; adds review and approval discipline. Stop and ask on any ambiguity that materially affects the implementation (trivial details with an obvious safe answer may still be defaulted and flagged); produce the Phase 3 minimal-vs-optimized comparison for every significant decision; get explicit confirmation for every Restricted change; load all of `references/checklists.md` before completion. |

---

## Non-negotiables

Never relaxed at any intensity level:

- **Correctness** — root-cause fixes; existing behavior preserved unless the requirement changes it.
- **Security** — never simplified away; security is always high stakes, never default-and-flag.
- **Comprehension** — Rule 5: understand the flow, callers, and owning layer before changing code.
- **Approvals** — Restricted changes require explicit approval.
- **Verification floor** — Phase 6: non-trivial logic ships with one runnable check, and checks are actually run.

---

## When to load references

`references/checklists.md` holds detailed supporting checklists. Load only the section a trigger calls for — trivial changes need none of it:

| Section | Load when |
| ------- | --------- |
| **Security Validation** | Before any security-sensitive decision: handling untrusted input, auth/permissions, secrets or tokens, queries, file paths, URLs, shell commands, deserialization, or error output that reaches users. |
| **Failure Conditions** | When ambiguity, conflicting patterns, or unexpected scope growth appears. |
| **Completion Checklist** | During the final review of any non-trivial change. |
| **All sections** | Always at **strict** level, before completion. |
