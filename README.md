# llm-configs

Behavioral guidelines for LLM coding agents — Claude Code, Codex, Cursor, and other agentic programming interfaces.

This repo is for instruction files that reduce common LLM coding failure modes: silent assumptions, overengineering, orthogonal edits, sycophancy, and poor confusion management.

It is based on patterns distilled from Andrej Karpathy's writing on LLM coding, then adapted into practical agent instructions you can drop into real projects.

---

## Current status

Today, this repo contains one general-purpose instruction file:

| File | For |
|------|-----|
| `AGENTS.md` | General-purpose behavioral rules that work well across multiple coding agents |

Agent-specific variants can be added over time, but the current file is intentionally portable.

---

## What's in `AGENTS.md`

`AGENTS.md` is organized around the failure modes it tries to prevent:

| Section | Failure mode addressed |
|--------|------------------------|
| § 0 Clarify Before Acting | Silent assumptions; picking an interpretation and running with it |
| § 1 Plan Before You Build | Starting implementation without a stated approach |
| § 2 Simplicity First | Bloated abstractions, overengineering, and YAGNI violations |
| § 3 Surgical Changes Only | Touching comments, code, or formatting outside task scope |
| § 4 Define Success, Then Loop | Weak imperative prompts that require constant hand-holding |
| § 5 Don't Be Sycophantic | Agreeing with bad approaches instead of pushing back |

---

## Install

### Claude Code

Use the contents of `AGENTS.md` as your project-level `CLAUDE.md`:

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/The-CerealDev/llm-configs/main/AGENTS.md
```

### Codex

Drop it in your project root as `AGENTS.md`:

```bash
curl -o AGENTS.md https://raw.githubusercontent.com/The-CerealDev/llm-configs/main/AGENTS.md
```

### Other agentic coding interfaces

If your tool supports a project instruction file, use `AGENTS.md` as the base config and rename or embed it to match that tool's convention.

### Append to an existing config

```bash
echo "" >> CLAUDE.md
curl https://raw.githubusercontent.com/The-CerealDev/llm-configs/main/AGENTS.md >> CLAUDE.md
```

---

## How to know it's working

- The agent asks clarifying questions before making risky assumptions
- Diffs only contain what you asked for
- Code is simple on the first pass instead of being overengineered
- The agent pushes back when your approach is flawed instead of silently agreeing
- Multi-step tasks come with a plan and a clear verification path

---

## Adding project-specific rules

These guidelines are meant to be composed with repo-specific constraints. Add your own rules below them:

```markdown
## Project Rules

- Use TypeScript strict mode
- All API endpoints must have tests
- Follow error handling patterns in `src/utils/errors.ts`
```

---

## Why this repo exists

Most agent failures are not model-intelligence failures. They are behavioral failures:

- acting on unstated assumptions
- writing far more code than needed
- editing adjacent code that wasn't part of the task
- failing to define success criteria
- agreeing with bad ideas instead of pushing back

This repo exists to make those failure modes less frequent across coding agents, not just one tool.

---

## Lineage

This repo builds on [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills), which distilled Karpathy-inspired guidance into a compact instruction file.

This version extends that approach with:

- an explicit anti-sycophancy rule
- stronger confusion management
- a comments-are-sacred rule for surgical edits
- a naive-then-optimize pattern for correctness-first development
- an explicit YAGNI rule against hypothetical future needs
- broader positioning across multiple agent runtimes

---

## License

MIT
