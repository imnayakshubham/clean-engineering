# clean-engineering

*Think clearly. Code simply. Engineer responsibly.*

An [Agent Skill](https://github.com/anthropics/skills) (the open `SKILL.md` standard) that guides AI coding agents to behave like pragmatic senior engineers — following reliable existing patterns and producing the smallest correct, secure, maintainable change.

It uses the open Agent Skills format, which **Claude Code, Cursor, Codex**, and other agents read. It isn't tied to a language or framework: the rules are the same everywhere, and the agent follows the idioms of whatever stack it's in. It steers decisions; it doesn't guarantee perfect code.

## About

`clean-engineering` is a single, self-contained Agent Skill. When your coding agent picks it up, it steers toward the **smallest correct, secure, maintainable change that preserves the existing codebase's deliberate decisions** — because the best code is often the code never written.

- **Understand first** — the agent reads the relevant flow, callers, and existing patterns before changing anything, and fixes root causes at the layer that owns the behavior.
- **Restricted changes need approval** — adding, removing, or changing the version of a dependency, new tools or third-party services, destructive operations, architecture, schema, API contracts, auth, infrastructure, and build changes are never made without explicit approval.
- **Done means it works** — no placeholders, mock data, or hardcoded results passed off as finished, no tests deleted or weakened to get a pass, and no claim that something works unless it was actually run. If something couldn't be finished, the agent says so.
- **It stays on task** — it keeps following your instructions and the project's rules files, uses only APIs that exist in the installed version, removes code its change made dead, and leaves unrelated code alone.
- **No copy-paste functions** — it looks for an existing function before writing a new one, and writes one function with a parameter instead of several near-identical copies. Names say what the code actually does.
- **It asks before deciding for you** — when the agent sees a better approach, it says what the alternative is, why it may be better, and what the trade-offs are, then gives a recommendation and waits. Small details with an obvious default don't interrupt you.
- **Official patterns fill the gaps** — the existing codebase comes first; where it has no pattern, the agent follows the official conventions and docs of the language, framework, or library instead of inventing its own.
- **Everything reads like a person wrote it** — code, names, comments, docs, commit messages, and explanations are clear, short, and conversational, with no robotic or filler wording.
- **The solution ladder** decides *how much you build* — question the requirement (YAGNI) → reuse what's in the codebase → stdlib → native platform feature → an already-installed dependency → and only then, the minimum straightforward code. The agent takes the earliest step that *fully* meets the requirement, including correctness, security, and reliability.

Minimal means the fewest unnecessary concepts, not the fewest lines: no needless abstractions, helpers, indirection, extra files, or reusable components built before they're needed, but also no clever one-liners or dropped error handling. Comments are added only when the code can't explain itself, in one short, plain sentence. Where the project uses types or schemas (TypeScript, type hints, Zod, Pydantic, …), the agent reuses them, avoids `any` and type-check bypasses, validates untrusted data at runtime, and runs the type checker — without over-annotating or building elaborate types. The result is readable, boring, single-purpose diffs that follow the codebase's existing patterns, with the smallest safe blast radius, root-cause bug fixes, security that's never simplified away, and one runnable check left behind for non-trivial logic.

## Install

The skill lives in the [`imnayakshubham/clean-engineering`](https://github.com/imnayakshubham/clean-engineering) repository. Install with the open [`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add imnayakshubham/clean-engineering
```

Add `-g` to install globally (for all your projects) instead of just the current one:

```bash
npx skills add imnayakshubham/clean-engineering -g
```

The CLI auto-detects whichever agents you have installed and places the skill in the right folder for each (`.claude/skills/`, `.cursor/skills/`, `.codex/skills/`, …). If your agent isn't covered by the CLI, copy the `skills/clean-engineering/` folder into its skills folder.

## Usage

Once installed, **no configuration is needed** — the skill loads automatically when the agent is implementing features, fixing bugs, debugging, refactoring, or reviewing code — especially production, architecture, dependency, security-sensitive, or type/schema changes in an existing codebase.

It also activates when you ask for the simplest, minimal, or smallest safe change (*"be lazy"*, *"yagni"*, *"do less"*, *"no new dependency"*) or complain about over-engineering, unnecessary abstractions, bloat, or boilerplate. It is not meant for pure explanations, tutorials, or conceptual questions where no code is written, changed, or reviewed.

### Intensity levels

The skill runs at three intensities. **`full` is the default.** Switch by asking in plain language (*"use strict mode"*, *"switch to lite"*) — this works in any agent — or, in agents that support skill arguments (such as Claude Code), with `/clean-engineering lite|full|strict`. The level applies until you change it; if the agent can't tell which level is active, it uses `full`.

| Level | Behavior |
| ----- | -------- |
| **lite** | Less ceremony and reporting, same safeguards. Builds what's asked and names the lazier alternative in one line — you pick. No written pattern notes or minimal-vs-optimized comparisons; the briefest summary. |
| **full** | The complete default workflow: requirement analysis, pattern discovery, the ladder, implementation rules, and the verification floor. *(default)* |
| **strict** | Critical changes; adds review and approval discipline. Stops and asks on any ambiguity that materially affects the implementation (trivial details with an obvious safe answer may still be defaulted and flagged), a minimal-vs-optimized comparison for every significant decision, explicit confirmation for every restricted change, and all detailed checklists before completion. |

Correctness, security, understanding the code before changing it, approval for restricted changes (dependencies, new tools, schema, API contracts, auth, architecture, …), and the verification floor are **never** relaxed at any level.

## Repo structure

```text
.
├── README.md
├── LICENSE
└── skills/
    └── clean-engineering/
        ├── SKILL.md
        └── references/
            └── checklists.md
```

The skill lives in `skills/clean-engineering/` with a `SKILL.md` whose `name:` frontmatter matches the folder name. Rules needed before acting — context efficiency, natural writing, and the restricted-changes approval list — live in `SKILL.md`. Detailed supporting material is kept in `references/checklists.md` and loaded section by section only when triggered (progressive disclosure): the security taxonomy before security-sensitive decisions, failure conditions when ambiguity appears, the architecture checklist when a change crosses module boundaries, the frontend and accessibility checklist when it touches UI, the backend and APIs checklist when it touches server code, the performance checklist on hot paths, and the completion checklist at the final review of non-trivial changes.

## License

[MIT](./LICENSE) © Nayak Shubham
