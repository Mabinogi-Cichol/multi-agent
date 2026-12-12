# 模型路由策略

每次创建子 Agent 前都执行本策略。目标是选择能够可靠完成任务的最低成本模型，而不是让所有角色都使用最强模型。

## 第零步：读取用户配置

先读取 [`../config/model-routing.yaml`](../config/model-routing.yaml)：

- `active_profile` 选择角色的默认系列和推理强度。
- `routing.allowed_families` 定义默认允许的模型系列；profile、任务升降档和不可用模型降级都必须遵守。只有用户明确要求改变此范围时才调整它。
- `routing.allow_task_override` 决定是否允许根据任务风险调整配置默认值。
- `routing.task_overrides` 定义按任务类型选择的系列、适用角色和最高风险；只有允许覆盖且满足全部条件时才应用。
- `limits` 和 `context` 是控制消耗的软边界；运行时没有硬性 token 限额时，不得把它们描述成精确 token 上限。
- `visibility` 决定委派前后需要向用户公开哪些路由信息。

若配置缺失或无法解析，停止创建新的子 Agent，报告配置问题并由主 Agent 继续完成能够安全完成的工作。不要静默回到隐藏路由。

## 第一步：取得可用模型

每批委派前调用 `list_agent_models`，或读取运行时明确提供的等价列表。只使用本次返回的完整 ID、描述和支持的推理强度。不要跨会话缓存、拼接 ID 或把解析结果写回配置。

- 对完整匹配 `^gpt-([0-9]+(?:\.[0-9]+)*)-([a-z0-9]+)$` 的 ID，第一组为版本，第二组为系列。候选范围为 `routing.allowed_families` 加上本次明确获准的系列和 ID。忽略未知格式和额外后缀。profile 或任务覆盖引用两个列表之外的系列时按配置错误处理。
- 用户指定的具体 ID 和推理强度优先，仍须检查授权范围和运行时支持。无法满足时报告原因，不自动替换。只有用户明确授权才扩大系列范围。
- 无法列举或覆盖模型时，仅在能确认主 Agent 的实际 ID 属于允许系列且符合用户要求时继承。TaskSpec 记录 `model: inherit`、`source: inherit` 和原因，省略未知的推理强度。否则由主 Agent 继续执行。

### 需用户同意的系列

`routing.require_user_approval` 优先于默认允许列表、用户指定、profile、任务覆盖、降级和继承。默认路由不主动选 Astra。仅当用户指定、配置命中或默认系列无法满足任务时，才考虑提议使用。

- 先告知用户拟用的完整 ID、任务与 Agent 数量、推理强度（继承时如未知须说明）、使用原因及可行替代方案，明确询问是否同意。即使关闭普通公告也要询问。
- 只有用户在知情后明确同意，才将该 ID 加入所述任务的候选。已有覆盖同一计划的知情同意无需重复询问。沉默、超时、普通委派许可均不算同意。不得写回配置或沿用至其他任务。更换版本或扩大范围须重新确认。
- 未获同意时不得创建使用该系列的子 Agent，包括省略模型参数继承该系列。可继续独立工作。用户拒绝后按默认范围处理，若用户限定只能用该系列则报告无法委派，不擅自替换。

## 第二步：确定角色默认档位

| 角色 | 默认档位 | 默认推理强度 | 适用说明 |
| --- | --- | --- | --- |
| `explorer` | fast | low | 搜索、清点和收集直接证据 |
| `worker` | balanced | medium | 边界明确的普通代码实现 |
| `specialist` | strongest | high | 架构、疑难根因或高风险改动 |
| `reviewer` | balanced | medium | 普通独立审查 |
| `tester` | fast | low | 执行已有构建、测试或 UI 检查 |

角色表用于解释能力档位；默认系列和推理强度取自当前 `active_profile`。配置只提供起点，最终选择仍受具体 TaskSpec、运行时可用性和用户显式要求约束。

## 第三步：按任务升降档

分别评估以下四项，每项取值为 `0`、`1` 或 `2`：

- `complexity`：机械操作为 0；需要多步推理为 1；涉及架构或复杂状态为 2。
- `ambiguity`：输入和目标明确为 0；存在少量未知为 1；根因或方案未知为 2。
- `risk`：容易回滚为 0；可能引起局部回归为 1；安全、数据或广泛兼容风险为 2。
- `breadth`：单个局部区域为 0；跨两个模块为 1；跨多个系统或平台为 2。

