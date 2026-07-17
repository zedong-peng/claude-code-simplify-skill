---
name: simplify
description: >-
  Claude Code /simplify port: review recently changed code for reuse, quality,
  and efficiency, then apply cleanup fixes. Use after implementing a feature or
  bug fix, before opening a pull request, or when the user asks to simplify,
  clean up, or polish code. Supports optional focus areas (e.g. performance,
  error handling).
metadata:
  short-description: Claude Code /simplify cleanup skill
---

# Simplify: Code Review and Cleanup

Port of **Claude Code `/simplify`**. Review all changed files for **reuse**, **quality**, and **efficiency**. Fix any issues found.

This skill performs cleanup only — it does not hunt for correctness bugs. Use a separate code-review skill for logic and security issues.

## When to use

Run after implementation when code works and tests pass:

```
Build feature → Run tests → simplify → Review diffs → Commit
```

## Phase 1: Identify changes

1. Run `git diff` (or `git diff HEAD` if there are staged changes) to see what changed.
2. If there are no git changes, review the most recently modified files the user mentioned or that you edited earlier in this conversation.
3. If the user passed a path, PR, or branch, scope the review to that target instead of the default diff.

## Phase 2: Three-lens review

Review the same diff from three angles. Prefer running all three **in parallel** when your environment supports subagents; otherwise run them sequentially.

| Lens | Prompt file |
|------|-------------|
| Code reuse | [prompts/reuse-review.md](prompts/reuse-review.md) |
| Code quality | [prompts/quality-review.md](prompts/quality-review.md) |
| Efficiency | [prompts/efficiency-review.md](prompts/efficiency-review.md) |

### Parallel execution (preferred)

When subagents are available, launch all three reviewers concurrently in a single turn. Pass each reviewer the **full diff** plus its prompt file contents.

Examples by platform:

- **Cursor**: use the Task tool with three concurrent subagents
- **Codex**: spawn one subagent per lens; pass the full skill path and diff
- **Claude Code**: use the Agent tool to launch three agents in one message

### Sequential fallback

If subagents are unavailable, perform all three reviews yourself in order: reuse → quality → efficiency.

### Optional focus

If the user specified a focus area (e.g. "memory efficiency", "error handling"), weight all three lenses toward that concern. Append to each reviewer's instructions:

```markdown
## Additional Focus

<user focus text>
```

## Phase 3: Fix issues

1. Wait for all three reviews to complete.
2. Aggregate and deduplicate findings.
3. Apply each valid fix directly to the codebase.
4. Skip false positives or findings not worth addressing — do not argue with them, just note and move on.
5. Briefly summarize what was fixed, or confirm the code was already clean.

## Project conventions

Read project convention files before the quality review when they exist:

- `CLAUDE.md` (Claude Code / general)
- `AGENTS.md` (Codex / agents)
- `.cursor/rules/` or project-specific lint configs

Well-defined conventions produce better cleanup results.

## Scope boundaries

| In scope | Out of scope |
|----------|--------------|
| Reuse existing helpers | Correctness / logic bugs |
| Naming, structure, comments | Security vulnerabilities |
| Performance and resource use | Large cross-repo refactors |
| Removing redundancy | Rewriting unrelated code |

For bug hunting, use `/code-review` (Claude Code) or your agent's code-review skill.

## Additional resources

- Per-lens prompt templates: [prompts/](prompts/)
- Origin and design notes: [reference.md](reference.md)
