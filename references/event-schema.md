# 事件结构

每条事件占一个二级标题，标题为稳定 ID，随后用 Markdown 列表写单行 `- key: value`。键使用下表的英文拼写。列表值使用 JSON 字符串数组，普通文本取第一个冒号后的整行。操作时间使用带时区的 ISO 8601。单个项目按追加顺序分配 E-0001 起的递增 ID，含归档在内永久唯一。

| 字段 | 含义 |
|---|---|
| event_id | 二级标题中的 ID，不另重复填写 |
| timestamp / type / title | 事件时间、类型和简短标题 |
| actor / scope | 来源或记录者；project、task 或 artifact，可附具体对象 |
| status | 如 proposed、pending、adopted、executed、verified、superseded |
| change | 发生的变化，注明 Fact、Decision、Hypothesis、Plan、Result 或 Verified |
| basis / impact / next | 判断依据、影响、可执行的后续动作 |
| references | 成果或证据位置数组，路径以被记录项目的根目录为基准 |
| related_ids / supersedes | 关联事件或任务、被本事件替代的旧事件数组 |

保留标题 ID、时间、类型、标题和变化。其余字段按意义填写。status 描述该事件发生时的状态；当前有效性从后续替代关系推导。

| type | 何时使用 |
|---|---|
| Requirement | 目标、约束、优先级或验收条件改变 |
| Decision | 采纳影响后续工作的方案 |
| Discovery | 新证据改变理解或路线 |
| Milestone | 可独立使用的成果形成 |
| Validation | 得到有明确覆盖范围的检查结果 |
| Failure | 失败影响后续行动，值得避免重复 |
| Blocker | 阻塞出现或解除 |
| Correction | 纠正历史事实或结论 |
