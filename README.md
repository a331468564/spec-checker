<!-- DOC_META
lifecycle:  long-term
audience:   user
write_when: 仓库说明变更时更新
read_when:  首次访问仓库时读取
delete_when: 不删除
-->
# spec-checker

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude-Code-7C3AED?logo=anthropic)](https://claude.ai/code)
[![Agent Skills](https://img.shields.io/badge/Agent-Skills-4CAF50?logo=robot)](https://agentskills.io)

Claude Code skill for checking instruction file best practices across all projects.

**Inspired by:** Claude Code official docs + Cursor / GitHub Copilot / Continue industry standards + academic research (Lost in the Middle, RULER, NoLiMa).

## What it does

Checks your project's instruction files against proven best practices:

- **CLAUDE.md** — line count, rule placement, no multi-step flows
- **AGENTS.md** — blocker handling, data safety, task separation
- **`.claude/rules/`** — `paths:` frontmatter, no duplication
- **Skills** — description format (CSO), line count
- **Hooks** — enforcement layer for must-execute rules
- **Cross-check** — no conflicting rules across files
- **Proven patterns** — hook enforcement, DOC_META lifecycle, progress tracking

## Quick Start

```bash
# One-line install (global, all projects)
curl -sSL https://raw.githubusercontent.com/a331468564/spec-checker/main/SKILL.md \
  -o ~/.claude/skills/spec-checker/SKILL.md
```

Or clone and copy:

```bash
git clone https://github.com/a331468564/spec-checker
mkdir -p ~/.claude/skills/spec-checker
cp spec-checker/SKILL.md ~/.claude/skills/spec-checker/
```

### Project-level install

```bash
mkdir -p .claude/skills/spec-checker
cp SKILL.md .claude/skills/spec-checker/
```

## Usage

In Claude Code:

```
/spec-checker
```

Or just ask: "check instruction files against best practices"

## Check Groups

| Group | What it checks | Why it matters |
|-------|---------------|----------------|
| **A. CLAUDE.md** | < 200 lines, key rules in top 20, no procedures | Long files = rules ignored (Lost in the Middle) |
| **B. AGENTS.md** | Blocker flow, data safety, task separation | Operational consistency |
| **C. Rules** | `paths:` frontmatter, < 200 lines, no duplication | Right rules load at the right time |
| **D. Skills** | "Use when..." description, < 500 lines | Agent discovers and uses skills correctly |
| **E. Hooks** | Must-execute rules use hooks, not prompts | Rules that must be followed need enforcement |
| **F. Cross-check** | No conflicts between files | Prevents agent confusion |
| **G. Proven patterns** | Hook enforcement, DOC_META, progress tracking | V2-validated patterns that work |

## Why 200 lines?

| Source | Finding |
|--------|---------|
| [Claude Code docs](https://code.claude.com/docs/en/memory) | "Target under 200 lines. Longer files reduce adherence." |
| [Lost in the Middle (2023)](https://arxiv.org/abs/2307.03172) | LLMs follow instructions best at start/end, worst in middle |
| [RULER Benchmark (2024)](https://arxiv.org/abs/2404.06654) | Half of models claiming 32K context fail at 32K |
| [NoLiMa (2025)](https://arxiv.org/abs/2502.05167) | 11/13 models drop >50% performance at 32K tokens |

## Files

| File | Description |
|------|-------------|
| [`SKILL.md`](SKILL.md) | The skill definition (195 lines) |
| [`instruction-best-practices.md`](instruction-best-practices.md) | Full best practices reference (7 chapters) |

## Related Skills

This skill works well with:

- [`writing-skills`](https://github.com/anthropics/claude-code/tree/main/skills/writing-skills) — Create and test new skills
- [`systematic-debugging`](https://github.com/anthropics/claude-code/tree/main/skills/systematic-debugging) — Debug issues found by spec-checker

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
