# AI Usage

Untangle was built with [Claude Code](https://claude.ai/code) — Anthropic's AI coding assistant — under human review throughout.

---

## How AI was used

Claude Code wrote the implementation: components, composables, tests, scripts, and configuration. Every piece of generated code was read, reasoned about, and approved by a human before it was committed. Nothing was merged that the author couldn't explain and defend.

The AI accelerated execution. It did not substitute for the upstream thinking: the problem definition, the intended audience, the design decisions, and the architectural choices were all made before a line of code was written.

---

## The philosophy behind this

AI in code generation, used well, is a force multiplier for people who already know what they're building and why. The value isn't in outsourcing thinking — it's in compressing the distance between intention and implementation.

Generated code that you can't read, reason about, or defend is technical debt with a particularly insidious origin: you didn't even write it. That standard applies here. The test suite (231 unit tests, 106 end-to-end tests) exists in part because AI-generated code demands the same scrutiny as any other — arguably more, because it can be confidently wrong in ways that are hard to spot without domain knowledge.

The strongest case for AI in code generation isn't speed. It's that it makes capability more democratically available — enabling people closer to problems to build solutions, without waiting on resourcing pipelines. That only holds, though, if those people bring rigour to what they're asking the tool to do.

In short: AI writes the code; you own the architecture, the judgement, and the outcome.

---

## What this means in practice

- **The codebase is human-owned.** Every architectural decision, every tradeoff, every naming choice reflects deliberate human judgement, not model defaults.
- **The tests are real.** They weren't generated as an afterthought; they exist because the author needed confidence that the code does what it claims.
- **Contributions are welcome.** Whether you write code yourself, use AI assistance, or some combination — the standard is the same: code you can read, understand, and stand behind.