当 `routing.allow_task_override: true` 时，合计分数用于修正默认档位：

| 总分 | 建议档位 | 建议推理强度 |
| --- | --- | --- |
| 0–2 | fast | low |
| 3–5 | balanced | medium |
| 6–7 | strongest | high |
| 8 | strongest | xhigh（运行时支持时） |

应用以下下限和例外：

- `specialist` 不低于 strongest；特别简单的任务不应创建 `specialist`，而应改用其他角色。
- 涉及安全、数据丢失、公共 API 兼容或大规模迁移的 `reviewer` 使用 strongest/high。
- `tester` 仅执行已知命令时使用 fast/low；需要诊断复杂失败时升为 balanced/medium，若要修改代码则结束测试任务并重新分配。
- 机械且可独立验证的 `worker` 可以降为 fast/low。
- 高档位不能弥补含糊的 TaskSpec；应先缩小任务边界，再决定是否升级模型。
- 任何偏离当前 profile 的升降档都必须在委派前公开；当 `routing.allow_task_override: false` 时，不得自动改变 profile 中的模型或推理强度。

匹配 `routing.task_overrides` 时，任务类型、角色和风险都必须满足配置；`visual_reasoning` 指图像、截图或技术图分析，`computer_use` 指界面操作或观察。`max_risk: low` 对应上述 `risk: 0`。用户明确要求和上述风险下限优先；覆盖系列同样按第四步解析。覆盖结果同样必须事先公开并记录在 TaskSpec 中；不可用时遵循配置的降级策略并说明原因。

## 第四步：映射为实际模型

保持原档位时用角色的 `family`，命中任务覆盖时用覆盖项的 `family`。评分导致档位变化时，按当前 profile 的 `explorer`、`worker`、`specialist` 查找对应档位的系列，当前 profile 缺少该档位时查默认的 `balanced` profile。

1. 在目标系列内筛选支持所需推理强度和任务能力的候选。用户指定完整 ID 时只接受该 ID。需同意的系列可以先解析拟用版本供用户确认，获准前不得调用。
2. 优先选择运行时未标为旧版（Legacy、Previous generation）或弃用的候选。同组按版本各段转整数从左到右比较，缺段补零，选最高版本。不要按字符串、浮点数或返回顺序排序。不同系列之间不比较版本。
3. 目标系列无合适候选时，按 `nearest_tier_then_inherit` 依次尝试同档其他系列、相邻档位、其余档位。以所有 profile 中的 tier 与 family 配对为准，同距离优先低档，跳过已尝试的系列。始终遵守任务能力、风险下限和用户要求。无合规候选时按第一步的条件判断能否继承。

记录实际选择的完整 ID，降级时说明原因。若创建时模型已下线，刷新列表重新解析一次，重新公开变更后再调用。

## 第五步：记录并调用

在 TaskSpec 的 `model_route` 中记录：

```yaml
model_route:
  tier: balanced
  model: 运行时实际模型 ID
  reasoning_effort: medium
  reason: 普通跨文件实现，边界清晰但需要保持行为兼容
```

调用 `spawn_agent` 时：

- `model` 使用上述实际模型 ID。
- `reasoning_effort` 使用该模型明确支持的值。
- 显式设置 `model` 或 `reasoning_effort` 时，`fork_turns` 必须设为 `none` 或有限的正整数，不能使用完整历史继承。
- 若继承主 Agent，则省略这两个覆盖参数，并可根据任务需要决定上下文传递量。
- `fork_turns` 只决定上下文传递量，不用于表达模型能力；无论取值如何，TaskSpec 和角色边界都应在任务消息中完整提供。

模型路由失败不应阻塞整个任务：记录降级原因，使用允许范围内最接近的可用档位，或在确认主 Agent 模型处于允许范围内时继承；若无合规候选，则不创建子 Agent，由主 Agent 继续执行范围明确的工作。

每轮创建前检查 `limits.max_active_subagents`、`limits.max_total_subagents` 和 `limits.max_waves`。这些限制与当前运行时并发槽位取更小值。达到限制后由主 Agent 继续剩余工作，除非用户明确批准扩大本次预算。
