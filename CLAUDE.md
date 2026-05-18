# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Monorepo Structure

This is a monorepo with three independent sub-projects, each with its own CLAUDE.md:

| Sub-project | Language | Purpose |
|---|---|---|
| [`Skill_Seekers/`](Skill_Seekers/CLAUDE.md) | Python 3.10+ | CLI + MCP server that converts 18 source types (docs, GitHub, PDFs, video, etc.) into knowledge assets for 12+ LLM platforms |
| [`marketingskills/`](marketingskills/CLAUDE.md) | Markdown/YAML | Collection of 44 Agent Skills for marketing tasks; also a Claude Code plugin marketplace |
| [`VSCODE/voltagent/`](VSCODE/voltagent/CLAUDE.md) | TypeScript | Open-source framework for building and orchestrating AI agents with memory, tools, and observability |

**Always read the sub-project's CLAUDE.md before working on it** — each has its own commands, architecture, and conventions.

## Root-Level Artifacts

- `skills/` + `skills-lock.json` — installed Agent Skills (analogous to `node_modules` + lockfile); managed by the skills runtime, not edited directly
- `analysis_*.json` — output files from Skill Seekers codebase analysis runs; safe to delete
- `sendpulse_batch_analysis.py` — one-off script for SendPulse API batch analysis
- `obsidian/` — personal notes vault; unrelated to the sub-projects
- `.env` — API keys (ANTHROPIC_API_KEY, etc.); never commit

## Quick Reference by Task

**Working on the Python CLI/MCP tool** → `cd Skill_Seekers/` and read its CLAUDE.md. Key entry: `pip install -e . && pytest tests/ -v`.

**Working on marketing agent skills** → `cd marketingskills/` and read its CLAUDE.md. No build step; validate YAML frontmatter and skill naming rules.

**Working on the TypeScript agent framework** → `cd VSCODE/voltagent/` and read its CLAUDE.md. Key commands: `pnpm build:all`, `pnpm test:all`, `pnpm lint`. Critical: never use `JSON.stringify` — use `safeStringify` from `@voltagent/internal` instead.

## Coding Principles (Karpathy Skills)

Behavioral guidelines to reduce common LLM coding mistakes. Apply across all sub-projects.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

### 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

### 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

### 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it — don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

### 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.
