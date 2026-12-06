[![skills.sh](https://img.shields.io/badge/skills.sh-Jorgut/ux--audit--skill-8A2BE2?style=flat-square)](https://skills.sh/Jorgut/ux-audit-skill)
[![Install with npx](https://img.shields.io/badge/npx%20skills%20add-Jorgut%2Fux--audit--skill-000?style=flat-square)](https://github.com/Jorgut/ux-audit-skill)
![License](https://img.shields.io/github/license/Jorgut/ux-audit-skill?style=flat-square)
![Agent Skill](https://img.shields.io/badge/Agent%20Skill-UX%20Audit-FF6B35?style=flat-square)

# UX Audit Skill

基于证据审查数字产品的可用性、任务流程、移动体验和 WCAG 2.2 无障碍质量。

该技能不会在缺少证据时生成虚假的百分制评分。每个问题都应包含位置、证据、用户影响、严重度和可执行建议。

## Install

### Quick install (recommended)

```bash
npx skills add Jorgut/ux-audit-skill
```

### Manual install

```bash
cp -R skills/ux-audit ~/.agents/skills/
```

## Scope

- UX 启发式审查
- 关键任务流程审查
- 表单与错误恢复审查
- 移动端和响应式体验审查
- WCAG 2.2 初步审查

自动审查不能替代残障用户测试、辅助技术测试或正式合规认证。

## 搭配 Design Roundtrip QA

有指定设计参考时，用 [Design Roundtrip QA](https://github.com/Jorgut/design-roundtrip-qa) 验证版式与控件行为是否符合规格，再用 UX Audit 检查任务完成、无障碍和错误恢复。[TripMind 联合验收示例](https://github.com/Jorgut/design-roundtrip-qa/blob/main/examples/tripmind/joint-acceptance.md) 展示如何复用证据，并分别记录还原结论与用户影响。

## License

MIT
