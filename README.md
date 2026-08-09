# llm-configs

Behavioral guidelines for LLM coding agents — Claude Code, Codex, Cursor, and other agentic programming interfaces.

Ten rules that reduce the most common LLM coding failure modes: silent assumptions, overengineering, orthogonal edits, sycophancy, "feels fixed" bugs, confident wrong diagnosis, and runaway loops.

Distilled from Andrej Karpathy's writing on LLM coding, then adapted into practical agent instructions you can drop into real projects.

---

## How this differs from the four-rule file

If you've seen the viral [andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) file, this repo starts from the same territory and extends it. The four-rule file tells an agent how to *write* code. The additions here tell it how to *monitor its own reasoning* — when to verify, when to stop, and when the pattern it's falling into has a name.

| | Four-rule file | This repo |
|---|---|---|
| Think before coding | ✅ | ✅ § 0–1, plus explicit confusion management |
| Simplicity / surgical edits | ✅ | ✅ § 2–3, plus YAGNI and comments-are-sacred |
| Goal-driven execution | ✅ | ✅ § 4, machine-verifiable "done" |
| Anti-sycophancy | — | ✅ § 5 |
| Test-first bug verification | — | ✅ § 6 |
| Debugging discipline | — | ✅ § 7 |
| Dependency discipline | — | ✅ § 8 |
| Actionable uncertainty | — | ✅ § 9 |
| Named failure modes + stop-on-recognition | — | ✅ Anti-patterns table |

The additions matter most in autonomous loops: verification rules carry more weight when no human reviews each iteration, and named failure modes stop a loop from compounding a wrong direction into thousands of lines.

---

## What's in the repo

| File | For |
|------|-----|
| `AGENTS.md` | The rules. Single source of truth, portable across agents |
| `CLAUDE.md` | One-line import (`@AGENTS.md`) so Claude Code picks the rules up automatically |
| `LICENSE` | MIT |

## What's in `AGENTS.md`

| Section | Failure mode addressed |
|--------|------------------------|
| § 0 Clarify Before Acting | Silent assumptions; picking an interpretation and running with it |
| § 1 Plan Before You Build | Starting implementation without a stated approach |
| § 2 Simplicity First | Bloated abstractions, overengineering, and YAGNI violations |
| § 3 Surgical Changes Only | Touching comments, code, or formatting outside task scope |
| § 4 Define Success, Then Loop | Weak imperative prompts that require constant hand-holding |
| § 5 Don't Be Sycophantic | Agreeing with bad approaches instead of pushing back |
| § 6 Verify, Don't Vibe | "Feels fixed" bugs with no reproducing test |
| § 7 Debugging Discipline | Confident wrong diagnosis from ambiguous errors |
| § 8 Dependencies Are Permanent | Reaching for a library the standard library replaces |
| § 9 Useful Uncertainty Only | Vague reassurance instead of actionable uncertainty |

Plus an anti-patterns quick-reference table naming four failure modes — Kitchen Sink, Wrong Abstraction, Optimistic Path, Runaway Refactor — with one instruction: recognize the pattern mid-task, stop immediately.

---

## Install

### Claude Code

Clone the repo or copy both files into your project root — `CLAUDE.md` imports `AGENTS.md` automatically:

```bash
curl -O https://raw.githubusercontent.com/The-CerealDev/llm-configs/main/AGENTS.md
curl -O https://raw.githubusercontent.com/The-CerealDev/llm-configs/main/CLAUDE.md
```

### Codex

Drop it in your project root as `AGENTS.md`:

```bash
curl -O https://raw.githubusercontent.com/The-CerealDev/llm-configs/main/AGENTS.md
```

### Other agentic coding interfaces

If your tool supports a project instruction file, use `AGENTS.md` as the base config and rename or embed it to match that tool's convention.

### Append to an existing config

```bash
echo "" >> CLAUDE.md
curl https://raw.githubusercontent.com/The-CerealDev/llm-configs/main/AGENTS.md >> CLAUDE.md
```

> **Only install instruction files you've read, from sources you trust.** A malicious CLAUDE.md can instruct an agent to take actions you never authorized. This one is short — read it before you use it.

---

## How to know it's working

- The agent asks clarifying questions before making risky assumptions
- Diffs only contain what you asked for
- Code is simple on the first pass instead of being overengineered
- The agent pushes back when your approach is flawed instead of silently agreeing
- Bug fixes come with a reproducing test, not "this should work now"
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

## Provenance

§ 0–5 build on [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills), which distilled Karpathy's January 2026 observations into a compact instruction file, extended here with an anti-sycophancy rule, stronger confusion management, a comments-are-sacred rule, the naive-then-optimize pattern, and an explicit YAGNI rule.

§ 6–9 and the named failure modes incorporate the loop-oriented rules from the ten-rule CLAUDE.md that circulated in June 2026, attributed to Karpathy after he joined Anthropic. **That attribution is unverified and Karpathy has not commented.** The rules are adopted here on merit, not provenance — evaluate them the same way.

---

## License

MIT
