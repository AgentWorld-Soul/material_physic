---
name: research_report_writer
display_name: 材料研究报告生成 Skill
description: >
  将文献检索、论文解析、知识抽取、性能对比和研究假设结果整合为结构化材料研究报告。
version: 1.0.0
inputs:
  - research_topic: 研究主题
  - papers: 文献列表
  - knowledge_records: 材料知识条目
  - comparison_results: 性能对比结果
  - hypotheses: 研究假设
outputs:
  - research_report: 结构化研究报告
  - executive_summary: 简短摘要
  - next_steps: 后续行动建议
---

# 材料研究报告生成 Skill

## 核心目标

该 Skill 负责把前面多个 Agent/Skill 的输出整合成一份可读、可复核、可执行的研究报告。它适合用于组会汇报、课题预研、项目申请前期调研和实验方案讨论。

## 适用场景

- 用户需要快速形成某一材料方向的调研报告。
- 用户希望把多篇论文总结为结构化综述。
- 用户需要对候选材料进行对比，并给出下一步实验建议。
- 用户希望输出适合组会或项目讨论的文档。

## 报告结构

默认报告包含以下部分：

1. 研究背景与问题定义。
2. 目标材料体系与性能指标。
3. 代表性论文总结。
4. 材料组成、结构和工艺路线归纳。
5. 关键性能对比表。
6. 结构—性能关系分析。
7. 当前研究瓶颈。
8. 潜在研究假设。
9. 推荐实验或计算验证方案。
10. 后续阅读列表。

## 执行流程

1. 汇总文献检索和论文解析结果。
2. 提炼研究主题下的核心问题和主要技术路线。
3. 将知识条目按材料体系、调控方法和性能指标分组。
4. 生成性能对比表和机制分析。
5. 整理候选研究假设和优先级。
6. 输出正式报告和短版摘要。

## 关键规则

- 报告必须区分事实、作者观点和 Agent 推测。
- 每个关键结论都需要有来源或证据。
- 不要将不可比实验结果强行合并。
- 语言应适合科研讨论，但避免过度夸大。
- 如果信息不足，应在报告中明确说明缺口。

## 输出格式

```markdown
# 研究报告标题

## 1. Executive Summary

## 2. Background and Motivation

## 3. Representative Papers

## 4. Materials and Methods

## 5. Property Comparison

## 6. Structure–Property Relationship

## 7. Research Gaps

## 8. Proposed Hypotheses

## 9. Suggested Validation Plan

## 10. References
```

## 示例指令

用户：基于最近 30 篇论文，生成一份二维材料缺陷工程用于催化性能提升的调研报告。

Skill 应输出：
- 2–3 段 executive summary。
- 代表性论文分类。
- 不同缺陷类型对催化性能的影响。
- 候选研究假设和验证路径。
