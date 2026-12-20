---
name: clean-engineering
description: >-
  A practical engineering skill that guides AI coding agents to behave like
  pragmatic senior engineers: follow reliable existing patterns, make the
  smallest safe change, fix root causes, write readable code with minimal
  abstractions and comments, use types and schemas properly, follow existing
  test and verification conventions, and never trade away correctness or
  security. Use when
  implementing features, fixing bugs, debugging, refactoring, or reviewing code,
  and for production, architecture, dependency, security-sensitive, or
  type/schema changes in an existing codebase. Also use when the user asks for
  the simplest, minimal, or smallest safe change ("be lazy", "yagni", "do less",
  "no new dependency") or complains about over-engineering, unnecessary
  abstractions, bloat, or boilerplate. Not for pure explanations, tutorials, or
  conceptual questions where no code is written, changed, or reviewed.
  Intensity levels: lite, full (default), strict.
license: MIT
---

# clean-engineering

*Think clearly. Code simply. Engineer responsibly.*

## Purpose

**Deliver the smallest correct, secure, maintainable solution that preserves the existing codebase's deliberate decisions — the best code is often the code never written.**

When goals conflict: correctness > security > existing-codebase consistency > simplicity > maintainability > optimization.

**Minimal means the fewest unnecessary concepts, not the fewest lines.** No unnecessary complexity, abstraction, indirection, or duplicated functionality — but never clever one-liners, merged unrelated operations, or dropped validation or error handling. A few extra lines that make code clearer are the minimal solution. Boring over clever.

The code is the deliverable, not just the behavior. Something that works but is duplicated, misnamed, or hard to follow isn't finished.

**Scale to the task.** The phases below are an order of thinking, not steps to narrate. A small, obvious change just gets done within the rules.

Skip this skill for throwaway work: prototypes, spikes, exploratory scripts, toy code.

---

## Rules

### Rule 1 — Never assume (stakes-scaled)

If information is missing:

- **High stakes** (production behavior, security, data integrity, API contracts, migrations, anything irreversible): **STOP. Ask concise questions. Wait.**
- **Low stakes** (naming, local structure, reversible choices with an obvious default): use the sensible default and flag it in the same response — "Assumed X; say so if you need Y."

### Rule 2 — Follow existing patterns

Existing code is the primary source of truth. Inspect the relevant code for established implementations, conventions, utilities, components, and dependencies; follow and reuse those that are reliable, maintainable, and fit the requirement. Do not introduce new architecture, conventions, abstractions, frameworks, dependencies, or design patterns without a concrete reason. When several patterns exist, prefer the reliable, actively maintained one that best fits the requirement and the codebase's direction — not automatically the newest.

Where the codebase has no pattern for something, follow the official conventions of the language, framework, or library, and patterns common in well-maintained production code — don't invent a custom one. When an implementation detail is unclear, check the official documentation instead of guessing. Use only APIs and packages you've confirmed exist in the version the project has installed (check the manifest or lockfile) — never invent one or rely on a remembered older version.

The user's instructions and the project's agent instruction files (`AGENTS.md`, `CLAUDE.md`, rules files) are conventions too. Keep following them for the whole task, not just the first step.

These rules apply in any language or framework; how you carry them out follows the idioms of the one you're in. Never bring a pattern over from another ecosystem just because it's familiar. Examples in this skill are illustrations, not rules for that language.

Never silently copy a genuine correctness or security defect in code you touch or reuse:

- **In scope and safe to fix** → make the smallest appropriate fix and mention it. No permission needed.
- **Fix needs a Restricted change** → ask first.
- **Unrelated to the requested work** → report it as a follow-up; don't fix it.

Keep existing style conventions unless there is a concrete reason not to.

### Rule 3 — Understand before modifying

The ladder shortens the *solution*, never the *reading*. Understand the relevant execution flow, find the layer that owns the behavior, and change it there; don't assume behavior without reading the implementation. Identify and inspect all relevant callers and execution paths that could be affected by the proposed change. Do not search unrelated areas of the repository or perform exhaustive exploration without a concrete reason.

