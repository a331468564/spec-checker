<!-- DOC_META
lifecycle:  long-term
audience:   contributor
write_when: 贡献指南变更时更新
read_when:  首次贡献时读取
delete_when: 不删除
-->
# Contributing to spec-checker

Thanks for your interest in contributing!

## How to contribute

### Report issues

Open an issue if you find:
- A check that gives wrong results
- A best practice that's outdated
- A missing check that should be included

### Submit changes

1. Fork the repo
2. Create a branch (`git checkout -b my-improvement`)
3. Make your changes
4. Test with `/spec-checker` in Claude Code
5. Submit a pull request

### Adding new checks

When adding a new check to SKILL.md:

1. **Document the source** — link to official docs, academic paper, or proven project experience
2. **Add to the right group** (A-G) — don't create new groups unless needed
3. **Include the "why"** — not just what to check, but why it matters
4. **Test it** — run `/spec-checker` on a project that violates the check

### Style guide

- Keep SKILL.md under 500 lines
- Use tables for check lists (not bullet lists)
- Each check has: `检查项 | 标准 | 动作`
- Write in Chinese for check descriptions (matches existing style)
- Write in English for technical terms and code

## Code of Conduct

Be respectful, be constructive, be helpful.
