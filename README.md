# product-attribute-analyzer

## 简介

Profiles product attributes across top sellers using 3-D tagging (structural/fit, material/process, design elements), calculates sales-weighted market share from real sales data, and outputs quantitative analysis plus pie-chart visualizations per dimension. Use when defining manufacturing specs, identifying mainstream product configurations, or spotting design trends in an Amazon category.

**工作流概要：**

```
Complete this in five steps:
1. Data Collection (sales + listing data from Amazon/Helium 10 or equivalent — required for quantitative analysis)
2. Attribute Tagging (apply 3-D labeling: Structural/Fit, Material/Process, Design Elements)
3. Quantitative Analysis (sales volume, market share %, ASIN counts, attribute combinations)
4. Visualization (pie charts per dimension + text summary)
5. Market Portrait (dominant combinations, market favorite archetype, gaps and opportunities)
```

## 本 Skill 能帮你解决的问题

- 需要从竞品/自家商品的评论里提炼卖点、痛点与迭代方向时
- 需要分析销售对话、预估成交概率或优化跟进话术时
- 按 SKILL 中 workflow 定义的步骤完成结构化任务（见 `SKILL.md` 头部 workflow）

## 使用方式（Cursor）

将本仓库克隆或下载后，把包含 `SKILL.md` 的目录放入：

- 项目级：`<项目>/.cursor/skills/product-attribute-analyzer/`
- 用户级：`~/.cursor/skills/product-attribute-analyzer/`

在 Cursor 对话中通过描述该 Skill 的用途即可触发（具体取决于 `SKILL.md` 的 `description` 字段）。

---
本 README 由 `publish_skills.py` 根据 `SKILL.md` 元信息自动生成，可按需修改。
