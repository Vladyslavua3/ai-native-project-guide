# AI-Native Project Guide

A step-by-step guide to setting up projects that AI coding assistants (Claude Code, GitHub Copilot, Cursor) understand from the first second.

## What is an AI-native project?

A project where:
- **Documentation comes before code.** You describe what and why before writing how.
- **AI context files are first-class citizens.** `CLAUDE.md` and `AGENTS.md` are as important as `package.json`.
- **Every decision is recorded.** Architecture Decision Records (ADRs) capture the why behind every choice.
- **Documentation stays current.** A pre-commit hook blocks commits if `TODO.md` or `PROGRESS.md` aren't updated.
- **AI doesn't guess.** Behavioral principles force AI to ask instead of assume.

## Why?

Vercel's research found that `AGENTS.md` with compressed docs achieves **100% test pass rate** vs 53% without any documentation context. The difference isn't marginal — it's the difference between AI that works and AI that hallucinates.

This guide codifies the approach we use in production across multiple projects (Python/FastAPI APIs, Next.js admin panels, ML pipelines).

## Quick Start

Read the [full guide](GUIDE.md) or follow the checklist:

1. Create repo, init git
2. Write `CLAUDE.md` (behavioral principles + project context)
3. Write `AGENTS.md` (codebase structure, commands, workflows, anti-patterns)
4. Create `docs/` (PRODUCT.md, ARCHITECTURE.md, DECISIONS.md, TODO.md, PROGRESS.md)
5. Configure `.claude/settings.json` (permissions)
6. Add `.mcp.json` (Context7 for live library docs)
7. Set up pre-commit hook (enforces docs updates)
8. Initialize your framework (Next.js, FastAPI, etc.)
9. First commit

## Files Overview

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Behavioral principles + project context. First thing AI reads. |
| `AGENTS.md` | Development guide: structure, commands, style, anti-patterns. Universal across AI tools. |
| `docs/PRODUCT.md` | Why the project exists, who uses it, scope, roadmap |
| `docs/ARCHITECTURE.md` | Components, data flow, tech stack, modules |
| `docs/DECISIONS.md` | Every architectural decision in ADR format |
| `docs/TODO.md` | Task plan by phases with checkboxes |
| `docs/PROGRESS.md` | What was done, when, what was decided |
| `.claude/settings.json` | AI permissions (allow/deny tools) |
| `.mcp.json` | MCP servers (Context7 for live docs) |

## Key Principles

1. **Documentation is code.** Not "we'll write it later". Docs first, code second.
2. **AI must not guess.** If something is unclear — ask, don't assume.
3. **Every decision is recorded.** In 3 months you won't remember why you chose X. DECISIONS.md will.
4. **TODO/PROGRESS are always current.** The pre-commit hook guarantees this.
5. **Specificity wins.** `pnpm test -- --watch` beats "run tests in watch mode".

## Credits

Behavioral principles adapted from [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) on LLM coding pitfalls.

AGENTS.md approach validated by [Vercel's research](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals) showing 100% pass rate with docs in context.

## License

MIT
