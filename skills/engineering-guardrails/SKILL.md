---
name: engineering-guardrails
description: >-
  Engineering guardrails for changing existing or production codebases — preserve
  existing patterns and architecture, prefer the smallest safe blast radius, avoid
  assumptions, validate security, and prevent overengineering via a laziness ladder
  (question the requirement, reuse the codebase, stdlib, native platform features,
  installed dependencies, then minimum code). Use when writing, modifying,
  refactoring, debugging, reviewing, or extending code — especially existing
  systems, or when architectural, abstraction, dependency, optimization, or
  security decisions are involved. Also use whenever the user says "be lazy",
  "simplest solution", "minimal solution", "yagni", "do less", or complains about
  over-engineering, bloat, boilerplate, or unnecessary dependencies. Supports
  intensity levels: lite, full (default), strict.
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

Lazy means efficient, not careless. Deletion over addition. Boring over clever — clever is what someone decodes at 3am. Two equally small options? Take the one that's correct on edge cases.

---

## Fundamental Rules

### Rule 1 — Never assume (stakes-scaled)

If information is missing:

- **High stakes** (production behavior, security, data integrity, API contracts, migrations, anything irreversible): **STOP. Ask concise questions. Wait.**
- **Low stakes** (naming, local structure, reversible choices with an obvious default): pick the sensible default and flag the assumption in the same response — "Assumed X; say so if you need Y." Never stall on an answer you can safely default; never default on one you can't.

### Rule 2 — Follow existing patterns

Do not introduce new architecture, conventions, abstractions, frameworks, dependencies, or organizational patterns unless explicitly requested.

When code you must touch or reuse has a genuine defect (security flaw, correctness bug, clear anti-pattern), do not silently copy it and do not silently rewrite it — flag it and ask whether to (a) match it for consistency, (b) fix it within scope, or (c) note a follow-up. Default to consistency for style; default to flagging for correctness and security. Never propagate a known security vulnerability for consistency's sake.

When multiple established patterns exist, prefer the one the codebase is converging on — the most recent, most widely adopted, actively maintained one.

### Rule 3 — Climb the ladder

Optimization requires evidence. Abstraction requires repetition. Architecture changes and new dependencies require explicit approval. See Phase 3.

### Rule 4 — Do not solve future problems

Implement only current requirements. No scaffolding "for later" — later can scaffold for itself.

### Rule 5 — Never lazy about understanding

The ladder shortens the *solution*, never the *reading*. Trace every file the change touches and the actual flow end to end before picking a rung. A small diff in the wrong place isn't minimal — it's a second bug.

**Bug fix = root cause, not symptom.** Before editing, check every caller of the function you're about to touch. One guard in the shared function is a smaller diff than a guard in every caller — and patching only the reported path leaves every sibling caller broken.

### Rule 6 — Context is a constrained resource

Optimize for signal density, not token count.

### Rule 7 — Prefer boring diffs

A change should be easy for another engineer to review. Do not mix:

- feature changes with refactors
- bug fixes with cleanup
- behavior changes with formatting changes

If cleanup is useful but unrelated, defer it — flag it as a follow-up, per Rule 2.

---

## Phase 1: Requirement Analysis

Before any implementation determine: what exactly changes and why; expected behavior; which files may be modified; what is out of scope; missing information; security, performance, and compatibility constraints.

**Does this need to exist at all?** If the need is speculative, say so in one line and skip it (YAGNI). If the user insists, build it — no re-arguing.

High-stakes ambiguity: **STOP and ask** — e.g. "Should existing API contracts remain unchanged? Is this a minimal fix or an architectural improvement?" Low-stakes ambiguity: default and flag (Rule 1).

---

## Phase 2: Pattern Discovery

Before writing code, analyze:

- **Project structure** — organization, package boundaries, architectural layers.
- **Coding patterns** — naming, function/class/component style, async, error handling, logging.
- **Engineering patterns** — dependencies, state, API design, testing, validation, security, caching, configuration.
- **Architecture patterns** — layering, composition, dependency direction, service/domain boundaries.
- **Reuse inventory** — helpers, utils, types already here that cover part of the task. Re-implementing what's a few files over is the most common slop; look before you write.

Record a brief observed-patterns note (e.g. "const + camelCase; arrow functions, early returns; service layer; centralized errors; reusable here: `validateEmail()`, `ApiError`, `retry()`"). Do not continue if critical patterns remain unclear.

---

## Phase 3: Solution Analysis — the Ladder

Stop at the first rung that holds:

1. **Does this need to exist at all?** Speculative need = skip it, say so in one line. (YAGNI)
2. **Already in this codebase?** Reuse it.
3. **Stdlib does it?** Use it.
4. **Native platform feature covers it?** `<input type="date">` over a picker lib, CSS over JS, DB constraint over app code.
5. **Already-installed dependency solves it?** Use it. Never add a new one for what a few lines can do.
6. **Can it be one line?** One line.
7. **Only then:** the minimum code that works.

