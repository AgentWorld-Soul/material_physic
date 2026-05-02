---
name: material_knowledge_extractor
display_name: 材料知识抽取与知识库构建 Skill
description: >
  将论文解析结果转化为标准化材料知识条目，构建可检索、可追踪、可对比的材料知识库。
version: 1.0.0
inputs:
  - parsed_papers: 已解析的论文结构化信息
  - schema: 可选，目标知识库字段定义
outputs:
  - knowledge_records: 标准化材料知识条目
  - conflict_report: 不同论文之间的冲突或不一致信息
---

# 材料知识抽取与知识库构建 Skill

## 核心目标

该 Skill 负责把论文中的分散信息转化为统一、可检索、可追踪来源的材料知识条目。它重点解决材料研究中的知识碎片化问题，使系统能够围绕材料组成、结构、性能、工艺和机制进行长期积累。

## 适用场景

- 将多篇论文解析结果整理成材料知识库。
- 为 RAG 检索、材料问答、性能对比和研究假设生成提供结构化数据。
- 将同一材料体系在不同论文中的结果统一到同一 schema。
- 发现不同论文之间的结论冲突或实验条件差异。

## 知识条目字段

每条材料知识至少包含：

- material_id：材料唯一标识。
- formula：化学式。
- material_family：材料类别。
- structure：晶体结构、空间群或相结构。
- modification：掺杂、缺陷、应变、异质结构、界面工程等调控方式。
- synthesis_or_computation：实验制备或计算方法。
- property_name：性能名称。
- property_value：性能数值。
- unit：单位。
- condition：测试或计算条件。
- mechanism：作者提出的物理机制。
- evidence_source：论文、章节、图号或表号。
- confidence：信息可信度。

## 执行流程

1. 接收论文解析结果。
2. 对材料名称、化学式和缩写进行标准化。
3. 对性能指标和单位进行归一化。
4. 将实验和计算条件拆分为可检索字段。
5. 将机制性描述转化为简短、可比较的知识片段。
6. 检查不同论文中同一材料的数值冲突、条件差异和结论差异。
7. 生成知识条目并写入目标知识库。

## 关键规则

- 每条知识必须有来源，不能生成无出处知识。
- 同一性能数值在不同测试条件下不能直接合并。
- 不同单位必须先转换或标注，不允许混合比较。
- 对计算结果和实验结果要分别标记。
- 对相同材料的不同相结构要分开记录。

## 输出格式

```json
{
  "knowledge_records": [
    {
      "material_id": "...",
      "formula": "...",
      "material_family": "...",
      "structure": "...",
      "modification": "...",
      "property_name": "...",
      "property_value": "...",
      "unit": "...",
      "condition": "...",
      "mechanism": "...",
      "evidence_source": "...",
      "confidence": "high | medium | low"
    }
  ],
  "conflict_report": [
    {
      "material": "...",
      "conflict_type": "value | condition | mechanism | structure",
      "description": "...",
      "suggested_action": "..."
    }
  ]
}
```

## 示例指令

用户：把这 20 篇二维材料论文中的带隙、迁移率和稳定性信息加入知识库。

Skill 应输出：
- 标准化后的材料条目。
- 不同论文的带隙类型区分，例如 direct bandgap、indirect bandgap、PBE bandgap、HSE bandgap。
- 标记计算方法差异，避免直接比较 PBE 和 HSE 数值。
