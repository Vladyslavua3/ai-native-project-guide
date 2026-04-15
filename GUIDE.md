# AI-Native Project Setup Guide

Step-by-step guide to creating projects that AI coding assistants (Claude Code, GitHub Copilot, Cursor) understand from the first second. Documentation is always current, decisions are recorded, and AI follows behavioral rules instead of guessing.

## Philosophy

1. **Documentation before code.** Describe what and why before writing how.
2. **AI reads first.** CLAUDE.md and AGENTS.md are the first things AI sees. They must be perfect.
3. **Specificity > generalities.** `pnpm test -- --watch` beats "run tests in watch mode".
4. **Enforced updates.** Pre-commit hook blocks commits without updated TODO and PROGRESS.
5. **Behavioral rules.** AI must ask instead of assume.

## Steps

### 1. Create the repository

```bash
mkdir my-project
cd my-project
git init
git checkout -b main
```

### 2. Create CLAUDE.md

The first and most important file. AI reads it on every launch. Structure:

```markdown
# Project Name

## Behavioral Principles

### 1. Think Before Coding
Don't assume. Don't hide confusion. Surface tradeoffs.
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

### 2. Simplicity First
Minimum code that solves the problem. Nothing speculative.
- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- If you wrote 200 lines and it could be 50, rewrite it.

### 3. Surgical Changes
Touch only what you must. Clean up only your own mess.
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- Every changed line should trace directly to the user's request.

### 4. Goal-Driven Execution
Define success criteria. Loop until verified.
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"

## What is this

[1-2 sentences: what the project does]

## Stack

[List of technologies]

## Documentation — read before working

| File | Contents |
|------|---------|
| `AGENTS.md` | How to develop: structure, commands, workflow, anti-patterns |
| `docs/PRODUCT.md` | Why the project exists, users, scope |
| `docs/ARCHITECTURE.md` | Components, data flow, tech stack |
| `docs/DECISIONS.md` | Decisions made (ADR format) |
| `docs/TODO.md` | Task plan |
| `docs/PROGRESS.md` | What was done |

## Documentation tracking

**MANDATORY BEFORE EVERY COMMIT:**
1. Update `docs/TODO.md` — mark completed tasks
2. Update `docs/PROGRESS.md` — write what was done
3. Include both files in the commit

Pre-commit hook will block the commit if docs are not updated.
```

**Key rules for CLAUDE.md:**
- Don't mention other projects ("this replaces X" — unnecessary)
- Don't write who does what — the repo is for the whole team
- Don't assume facts — if unsure, ask the project owner
- Keep the file short — details belong in separate docs/

### 3. Create AGENTS.md

Development guide: how to work with the project. Structure:

```markdown
# Project Name — Development Guide

## Codebase Structure
[Full directory tree with description of each folder]

### Key Entry Points
[Which file is responsible for what]

## Build Commands
[Exact commands: dev, build, test, lint]

## Testing
[Commands + patterns: how to run a single test, how to capture output]

## Adding a New [Feature/Page/Endpoint]
[Step-by-step workflow for common tasks]

## Code Style
[Specific rules: TypeScript strict, naming, imports]

## Environment Variables
[List of all env vars with descriptions]

## Commit and PR Style
[MANDATORY before commit: update TODO + PROGRESS]

## Boundaries — DO NOT Modify Without Asking
[Files that must not be touched]

## Anti-Patterns
[Specific "don't do this" with explanations why]
```

