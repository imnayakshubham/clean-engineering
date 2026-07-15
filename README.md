# engineering-guardrails

An [Agent Skill](https://github.com/anthropics/skills) (the open `SKILL.md` standard) that enforces engineering discipline across the dev lifecycle — pattern preservation, minimalism (KISS/YAGNI/DRY/SOLID), security review, and context efficiency — to produce the smallest correct, secure, maintainable solution that follows the existing codebase.

It works with any agent that supports the standard — **Claude Code, Cursor, Codex**, and more.

## About

`engineering-guardrails` is a single, self-contained Agent Skill. When your AI coding agent picks it up, it steers the agent toward the **smallest correct, secure, maintainable change that preserves the existing codebase's deliberate decisions** — because the best code is often the code never written.

It fuses two disciplines that run continuously — before implementation, during it, at every major decision, in review, and before completion:

- **Guardrails** decide *what you may touch* — existing patterns, architecture, security boundaries, and API contracts are protected; new dependencies, abstractions, and architectural changes require explicit approval.
- **The laziness ladder** decides *how much you build* — question the requirement (YAGNI) → reuse what's in the codebase → stdlib → native platform feature → an already-installed dependency → one line → and only then, the minimum new code.

The result is boring, single-purpose diffs with the smallest safe blast radius, root-cause bug fixes, security that's never simplified away, and one runnable check left behind for non-trivial logic.

## Install

Install with the open [`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add imnayakshubham/engineering-guardrails
```

Add `-g` to install globally (for all your projects) instead of just the current one:

```bash
npx skills add imnayakshubham/engineering-guardrails -g
```

The CLI auto-detects whichever agents you have installed and places the skill in the right folder for each (`.claude/skills/`, `.cursor/skills/`, `.codex/skills/`, …).

## Usage

Once installed, **no configuration is needed** — the skill loads automatically whenever the agent detects the work is relevant: writing, modifying, refactoring, debugging, reviewing, or extending code, especially in existing or production systems and whenever architectural, abstraction, dependency, optimization, or security decisions are involved.

It also activates when you signal intent with phrases like *"be lazy"*, *"simplest solution"*, *"minimal solution"*, *"yagni"*, *"do less"*, or when you complain about over-engineering, bloat, boilerplate, or unnecessary dependencies.

### Intensity levels

The skill runs at three intensities. **`full` is the default**; switch at any time with `/engineering-guardrails lite|full|strict`. The level persists until you change it or the session ends.

| Level | Behavior |
| ----- | -------- |
| **lite** | Builds what's asked and names the lazier alternative in one line — you pick. Full security rules still apply. |
| **full** | Everything in the skill: requirement analysis, pattern discovery, the ladder, verification floor, and output discipline. *(default)* |
| **strict** | Production-critical work: always stop-and-ask on any ambiguity, always produce the minimal-vs-optimized comparison, always consult the detailed checklists before completion. |

Security rules, full comprehension of what the change touches, and the verification floor are **never** relaxed at any level.

## Repo structure

```text
.
├── README.md
├── LICENSE
└── skills/
    └── engineering-guardrails/
        ├── SKILL.md
        └── references/
            └── checklists.md
```

The skill lives in `skills/engineering-guardrails/` with a `SKILL.md` whose `name:` frontmatter matches the folder name. Heavy reference material — the security taxonomy, approval list, and completion checklists — is kept in `references/checklists.md` and loaded by the agent only when needed (progressive disclosure).

## License

[MIT](./LICENSE) © Nayak Shubham
