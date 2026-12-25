# Trilium 写入细则

1. 默认从「个人学习日志」根笔记 `BeZ22OYNcnHI` 定位当天日记。结构为 `年份 → NN EnglishMonth → Week N → YYYY-MM-DD EnglishWeekday`，例如 `2026 → 01 January → Week 1 → 2026-01-01 Thursday`。核对日期、笔记 ID 和父子关系。当天笔记缺失时说明日期，并提供可直接写入的日报内容，供年度模板生成笔记后使用。
2. 使用 Trilium MCP 时先调用 `trilium_info` 核对写入范围。搜索用 `ancestorNoteId` 限定目标学习日志根。变更前读取目标正文和最新 `contentSHA256`。保留原 HTML 结构，优先替换对应小节内的唯一片段，普通文本先做 HTML 转义，保留其他小节、链接和附件。
3. 使用 `expectedSHA256` 和唯一的 `operationId` 写入。结果不明时用相同参数和操作 ID 重试。发生版本冲突时重新读取并合并，再用新 ID 写入。同一篇日记的修改顺序执行。保存后回读，核验目标日期、条目内容、所在时段及重复情况。写入受阻时说明具体原因，并提供当天的待写正文。
