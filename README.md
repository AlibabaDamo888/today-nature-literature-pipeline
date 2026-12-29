# today-nature-literature-pipeline

```yaml
skill: nature-literature-pipeline
repo: https://github.com/AlibabaDamo888/today-nature-literature-pipeline
for: Today (todayai.cn) local skill
category: academic
what: "自动文献发现流水线：多源检索→六维打分→精读→格式化投递→归档；可配每日定时跑。"
use_when:
  - "让 AI 每天定时帮你扫新论文并筛重点"
  - "建个人的文献追踪流水线"
not_for:
  - "一次性查文献（用 literature-review）"
  - "已有一套速读流程不想换"
triggers:
  - "每天帮我追新论文"
  - "文献追踪怎么搭"
  - "自动化扫 arXiv/PubMed"
skill_path: ~/.today/skills/user/nature-literature-pipeline/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-nature-literature-pipeline.git ~/.today/skills/user/nature-literature-pipeline
commands:
  - "读 references/upstream-skill.md 的完整流程（Yuan1z0825/nature-skills）"
input: "研究主题 + 关键词 + 推送渠道/频率"
output: "每日文献清单 + 打分理由"
runtime: "纯提示词（写作/审稿类）；含脚本的子技能只带文档，见 README 实测"
upstream: https://github.com/Yuan1z0825/nature-skills
upstream_stars: "58,491"
upstream_license: Apache-2.0
license: Apache-2.0
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills)（2026-12-28：58,491 ★ · Apache-2.0）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-nature-literature-pipeline.git ~/.today/skills/user/nature-literature-pipeline
```

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词为主；上游包内 scripts/tests 未搬（只在 references 留原文），本版不运行脚本。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills)

## 许可证

Apache-2.0，见 `LICENSE`。