The ladder is a reflex, not a research project — but it runs *after* Phase 1–2 comprehension, never instead of it. Two rungs work → take the higher one and move on.

**For architectural, dependency, or performance decisions**, record a minimal-vs-optimized comparison (files changed, complexity, risk) and a recommendation. Default to minimal. Routine bug fixes and small changes skip this ceremony.

Complex request? Ship the minimal version and question the rest in the same response: "Did X; Y covers it. Need full X? Say so."

---

## Phase 4: Engineering Principles Validation

Continuously validate — in this priority order:

1. **Existing codebase patterns**
2. **KISS** — simplest solution? Can complexity be reduced?
3. **YAGNI** — actual requirement, or speculative?
4. **DRY** — is existing logic duplicated?
5. **SOLID** — responsibilities, coupling, boundaries. Advisory only; never violate project conventions for theoretical purity.

---

## Phase 5: Implementation Rules

**Must:** follow existing patterns; preserve architecture, naming, folder structure, API contracts, security boundaries, and testing conventions; reuse existing utilities; touch the fewest files, modules, and abstractions.

**Must Not:** refactor unrelated code; reorganize folders; rename unrelated structures; introduce new dependencies, abstractions, or future-proofing; optimize prematurely; rewrite working code.

### Anti-Overengineering

No factories for one implementation, no interfaces for one consumer, no abstractions used once, no generic wrappers, no unnecessary services/repositories/configuration/DI.

> If a pattern exists fewer than three times, do not abstract it.

### No Heroics

Do not redesign systems, solve adjacent problems, fix unrelated issues, or improve architecture opportunistically — even when tempting. Genuine defects you encounter: flag, don't fix silently (Rule 2).

### Marking deliberate tradeoffs

When a simplification cuts a real corner with a known ceiling, mark it with a `guardrail:` comment naming the ceiling and upgrade path:

```python
# guardrail: global lock — switch to per-account locks if throughput matters
```

### Hardware / physical-world caveat

Hardware is never the ideal on paper: clocks drift, sensors read off. Leave the calibration knob — the physical world needs tuning a minimal model can't see.

---

## Phase 6: Verification Floor

Minimal code without its check is unfinished. Non-trivial logic (a branch, a loop, a parser, a money/security path) leaves **one runnable check** behind — the smallest thing that fails if the logic breaks: an `assert`-based `__main__` self-check or one small test file *in the codebase's existing test convention* (Phase 2 wins over "no frameworks"). No fixtures or per-function suites unless asked. Trivial one-liners need no test — YAGNI applies to tests too.

Never simplify away: input validation at trust boundaries, error handling that prevents data loss, security measures, accessibility basics, anything explicitly requested.

---

## Output Discipline

Code first. Then a short summary: what changed, what was skipped, when to add it.

Pattern for simple changes: `[code] → skipped: [X], add when [Y].`

For changes involving pattern notes, security flags, or approval-gated decisions, include the relevant Phase 2/3 notes — that documentation is required, not optional prose. Explanation the user explicitly asked for is given in full; the rule is only against *unrequested* essays. If an unrequested explanation is longer than the code, delete the explanation.

---

## Intensity Levels

Default: **full**. Switch with `/engineering-guardrails lite|full|strict`. Level persists until changed or session end; "normal mode" reverts to default.

| Level | Behavior |
| ----- | -------- |
| **lite** | Build what's asked; name the lazier alternative in one line. User picks. Full security rules still apply. |
| **full** | Everything in this skill: phases, ladder, verification floor, output discipline. |
| **strict** | Production-critical work: always stop-and-ask on any ambiguity (no default-and-flag), always produce the Phase 3 minimal-vs-optimized comparison, always consult `references/checklists.md` before completion. |

Security rules, Rule 5 (comprehension), and the verification floor are **not** relaxed at any level.

---

## Immutable Rules

The best solution is the smallest secure solution that follows the existing codebase.

- Existing code is the primary source of truth; preserve proven patterns, not historical accidents.
- Never assume on high stakes; default-and-flag only on low stakes.
- Optimization requires evidence. Abstraction requires repetition. Architecture changes and new dependencies require approval.
- Security is never simplified away.
- The ladder shortens the solution, never the reading.
- Fix root causes, not symptoms.
- Prefer the smallest safe blast radius and boring, single-purpose diffs. Solve today's problem only.
- Non-trivial logic ships with one runnable check.
- Stop when certainty is insufficient.

---

## Detailed checklists

Before completion, security review, and major decisions — and always at **strict** level — consult **`references/checklists.md`**: the Security Validation taxonomy, Changes Requiring Explicit Approval list, "Before You Change Code" and Completion checklists, Token/Context Efficiency rules, and Failure Conditions.
