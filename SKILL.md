---
name: nature-literature-pipeline
description: "自动文献发现流水线：多源检索→六维打分→精读→格式化投递→归档；可配每日定时跑。用户说「每天帮我追新论文」时用。"
metadata:
  version: "today.1"
  today:
    category: academic
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# nature-literature-pipeline（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：让 AI 每天定时帮你扫新论文并筛重点
- **用**：建个人的文献追踪流水线
- **不用**：一次性查文献（用 literature-review）
- **不用**：已有一套速读流程不想换

## 怎么做

1. 定主题、关键词、邮箱/渠道、时间。
2. 按 references/upstream-skill.md 的六维打分设阈值。
3. 每天收到：Top 几篇 + 一句话理由；每周回顾一次阈值。

## 规则

- 来源限公开源（PubMed/arXiv/bioRxiv 等）；抓不到就如实说。
