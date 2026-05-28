<!-- DOC_META
lifecycle:  long-term
audience:   user
write_when: 仓库说明变更时更新
read_when:  首次访问仓库时读取
delete_when: 不删除
-->
# spec-checker

Claude Code skill for checking instruction file best practices across all projects.

## What it does

Checks CLAUDE.md, AGENTS.md, `.claude/rules/`, skills, and hooks against:
- Claude Code official documentation (200-line limit, path-scoped rules)
- Cursor/Copilot/Continue industry standards
- Academic research (Lost in the Middle, TACL 2023)
- V2 project proven patterns (hooks, blocker handling, DOC_META lifecycle)

## Installation

### Global (all projects)

```bash
# Copy to global skills directory
mkdir -p ~/.claude/skills/spec-checker
cp SKILL.md ~/.claude/skills/spec-checker/
```

### Project-level

```bash
# Copy to project skills directory
mkdir -p .claude/skills/spec-checker
cp SKILL.md .claude/skills/spec-checker/
```

## Usage

```
/spec-checker
```

Or ask Claude: "check instruction files against best practices"

## Check Groups

| Group | Checks |
|-------|--------|
| A. CLAUDE.md | Line count, rule placement, no multi-step flows |
| B. AGENTS.md | Line count, blocker handling, data safety |
| C. `.claude/rules/` | `paths:` frontmatter, line count, no duplication |
| D. Skills | Description format, line count, allowed-tools |
| E. Hooks | Enforcement layer, settings.json alignment |
| F. Cross-check | No duplication across files, unified trigger conditions |
| G. V2 Proven Patterns | Hook enforcement, blocker flow, DOC_META, task separation |

## Files

| File | Description |
|------|-------------|
| `SKILL.md` | The skill definition (195 lines) |
| `instruction-best-practices.md` | Full best practices reference (7 chapters) |

## Sources

- [Claude Code Memory Docs](https://code.claude.com/docs/en/memory)
- [Claude Code Best Practices](https://code.claude.com/docs/en/best-practices)
- [Agent Skills Standard](https://agentskills.io)
- [Lost in the Middle (Liu et al., TACL 2023)](https://arxiv.org/abs/2307.03172)
- [RULER Benchmark (Hsieh et al., COLM 2024)](https://arxiv.org/abs/2404.06654)
- [NoLiMa Benchmark (ICML 2025)](https://arxiv.org/abs/2502.05167)
