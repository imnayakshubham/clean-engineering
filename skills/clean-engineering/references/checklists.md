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

## Architecture

Load when a change crosses a module or service boundary, adds a new module, or is a Restricted architectural change.

- Which module owns this behavior, and is the change going there rather than into a caller?
- What is each touched module responsible for? Does the change keep that, or blur it?
- Which way do dependencies point today? Does the change add one going the wrong way, or a cycle?
- Who owns this data — which module is allowed to write it? Is anything else now writing it directly?
- Is any new shared or global state introduced? Could it be passed in instead?
- Where does the transaction start and end? Can a failure halfway leave data half-written?
- For calls to an external service: what happens on timeout, failure, or a retry that runs twice?
- Does the change follow the existing domain boundaries, or reach across them for convenience?

Describe the boundary you found in a sentence before changing anything near it. If you can't, keep reading (Rule 3). Moving a boundary is a Restricted change.

---

## Frontend and accessibility

Load when a change touches UI. Follow the platform's own equivalents outside the web.

- Native elements first (`button`, `a`, `label`, `input`) before a `div` with handlers; headings and landmarks in order.
- Everything works by keyboard, in a sensible tab order, with a visible focus indicator.
- Focus goes somewhere sensible after a dialog opens or closes, or content changes.
- Every input has a label; validation errors are in text, tied to the field, and announced — not shown by color alone.
- Images and icon-only buttons have text alternatives.
- Text and controls meet the project's contrast standard (WCAG AA if it has none).
- ARIA only where a native element can't do the job; never to patch the wrong element.
- No avoidable re-renders or layout shift from the change; long lists and large assets handled the way the project already handles them.

---

## Backend and APIs

Load when a change touches server code: endpoints, data access, background jobs, or queues.

- Input is validated where it enters, and errors use the project's existing error shape and the right status code.
- Is the response or contract still compatible with existing clients? Changing it is a Restricted change.
- Every new endpoint or job has the same auth and permission checks as its neighbours (Security Validation).
- Is it safe to run twice — a retried request, a redelivered message, a job that restarts halfway?
- What happens when two requests hit the same data at once? No lost updates or check-then-write races.
- Writes that belong together succeed or fail together.
- Migrations are safe on existing data and can be rolled back; long ones don't lock a busy table.
- List endpoints have a limit or pagination; outbound calls have a timeout.
- Errors aren't swallowed. They're logged with enough context to debug, and without secrets or personal data.
- Connections, files, and other handles are released, including on the failure path.
- Settings come through the project's existing config mechanism, not hardcoded values.

---

## Performance

Load when the change is on a hot path, queries or loops over data, renders large lists, or the user asks for optimization.

- Is this path actually performance-sensitive — does it run per request, per item, per frame, or on large data? If not, stop here and write the clear version.
- Any query or network call inside a loop (N+1)? Any query fetching more rows or columns than it uses?
- Anything loading a whole dataset into memory that could be paged or streamed?
- For UI: does the change add work to every render that could run once?
- Measure before and after with the project's own tools and report the numbers. No measurement, no claim of improvement.
- No caching until a measurement says it's needed, and then say what invalidates it.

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
