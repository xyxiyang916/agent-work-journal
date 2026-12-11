---
name: agent-work-journal
description: 在多步骤工作中持续维护人类可读、字段稳定的 Markdown 工作日志。适用于记录关键需求、决策、发现、成果、验证、失败与阻塞，维护当前状态，以及中断恢复、纠错和交接。
---

# Agent Work Journal

在被记录的项目中工作。以关键事件为单位，每当证据、约束或下一步发生实质变化，先追加历史，再刷新快照，然后继续任务。运行时只需要读写 Markdown 的能力。

1. **Initialize**　先检查已有日志、项目约定和归档。沿用已有位置与结构，仅补齐缺少的职责。新项目在 `worklog/` 中从 [PROJECT](templates/PROJECT.md)、[STATE](templates/STATE.md)、[JOURNAL](templates/JOURNAL.md) 建立初始文件，填入真实目标、已知约束和首个事件。短任务可省略 PROJECT；合并文件时保留独立章节。
2. **Resume**　先读 PROJECT 与 STATE，按最后处理的事件 ID 找到增量历史，核对即将依赖的决定和成果。发现断点、矛盾或归档时按[恢复协议](references/recovery-protocol.md)处理。
3. **Record**　按[记录规则](references/recording-rules.md)判断是否到达关键节点，按[事件结构](references/event-schema.md)向 JOURNAL 末尾追加一条事件。修订已有判断时按[纠错规则](references/correction-rules.md)保留替代关系。
4. **Update**　把新增事件依次投影到 STATE：保留有效决定、完成范围、阻塞、具体下一步与证据位置。最后一并更新 `last_event_id`。长期范围或验收标准变化时同步 PROJECT。
5. **Handoff**　暂停、压缩上下文或交接前补齐关键变化，检查快照游标。按[恢复协议中的交接格式](references/recovery-protocol.md)从日志提取接续视图。

日志只引用实际成果。记录可核验的结论、证据和简短决定理由。
