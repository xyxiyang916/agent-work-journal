# 科研实验示例 · 配对实验

虚构记录节选。路径指代示例项目内的成果。

## E-0001

- timestamp: 2026-06-01T10:00:00+08:00
- type: Decision
- title: 固定随机种子后可比较两组差异
- actor: agent
- scope: task
- change: Hypothesis：固定随机种子后可比较两组差异。
- basis: 实验计划 P1

## E-0002

- timestamp: 2026-06-01T10:10:00+08:00
- type: Failure
- title: 两组输入样本顺序不同，本次差值无法归因
- actor: agent
- scope: task
- change: Result：两组输入样本顺序不同，本次差值无法归因。
- related_ids: ["E-0001"]

## E-0003

- timestamp: 2026-06-01T10:20:00+08:00
- type: Milestone
- title: 已按同一清单配对重跑，保存逐样本输出
- actor: agent
- scope: task
- change: Result：已按同一清单配对重跑，保存逐样本输出。
- references: ["runs/paired.tsv"]

## E-0004

- timestamp: 2026-06-01T10:30:00+08:00
- type: Discovery
- title: 配对输出仍有两行缺测，平均差值只覆盖完整配对
- actor: agent
- scope: task
- change: Fact：配对输出仍有两行缺测，平均差值只覆盖完整配对。因果关系待检验。
- references: ["runs/paired.tsv"]
- related_ids: ["E-0003"]
- next: 核对缺测样本 ID 和采集条件。

### STATE 快照节选

- last_event_id: E-0004
- 当前结论（E-0004）：Fact：配对输出仍有两行缺测，平均差值只覆盖完整配对。因果关系待检验。
- 下一步：核对缺测样本 ID 和采集条件。
