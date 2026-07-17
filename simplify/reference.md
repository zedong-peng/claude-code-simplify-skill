# Reference: Simplify skill

## Origin

This skill adapts the bundled `/simplify` command from [Anthropic Claude Code](https://code.claude.com/docs/en/commands).

The upstream implementation ships inside Claude Code's binary as a bundled skill. This port was created from the **leaked Claude Code source code** mirror:

- Repository: [`sanbuphy/claude-code-source-code`](https://github.com/sanbuphy/claude-code-source-code)
- Source file: `src/skills/bundled/simplify.ts`

The `SIMPLIFY_PROMPT` constant in that file was extracted and adapted into Agent Skills format with per-lens prompt files.

This repository is a **community port** for Cursor, Codex, Claude Code custom skills, and other agents that support the Agent Skills format.

## Design

### Three parallel lenses

Claude Code spawns three specialized reviewers on the same diff:

1. **Reuse** — avoid duplicating utilities and patterns already in the codebase
2. **Quality** — naming, structure, abstractions, comments, convention compliance
3. **Efficiency** — redundant work, missed parallelism, hot-path bloat, memory

Parallel review reduces latency and gives independent perspectives before fixes are merged.

### Change-scoped, not whole-repo

Simplify targets **recent changes** (`git diff`), not the entire codebase. For large migrations across many files, use a batch/refactor workflow instead.

### Fix mode

Unlike read-only review skills, simplify **applies fixes** to the working tree. Always review with `git diff` before committing.

### Cleanup vs correctness

From Claude Code v2.1.154 onward, `/simplify` is cleanup-only. Correctness review is handled by `/code-review`. This port preserves that split.

## Relationship to Claude Code `/simplify`

| Aspect | Claude Code built-in | This skill |
|--------|---------------------|------------|
| Invocation | `/simplify [focus]` | Load skill + ask to simplify |
| Agents | 3 parallel (built-in) | 3 parallel when subagents available |
| Scope | `git diff` | `git diff` (same) |
| Fixes | Auto-apply | Auto-apply (same intent) |
| Conventions | Reads `CLAUDE.md` | Reads `CLAUDE.md` / `AGENTS.md` |

If you use Claude Code, the built-in `/simplify` is sufficient. Install this skill for other agents or to customize the prompts.

## Changelog

- **2026-07-17** — Initial public port with Agent Skills layout and per-lens prompt files.
