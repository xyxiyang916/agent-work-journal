# 软件开发示例 · 导出接口

虚构记录节选。路径指代示例项目内的成果。

## E-0001

- timestamp: 2026-06-01T10:00:00+08:00
- type: Requirement
- title: 调用方仅接受 UTF-8 CSV
- actor: agent
- scope: task
- change: Fact：调用方仅接受 UTF-8 CSV。
- basis: 需求单 R1

## E-0002

- timestamp: 2026-06-01T10:10:00+08:00
- type: Decision
- title: 改用 CSV，替代原 JSON 草案
- actor: agent
- scope: task
- change: Decision：改用 CSV，替代原 JSON 草案。
- related_ids: ["E-0001"]

## E-0003

- timestamp: 2026-06-01T10:20:00+08:00
- type: Milestone
- title: 已生成 CSV 样本
- actor: agent
- scope: task
- change: Result：已生成 CSV 样本。
- references: ["out/sample.csv"]

## E-0004

- timestamp: 2026-06-01T10:30:00+08:00
- type: Validation
- title: 按 UTF-8 读取样本并逐列比对，两行中文字段通过
- actor: agent
- scope: task
- change: Verified：按 UTF-8 读取样本并逐列比对，两行中文字段通过。空表未测。
- references: ["out/sample.csv"]
- related_ids: ["E-0003"]
- next: 增加空表样本并检查表头。

### STATE 快照节选

- last_event_id: E-0004
- 当前结论（E-0004）：Verified：按 UTF-8 读取样本并逐列比对，两行中文字段通过。空表未测。
- 下一步：增加空表样本并检查表头。