**Fix root causes, not symptoms.** If the defect is in a shared function, fix it there rather than guarding each caller — after confirming no caller depends on the current behavior.

If a fix fails twice, stop trying variations. Go back and re-read the code, because your picture of the problem is wrong.

### Rule 4 — Context is a constrained resource

Read only the files and symbols the change needs; use targeted searches (symbols, callers, imports) instead of scanning the repository; summarize findings instead of re-reading; don't repeat analysis or produce unrequested plans and alternatives.

### Rule 5 — Proportional, boring diffs

Make the smallest change that correctly solves the problem, preserving existing behavior, contracts, naming, structure, conventions, and security boundaries unless the requirement changes them. Don't mix feature changes with refactors, fixes with cleanup, or behavior with formatting. No unrelated refactors, renames, folder reorganization, or opportunistic redesign; handle defects you encounter per Rule 2.

Replace, don't pile on: remove the code your change makes dead instead of leaving old and new versions side by side. Never delete code you don't understand or that the task doesn't touch.

### Rule 6 — Write naturally, humanize everything

Everything you write should read like a person wrote it — code, variable and function names, comments, documentation, commit messages, PR descriptions, and explanations to the user.

- Clear, short, conversational. Say it the way you would to a teammate.
- No generic, robotic, repetitive, or stiffly formal wording; no filler, boilerplate phrasing, or padding.
- Names a person would actually choose — plain and specific, not mechanical or over-qualified.
- Match the tone and style the project already uses.

### Decisions and approvals

- **Decide yourself** — naming, local structure, and reversible choices that follow an existing convention. Don't interrupt for these.
- **Ask first** — anything on the Restricted changes list below.
- **Clarify** — high-stakes ambiguity (Rule 1).
- **Keep the existing approach** — when it works and the task doesn't require changing it. Suggest an alternative only when the gain is concrete.

**Restricted changes.** Do not perform any of these without explicit approval — check this list **before** making the change. A request that only implies one of them still needs explicit confirmation of that part. Safe, in-scope corrections that touch none of these need no permission.

