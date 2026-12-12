# multi-agent

一个用于 Codex 的多 Agent 编排技能。遇到可以拆成独立工作流的复杂仓库任务时，它会规划子任务、选择模型、协调实现与审查，并汇总实际验证结果。

## 何时使用

- 需要并行调查多个模块或故障原因。
- 可以让不同 Agent 独立实现、审查或验证，且写入范围不重叠。
- 独立复核能显著降低高风险修改的遗漏。

小型、必须顺序推进或集中在同一强耦合区域的任务由主 Agent 直接处理。技能的自动发现不等于获得委派权限；实际创建子 Agent 仍受当前会话的运行时策略约束。也可以在任务中显式使用 `$multi-agent`。

## 模型与用量控制

编辑 [`multi-agent/config/model-routing.yaml`](multi-agent/config/model-routing.yaml) 中的 `active_profile`，可在 `economy`、`balanced`（默认）和 `quality` 之间切换。该文件还定义各角色的模型系列与推理强度、并发数量、总 Agent 数、轮次和上下文传递范围。

`routing.allowed_families` 限定默认可用系列（Luna、Terra、Sol）。每批委派前，技能从运行时列表中选择目标系列里支持所需推理强度和任务能力的最新非旧版模型。只有旧版可用时仍可使用。同系列更新无需修改配置，新增系列须显式授权。

`routing.require_user_approval` 默认包含 Astra。使用前须告知具体版本、任务、数量、推理强度、原因及替代方案，得到用户明确同意后仅限本次获准范围使用。自动降级和继承主 Agent 同样受此限制。

`routing.task_overrides` 为低风险视觉理解和界面操作指定 Terra 系列。系列不可用时按[路由策略](multi-agent/references/routing-policy.md)处理，仍须满足风险下限。

创建子 Agent 前，技能会报告计划使用的模型、推理强度和任务边界。配置中的数量限制用于控制编排规模，不是精确的 token 上限；模型不可用时会按[路由策略](multi-agent/references/routing-policy.md)说明降级原因。

## 安装

将仓库中的 `multi-agent` 目录复制到 Codex 的用户级技能目录（Windows 默认位置为 `%USERPROFILE%\.codex\skills\multi-agent`）。更新时覆盖该目录中的同名文件。技能入口为 [`multi-agent/SKILL.md`](multi-agent/SKILL.md)，UI 元数据位于 `multi-agent/agents/openai.yaml`。

仓库根目录的 README 供人阅读，不属于需要安装的技能目录。
