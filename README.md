# Agent Work Journal

供单个 Agent 使用的持续工作日志 Skill。换会话时，接手者可以从状态快照找到当前决定、证据和第一步待办。技能本体是 Markdown，可独立于 MCP 使用。

## 使用

将本仓库克隆到本地的 `agent-work-journal` 文件夹。直接让能访问文件的 Agent 读取其中的 [SKILL.md](SKILL.md)，并指定需要维护日志的目标项目。例如：

> 读取 agent-work-journal/SKILL.md，在订单导入项目中初始化工作日志。后续在需求、决策和验证范围变化时更新它。

在支持 Codex Skills 的环境中，也可以将此目录放在用户的 `~/.codex/skills/` 下，然后调用 `$agent-work-journal`。接续已有工作时，给出目标项目路径并要求“从 worklog 恢复，核对证据后继续下一步”。

## 仓库内容

[技能入口](SKILL.md) 定义五种工作模式。[references](references/) 收录事件结构、记录、恢复和纠错规则。[templates](templates/) 用于初始化目标项目的日志。[examples](examples/) 提供三种领域的虚构案例。

设计依据为 MCP 项目 `agent-work-journal` 的 `discussion-background` 和 `skill-design-v1`。本阶段实现单写入者文字协议；同步、调度和缓存管理属于后续编排层。
