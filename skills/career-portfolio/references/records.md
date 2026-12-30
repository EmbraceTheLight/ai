# 记录结构与归档路径

按目标周期读取已有记录后再写入。下表以 2026 年为例，其他年度替换路径及新记录编号中的年份。试跑可指定单独的输出目录。

| 路径 | 内容 |
| --- | --- |
| `sources/2026-source-index.md` | 材料编号、名称、文件路径或消息出处、材料日期、类型、读取状态和覆盖范围 |
| `work-items/2026-work-items.yaml` | 工作台账 |
| `achievements/2026-achievements.yaml` | 成果卡和逐条确认记录 |
| `review/2026-open-questions.md` | 按重要性排列的待确认项，附成果编号、结论编号、依据和待核实事实 |
| `outputs/2026/achievement-list.md` | 年度重点成果清单或总结底稿，保留采用的结论编号 |
| `outputs/2026/annual-review.md` | 根据用户要求撰写的年度总结 |

原材料目录如已存在可从 `raw/2026/` 读取，也可在索引中引用用户指定的位置。将用户用于确认的明确陈述登记为材料。用章节、行号、页码、提交标识或可定位的消息指代标注出处。材料匹配以来源标识或可核实的内容为准，文件名相同不足以认定为同一份材料。

新记录依次分配 `SRC-2026-001`、`WORK-2026-001`、`ACH-2026-001` 等同类编号。结论编号在成果卡内递增，使用时与成果编号一起引用。更新时复用已有编号，缺少依据的字段用 `null` 或空列表。

## 工作台账

使用 YAML 映射保存记录列表。每个来源引用包含 `source_id` 和 `locator`。

```yaml
work_items:
  - id: WORK-2026-001
    project: null
    title: null
    period:
      start: null
      end: null
    status: unknown
    actions: []
    outputs: []
    source_refs: []
    linked_achievement_ids: []
    open_questions: []
```

`status` 可用 `planned`、`in_progress`、`completed`、`cancelled` 或 `unknown`，表示该工作事项自身的进展。成果的开发完成、测试通过、上线和验收分别按实际证据记录。

## 成果卡

```yaml
achievements:
  - id: ACH-2026-001
    project: null
    title: null
    category: null
    period:
      start: null
      end: null
    linked_work_item_ids: []
    claim_verifications: []
    evidence: []
    confidentiality: unclassified
    open_questions: []
```

- `claim_verifications` 的每项包含 `id`（如 `C01`）、`field`、`statement` 和 `status`。常用 `field` 为 `personal_contribution`、`output`、`completion_status`、`outcome`、`technical_value`、`business_value` 或 `metric`。结论的原文和确认状态统一存于此处。日期、技术选型及可复用经验等补充字段可随材料积累。
- `status` 为 `pending`、`confirmed` 或 `disputed`。有明确确认时，在该结论的 `confirmation_history` 中追加已确认的表述和用户陈述出处。有冲突时在 `conflicts` 中记录相抵触的表述、证据和用户的处理结果。若结论被更正，在该记录中保留原表述及原确认历史。
- `evidence` 的每项含 `source_id`、`locator` 和 `claim_ids`，必要时附短摘录。若用于记录异议，明确其与原结论的分歧。指标结论按材料补记值、单位、周期、统计口径和比较基线。
- `category` 可按材料采用核心业务及产品研发、Modelica 与仿真工具链、后端与架构、兼容性与系统适配、工程化与研发效能、稳定性与问题解决、技术沉淀与协作等主题。
- `confidentiality` 可用 `public`、`anonymize`、`internal` 或 `unclassified`。生成对外材料时，按用户确认的披露范围使用内容。
