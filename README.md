# claude-code-simplify-skill

Portable **Claude Code `/simplify`** skill for Cursor, Codex, and other AI coding agents.

[English](#english) · [中文](#中文)

---

## English

Post-implementation code cleanup — a community port of the bundled `/simplify` command from [Anthropic Claude Code](https://code.claude.com/docs/en/commands).

The workflow and checklists were extracted from the **leaked Claude Code source code** ([`sanbuphy/claude-code-source-code`](https://github.com/sanbuphy/claude-code-source-code), `src/skills/bundled/simplify.ts`), then adapted for the [Agent Skills](https://agentskills.io) format.

### What it does

```
git diff → 3 parallel reviews (reuse / quality / efficiency) → apply fixes → summary
```

- **Reuse** — find duplicated logic and existing helpers you should use instead
- **Quality** — redundant state, parameter sprawl, leaky abstractions, noisy comments
- **Efficiency** — N+1 patterns, missed concurrency, hot-path bloat, memory leaks

Cleanup only — not a substitute for correctness or security review.

### Quick start

Tell your agent:

> Use the simplify skill on my recent changes.

Or with focus:

> Use simplify, focus on error handling in the auth flow.

### Install

#### Agent install (recommended)

Tell your agent:

> Install the skill from https://github.com/zedong-peng/claude-code-simplify-skill

The agent should copy the [`simplify/`](simplify/) folder into its skills directory (see paths below). Restart the agent session after installing.

#### Cursor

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

#### Codex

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

#### Claude Code

Claude Code already ships `/simplify` as a built-in command. To use this customizable version instead:

```bash
git clone https://github.com/zedong-peng/claude-code-simplify-skill.git /tmp/claude-code-simplify-skill
mkdir -p ~/.claude/skills   # personal
cp -R /tmp/claude-code-simplify-skill/simplify ~/.claude/skills/simplify
# or: mkdir -p .claude/skills && cp -R .../simplify .claude/skills/simplify   # project
```

Then ask Claude to use the `simplify` skill, or add a slash command alias in your config if you prefer.

#### Other agents

Any tool that supports Agent Skills can load `simplify/SKILL.md` directly. For manual orchestration, use the standalone prompts in [`simplify/prompts/`](simplify/prompts/).

| Agent | Personal | Project |
|-------|----------|---------|
| Cursor | `~/.cursor/skills/simplify` | `.cursor/skills/simplify` |
| Codex | `~/.codex/skills/simplify` | `.codex/skills/simplify` |
| Claude Code | `~/.claude/skills/simplify` | `.claude/skills/simplify` |

### Repository layout

```
simplify/
├── SKILL.md                 # Main workflow (load this)
├── reference.md             # Origin and design notes
└── prompts/
    ├── reuse-review.md      # Lens 1: code reuse
    ├── quality-review.md    # Lens 2: code quality
    └── efficiency-review.md # Lens 3: efficiency
```

### Recommended workflow

```
1. Implement feature or fix
2. Run tests
3. Run simplify (this skill)
4. git diff — review auto-fixes
5. Commit
```

Pair with a code-review skill for bugs and security before merge.

### Optional focus areas

```
simplify focus on memory efficiency
simplify focus on performance
simplify focus on error handling
```

All three lenses still run, but analysis is weighted toward your concern.

### Attribution

Adapted from the bundled `/simplify` skill in [Anthropic Claude Code](https://code.claude.com/docs/en/commands). The prompt content comes from the **leaked Claude Code source** at [`sanbuphy/claude-code-source-code`](https://github.com/sanbuphy/claude-code-source-code) (`src/skills/bundled/simplify.ts`). See [LICENSE](LICENSE) and [simplify/reference.md](simplify/reference.md).

This is an independent community port — not affiliated with or endorsed by Anthropic.

### License

MIT — see [LICENSE](LICENSE).

---

## 中文

实现后的代码清理 — 将 [Anthropic Claude Code](https://code.claude.com/docs/en/commands) 内置的 `/simplify` 命令移植为通用 Agent Skill。

Workflow 与检查项提取自 **Claude Code 泄露源码**（[`sanbuphy/claude-code-source-code`](https://github.com/sanbuphy/claude-code-source-code)，`src/skills/bundled/simplify.ts`），并适配为 [Agent Skills](https://agentskills.io) 格式，适用于 Cursor、Codex、Claude Code 及其他支持 `SKILL.md` 的 coding agent。

### 功能说明

```
git diff → 三路并行审查（复用 / 质量 / 效率）→ 自动修复 → 输出摘要
```

- **复用（Reuse）** — 发现重复逻辑，改用代码库中已有的工具函数
- **质量（Quality）** — 冗余状态、参数膨胀、抽象泄漏、无意义注释
- **效率（Efficiency）** — N+1 查询、可并行却串行、热路径膨胀、内存泄漏

仅做清理优化，**不能替代**正确性或安全审查。

### 快速开始

对 agent 说：

> Use the simplify skill on my recent changes.

或指定关注点：

> Use simplify, focus on error handling in the auth flow.

### 安装

#### Agent 安装（推荐）

对 agent 说：

> 安装这个 skill：https://github.com/zedong-peng/claude-code-simplify-skill

Agent 会将 [`simplify/`](simplify/) 目录复制到对应的 skills 路径（见下方表格）。安装后重启 agent 会话。

#### Cursor

**个人安装**（所有项目可用）：

```bash
git clone https://github.com/zedong-peng/claude-code-simplify-skill.git /tmp/claude-code-simplify-skill
cp -R /tmp/claude-code-simplify-skill/simplify ~/.cursor/skills/simplify
```

**项目安装**（团队共享）：

```bash
mkdir -p .cursor/skills
cp -R /path/to/claude-code-simplify-skill/simplify .cursor/skills/simplify
```

重启 Cursor 或开启新的 agent 会话。

#### Codex

**个人安装**：

```bash
git clone https://github.com/zedong-peng/claude-code-simplify-skill.git /tmp/claude-code-simplify-skill
cp -R /tmp/claude-code-simplify-skill/simplify ~/.codex/skills/simplify
```

或使用 Codex skill 安装器（如已配置）：

```bash
scripts/install-skill-from-github.py \
  --repo zedong-peng/claude-code-simplify-skill \
  --path simplify
```

安装后重启 Codex。

**项目安装**：复制到仓库的 `.codex/skills/simplify/`。

#### Claude Code

Claude Code 已内置 `/simplify` 命令。若需使用可自定义的本版本：

```bash
git clone https://github.com/zedong-peng/claude-code-simplify-skill.git /tmp/claude-code-simplify-skill
mkdir -p ~/.claude/skills   # 个人
cp -R /tmp/claude-code-simplify-skill/simplify ~/.claude/skills/simplify
# 或：mkdir -p .claude/skills && cp -R .../simplify .claude/skills/simplify   # 项目
```

然后让 Claude 调用 `simplify` skill，或在配置中添加 slash command 别名。

#### 其他 Agent

任何支持 Agent Skills 的工具均可直接加载 `simplify/SKILL.md`。如需手动编排，可使用 [`simplify/prompts/`](simplify/prompts/) 下的独立 prompt 文件。

| Agent | 个人 | 项目 |
|-------|------|------|
| Cursor | `~/.cursor/skills/simplify` | `.cursor/skills/simplify` |
| Codex | `~/.codex/skills/simplify` | `.codex/skills/simplify` |
| Claude Code | `~/.claude/skills/simplify` | `.claude/skills/simplify` |

### 目录结构

```
simplify/
├── SKILL.md                 # 主 workflow（加载此文件）
├── reference.md             # 来源与设计说明
└── prompts/
    ├── reuse-review.md      # 审查维度 1：代码复用
    ├── quality-review.md    # 审查维度 2：代码质量
    └── efficiency-review.md # 审查维度 3：运行效率
```

### 推荐工作流

```
1. 实现功能或修复 bug
2. 运行测试
3. 执行 simplify（本 skill）
4. git diff — 检查自动修复
5. 提交
```

合并前建议配合 code-review skill 做 bug 与安全审查。

### 可选关注点

```
simplify focus on memory efficiency
simplify focus on performance
simplify focus on error handling
```

三个审查维度仍会运行，但会侧重你指定的方向。

### 来源说明

本仓库改编自 [Anthropic Claude Code](https://code.claude.com/docs/en/commands) 内置的 `/simplify` skill。Prompt 内容来自 **Claude Code 泄露源码** [`sanbuphy/claude-code-source-code`](https://github.com/sanbuphy/claude-code-source-code)（`src/skills/bundled/simplify.ts`）。详见 [LICENSE](LICENSE) 与 [simplify/reference.md](simplify/reference.md)。

这是独立的社区移植版本，与 Anthropic 无关联，亦未获其背书。

### 许可证

MIT — 见 [LICENSE](LICENSE)。