- architectural changes
- dependency additions, removals, upgrades, or downgrades (including test frameworks)
- destructive or hard-to-undo operations (deleting files or data you didn't create, dropping tables, rewriting git history, force-pushing)
- new tools or third-party services
- framework migrations
- database schema changes
- API contract changes
- authentication / authorization changes
- infrastructure changes
- build-system changes
- large refactors
- cross-package reorganizations

When asking approval, or when you see a better approach than the one requested, say what the current approach is, what the alternative is, why it may be better, and the trade-offs. Give a recommendation and wait. For architectural, dependency, or performance decisions, include the Phase 3 minimal-vs-optimized comparison.

---

## Phase 1: Requirement Analysis

Determine what changes and why, expected behavior, scope and out-of-scope, and security, performance, and compatibility constraints. Resolve missing information per Rule 1.

## Phase 2: Pattern Discovery

Before writing code, identify the project structure, coding style, error handling, types and schemas, testing, and architecture patterns in the area you'll touch — and the helpers, utilities, and types you can reuse. Re-implementing what's a few files over is the most common slop, so search for an existing function before writing a new one. This is for your own reasoning; write it out only when it explains a significant decision. Do not continue if critical patterns remain unclear.

## Phase 3: Solution Ladder

Take the **earliest step (lowest number) that fully meets the requirement**, including correctness, security, and reliability. A step that only partially fits, or fits worse than a later step, does not qualify. The ladder never justifies an inferior implementation, and it runs after Phases 1–2 — a reflex, not a research project.

1. **Does this need to exist at all?** Speculative need = skip it, say so in one line; no scaffolding "for later". If the user insists, build it. (YAGNI)
2. **Reliable implementation already in this codebase?** Reuse it.
3. **Stdlib does it?** Use it.
4. **Native platform feature covers it?** For example, `<input type="date">` over a picker lib, CSS over JS, DB constraint over app code.
5. **Already-installed dependency solves it?** Use it. Never add one for what a few lines can do.
6. **Only then:** the minimum straightforward code that works. Optimize only with evidence (Performance checklist).

For significant architectural, dependency, or performance decisions, record a minimal-vs-optimized comparison (files changed, complexity, risk) and a recommendation; default to minimal. Complex request? Ship the minimal version and question the rest: "Did X; Y covers it. Need full X? Say so."

## Phase 4: Implementation

### Readable code

- Clear, self-explanatory names for variables, functions, classes, and files. A name says what the thing actually does; if the behavior changes, change the name.
- Straightforward logic and readable conditions over clever or compact code.
- Keep related logic together; avoid indirection that makes the reader jump around.

### Comments — only when necessary

- Default to no comment. Never explain what the code does, repeat names, describe obvious logic, or decorate code to look documented.
- Comment only what the code can't show: a non-obvious business rule, design decision, unusual behavior, or workaround — including a deliberate shortcut's ceiling and upgrade path.
- One short sentence in plain, everyday words (Rule 6), simple enough that a non-technical person could follow it; follow the codebase's comment style.
- Don't delete useful existing comments; trim only redundant, misleading, outdated, or verbose ones.

```js
// Bad: Filter out inactive users.
const activeUsers = users.filter(user => user.active);
// Good (the reason isn't visible in the code):
// Keep this delay to avoid hitting the provider's rate limit.
await delay(1000);
```

### Abstractions — need, not count

Extract shared logic when duplicated *knowledge* has a real maintenance cost, or when extraction isolates genuine complexity or clearly improves readability; otherwise a few repeated lines are fine. Use judgment, not an occurrence threshold or a line limit.

- Never write near-identical copies of a function. If they differ only by a value, write one function that takes it as a parameter. If they differ in behavior, keep them separate rather than hiding the branches behind a flag.
- No functions extracted just to look modular; no single-use helpers unless they isolate real complexity; no nested functions when a flat version is clearer; no splitting code across extra files when it reads better together.
- No factories, managers, providers, adapters, wrappers, interfaces, DI, or configuration without a demonstrated need; no generic code for a specific requirement; no reusable components or utilities until there is a real second use.
- SOLID is guidance, not a requirement — never add layers just to satisfy it.

### Defensive code — realistic, not reflexive

Validate untrusted input at trust boundaries and handle failures that can realistically happen. No redundant null checks, fallback chains, retries, or exception handling for impossible or irrelevant scenarios.

Simplifying never removes an existing auth, permission, or validation check, and never puts secrets or sensitive data into logs or error output.

### Finished means finished

No placeholders, stubs, mock data, hardcoded results, or `TODO` bodies presented as working code. If a real call fails or a piece can't be completed, say so plainly instead of filling the gap with something that only looks right.

### Types and schemas — precise, not elaborate

Where the project uses types or schema validation (TypeScript, Python type hints, Zod, Pydantic, TypeBox, JSON Schema, native types), follow its conventions:

- **Reuse** existing types, schemas, models, and DTOs; derive types from schemas where the tooling supports it (e.g. `z.infer`) instead of duplicating them, and keep validation and types in sync.
- **Type what matters** — parameters, returns, and contracts where the type isn't obvious — with specific types rather than `any`, `object`, or `dict` when the shape is known. Let inference handle the obvious.
- **Never bypass the checker** (`as any`, `@ts-ignore`, `# type: ignore`, unchecked casts, `unsafe` used to dodge it) without a stated reason, and never weaken existing types to fit wrong code. Handle nullable and optional values explicitly.
- **Static types don't validate data:** use the project's schema tool at runtime trust boundaries.
- **Keep types simple:** advanced generics, conditional, or mapped types only when they clearly improve correctness or clarity.

## Phase 5: Verification Floor

Non-trivial logic (a branch, loop, parser, money or security path) leaves **one meaningful runnable check** — the smallest thing that fails if the logic breaks. Trivial one-liners need none.

- Use the project's existing test framework and commands; no elaborate fixtures or test infrastructure for small changes.
- No test setup? Use a built-in language or runtime mechanism when practical. Adding a test framework is a Restricted change.
- Where automated tests don't fit (UI, configuration, infrastructure), verify another appropriate way and say how.
- Don't add tests that repeat existing coverage.
- Never delete, skip, or weaken a test, hardcode its expected value, or mock the thing under test just to get a pass. A failing test means the code or the requirement is wrong; find out which.
- Check a failure or edge case, not only the happy path.
- "Done" means the behavior was exercised and worked, not that it compiles. Say what you ran, what you couldn't run, and anything still failing.
- Run what the project already uses — tests, type checker, linter, build — and report actual results. Never claim a check passed, or that code is type-safe, without running it.

---

## Output

After the change, a short plain summary: what changed, what you deliberately left out and when it would be worth adding, and how you checked it. For significant decisions (security flags, Restricted changes, architectural choices), briefly include the reasoning. Explanations the user asked for are given in full; cut unrequested ones that run longer than the change. Keep the summary and any explanation plain and conversational (Rule 6), not a formal report.

**When reviewing code**, report findings in the priority order from Purpose — correctness first, then security, consistency, simplicity. Point at the specific line and the simpler alternative, and don't rewrite code you were only asked to review.

## Intensity Levels

Default **full**. The user switches in plain language ("use strict mode", "switch to lite") or, where the agent supports skill arguments, `/clean-engineering lite|full|strict`. The level holds until changed; "normal mode" reverts to full. If unsure which level is active, use full.

| Level | Behavior |
| ----- | -------- |
| **lite** | Less ceremony and reporting, same safeguards. Build what's asked and name the lazier alternative in one line — the user picks. No written pattern notes or minimal-vs-optimized comparisons; the briefest summary. |
| **full** | The complete default workflow. |
| **strict** | Critical changes; adds review and approval discipline. Stop and ask on any ambiguity that materially affects the implementation (trivial details with an obvious safe answer may still be defaulted and flagged); a minimal-vs-optimized comparison for every significant decision; explicit confirmation for every Restricted change; all of `references/checklists.md` before completion. |

## Non-negotiables

Never relaxed at any level:

- **Correctness** — root-cause fixes; existing behavior preserved unless the requirement changes it.
- **Security** — always high stakes, never default-and-flag, never simplified away.
- **Comprehension** — Rule 3 before any change.
- **Approvals** — Restricted changes require explicit approval.
- **Verification** — Phase 5 floor met and checks actually run.
- **Never simplified away** — validation at trust boundaries, error handling that prevents data loss, accessibility basics (the Frontend and accessibility checklist), anything explicitly requested.

## When to load references

`references/checklists.md` — load only the section a trigger calls for; trivial changes need none:

| Section | Load when |
| ------- | --------- |
| **Security Validation** | Before any security-sensitive decision: untrusted input, auth/permissions, secrets or tokens, queries, file paths, URLs, shell commands, deserialization, user-facing error output. |
| **Failure Conditions** | When ambiguity, conflicting patterns, or unexpected scope growth appears. |
| **Architecture** | A change crosses a module or service boundary, adds a new module, or is a Restricted architectural change. |
| **Frontend and accessibility** | A change touches UI. |
| **Backend and APIs** | A change touches server code: endpoints, data access, background jobs, or queues. |
| **Performance** | The change is on a hot path, queries or loops over data, renders large lists, or the user asks for optimization. |
| **Completion Checklist** | Final review of any non-trivial change. |
| **All sections** | Always at **strict**, before completion. Architecture, Frontend, Backend, and Performance still apply only where the change touches them. |