**For Next.js projects:** run `npx @next/codemod@canary agents-md` — adds a compressed index of current Next.js documentation (achieves 100% vs 53% without it, per Vercel's testing).

### 4. Create documentation (docs/)

```bash
mkdir docs
```

Minimum file set:

| File | Description | When to write |
|------|-----------|-------------|
| `docs/PRODUCT.md` | Why the project exists, users, use cases, scope, roadmap | Immediately — before code |
| `docs/ARCHITECTURE.md` | Components, data flow, tech stack, modules | Immediately — before code |
| `docs/DECISIONS.md` | ADR: context → alternatives → decision → rationale | With every decision |
| `docs/TODO.md` | Task plan by phases, task checklist | Immediately + update constantly |
| `docs/PROGRESS.md` | What was done, when, what decisions were made | After every session |

**Additional files (as needed):**

| File | When needed |
|------|-----------|
| `docs/ML_MODELS.md` | If project has ML models (model cards) |
| `docs/DATA_DICTIONARY.md` | If project has complex data/features |
| `docs/DEPLOYMENT.md` | Docker, CI/CD, Azure/AWS |
| `docs/RUNBOOK.md` | Operational procedures (what to do when things break) |
| `docs/API_CONTRACT.md` | If the project is an API service |

**DECISIONS.md format (ADR):**
```markdown
## DEC-001: [Decision name] (date)

**Context:** [Why the question arose]
**Alternatives:** [What was considered]
**Decision:** [What was chosen]
**Rationale:** [Why this specific choice]
```

**PRODUCT.md format:**
```markdown
## Why this project
[Problem we're solving]

## Who uses it
[Specific users and their scenarios]

## Scope — what it does and does NOT do
[Clear boundaries]

## Roadmap
[Phases with specific tasks]
```

### 5. Configure .claude/ and .mcp.json

```bash
mkdir -p .claude
```

**.claude/settings.json** — AI permissions:
```json
{
  "permissions": {
    "allow": [
      "Edit(*)",
      "Write(*)",
      "Bash(<package-manager> *)",
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(git log *)",
      "WebFetch(domain:*)",
      "WebSearch",
      "mcp__*"
    ],
    "deny": [
      "Read(.env*)",
      "Bash(git push *)",
      "Bash(git commit *)"
    ]
  }
}
```

Adapt `allow` to your stack (pnpm/npm/pip/cargo).

**.mcp.json** — MCP servers:
```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    }
  }
}
```

Context7 pulls up-to-date library documentation during development.

### 6. Set up pre-commit hook

Install husky (for JS/TS projects):
```bash
pnpm add -D husky
pnpm exec husky init
```

Or for Python:
```bash
pip install pre-commit
```

**.husky/pre-commit** (or equivalent):
```bash
#!/bin/sh

STAGED_FILES=$(git diff --cached --name-only)

TODO_STAGED=$(echo "$STAGED_FILES" | grep -c "docs/TODO.md")
PROGRESS_STAGED=$(echo "$STAGED_FILES" | grep -c "docs/PROGRESS.md")

MISSING=""

if [ "$TODO_STAGED" -eq 0 ]; then
  MISSING="$MISSING\n  - docs/TODO.md"
fi

if [ "$PROGRESS_STAGED" -eq 0 ]; then
  MISSING="$MISSING\n  - docs/PROGRESS.md"
fi

if [ -n "$MISSING" ]; then
  echo ""
  echo "================================================================"
  echo "  COMMIT BLOCKED: Documentation not updated"
  echo "================================================================"
  echo ""
  echo "  Missing from staged files:"
  printf "$MISSING\n"
  echo ""
  echo "  Before committing, you MUST:"
  echo "  1. Update docs/TODO.md (mark completed tasks)"
  echo "  2. Update docs/PROGRESS.md (write what was done)"
  echo "  3. git add docs/TODO.md docs/PROGRESS.md"
  echo ""
  echo "================================================================"
  echo ""
  exit 1
fi
```

### 7. Global Claude Code settings

Add to `~/.claude/settings.json`:
```json
{
  "env": {
    "CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING": "1",
    "CLAUDE_CODE_EFFORT_LEVEL": "max"
  }
}
```

This enables maximum reasoning level for Opus.

### 8. Initialize your framework

Only after documentation is complete. Examples:

**Next.js:**
```bash
npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir --use-pnpm --turbopack
pnpm dlx shadcn@latest init -d
npx @next/codemod@canary agents-md  # select AGENTS.md as target
```

**Python (FastAPI):**
```bash
python -m venv .venv
pip install fastapi uvicorn pydantic-settings
# Create pyproject.toml, src/, tests/
```

**Go:**
```bash
go mod init github.com/org/project
# Create cmd/, internal/, pkg/
```

### 9. First commit

```bash
git add .
# Hook will require docs/TODO.md and docs/PROGRESS.md — they should already be staged
git commit -m "docs: initialize project foundation — AI-native documentation and configuration"
```

---

## Checklist

Before considering the project initialized:

- [ ] `CLAUDE.md` — behavioral principles + project context + documentation index
- [ ] `AGENTS.md` — codebase structure, commands, code style, workflows, anti-patterns
- [ ] `docs/PRODUCT.md` — why, for whom, scope, roadmap
- [ ] `docs/ARCHITECTURE.md` — components, modules, data flow
- [ ] `docs/DECISIONS.md` — all decisions in ADR format
- [ ] `docs/TODO.md` — task plan by phases
- [ ] `docs/PROGRESS.md` — log of what was done
- [ ] `.claude/settings.json` — permissions
- [ ] `.mcp.json` — Context7
- [ ] `.gitignore` — env files, secrets, generated files
- [ ] `.env.example` — environment variable template
- [ ] Pre-commit hook — blocks commit without docs update
- [ ] Framework initialized
- [ ] First commit made

## Principles

1. **Documentation is code.** Not "we'll write it later". Docs first, code second.
2. **AI must not guess.** If something is unclear — ask, don't assume.
3. **Every decision is recorded.** In 3 months you won't remember why you chose X. DECISIONS.md will.
4. **TODO/PROGRESS are always current.** The hook guarantees this.
5. **Specificity wins.** `pnpm test -- --watch` beats "run tests in watch mode".
