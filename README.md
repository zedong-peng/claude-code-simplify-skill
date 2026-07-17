# claude-code-simplify-skill

Portable **Claude Code `/simplify`** skill for Cursor, Codex, and other AI coding agents.

Post-implementation code cleanup — a community port of the bundled `/simplify` command from [Anthropic Claude Code](https://code.claude.com/docs/en/commands).

Review recently changed files for **code reuse**, **quality**, and **efficiency**, then apply fixes automatically. Designed for the [Agent Skills](https://agentskills.io) format and works with Cursor, Codex, Claude Code, and other agents that load `SKILL.md` workflows.

## What it does

```
git diff → 3 parallel reviews (reuse / quality / efficiency) → apply fixes → summary
```

- **Reuse**: find duplicated logic and existing helpers you should use instead
- **Quality**: redundant state, parameter sprawl, leaky abstractions, noisy comments
- **Efficiency**: N+1 patterns, missed concurrency, hot-path bloat, memory leaks

Cleanup only — not a substitute for correctness or security review.

## Quick start

Tell your agent:

> Use the simplify skill on my recent changes.

Or with focus:

> Use simplify, focus on error handling in the auth flow.

## Install

The skill lives in [`simplify/`](simplify/). Copy or symlink it into your agent's skills directory.

### Cursor

**Personal** (all projects):

```bash
git clone https://github.com/zedong-peng/claude-code-simplify-skill.git /tmp/claude-code-simplify-skill
cp -R /tmp/claude-code-simplify-skill/simplify ~/.cursor/skills/simplify
```

**Project** (shared with team):

```bash
mkdir -p .cursor/skills
cp -R /path/to/claude-code-simplify-skill/simplify .cursor/skills/simplify
```

Restart Cursor or start a new agent session.

### Codex

**Personal**:

```bash
git clone https://github.com/zedong-peng/claude-code-simplify-skill.git /tmp/claude-code-simplify-skill
cp -R /tmp/claude-code-simplify-skill/simplify ~/.codex/skills/simplify
```

Or with the Codex skill installer (if available):

```bash
scripts/install-skill-from-github.py \
  --repo zedong-peng/claude-code-simplify-skill \
  --path simplify
```

Restart Codex after installing.

**Project**: copy to `.codex/skills/simplify/` in your repo.

### Claude Code

Claude Code already ships `/simplify` as a built-in command. To use this customizable version instead:

```bash
mkdir -p .claude/skills
cp -R /path/to/claude-code-simplify-skill/simplify .claude/skills/simplify
```

Then ask Claude to use the `simplify` skill, or add a slash command alias in your config if you prefer.

### Other agents

Any tool that supports Agent Skills can load `simplify/SKILL.md` directly. For manual orchestration, use the standalone prompts in [`simplify/prompts/`](simplify/prompts/).

## Repository layout

```
simplify/
├── SKILL.md                 # Main workflow (load this)
├── reference.md             # Origin and design notes
└── prompts/
    ├── reuse-review.md      # Lens 1: code reuse
    ├── quality-review.md    # Lens 2: code quality
    └── efficiency-review.md # Lens 3: efficiency
```

## Recommended workflow

```
1. Implement feature or fix
2. Run tests
3. Run simplify (this skill)
4. git diff — review auto-fixes
5. Commit
```

Pair with a code-review skill for bugs and security before merge.

## Optional focus areas

Pass a focus when invoking:

```
simplify focus on memory efficiency
simplify focus on performance
simplify focus on error handling
```

The three lenses still run, but weight analysis toward your concern.

## Attribution

Adapted from the bundled `/simplify` skill in [Anthropic Claude Code](https://code.claude.com/docs/en/commands). See [LICENSE](LICENSE) and [simplify/reference.md](simplify/reference.md).

This is an independent community port — not affiliated with or endorsed by Anthropic.

## License

MIT — see [LICENSE](LICENSE).
