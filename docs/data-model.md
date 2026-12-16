# 数据模型

空间的数据以「快照」为单位存储：每个页签一份最新快照，带 `snapshotAt` 时间戳。界面只读快照；刷新时由后台 Agent 核实真实来源后整份写入。某个区块传 `null` 表示保留旧值。

## 1. 仪表盘快照（dashboard snapshot）

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `snapshotAt` | string | 快照时间（ISO 字符串） |
| `healthSummary` | string \| null | 一句话健康状态摘要 |
| `memory` | array \| null | 记忆概览条目：`{label, valueText, detail}` |
| `files` | array \| null | 关键文件：`{name, sizeBytes, lines, note, status}` |
| `spaces` | array \| null | 已有空间：`{name, status, description}` |
| `skills` | array \| null | 技能清单：`{name, kind, description, isNew, source?, installedAt?}` |
| `crons` | array \| null | 定时任务：`{name, scheduleText, nextRun, target, isSystem}` |
| `projects` | array \| null | 项目概览：`{name, status, detail, deadline}` |
| `services` | array \| null | 已连接服务：`{name, status, detail}` |

示例见 `examples/dashboard.json`。

## 2. Agent 用量快照（agent usage snapshot）

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `snapshotAt` | string | 快照时间 |
| `totalAgents` / `running` / `completed` / `shutdown` / `interrupted` | int | Agent 总数与各状态计数 |
| `totalMessages` / `totalInput` / `totalOutput` | int | 累计消息数、输入/输出 token |
| `todayInput` / `todayOutput` / `todayMessages` / `todayActive` | int | 今日用量与活跃 Agent 数 |
| `projects` | array \| null | 按项目拆分：`{name, agentCount, inputTokens, note}` |
| `functions` | array \| null | 按功能类型拆分：`{name, agentCount, inputTokens, note}` |
| `trend` | array \| null | 每日趋势：`{dateLabel, messageCount, inputTokens, outputTokens, activeAgents}` |
| `topAgents` | array \| null | 用量最高的 Agent：`{label, project, inputTokens}` |

注意：输入 token 会因每轮重发完整上下文而虚高，只适合看相对占比，不要当计费口径。

示例见 `examples/agent-usage.json`。

## 3. CLI 清单（cli snapshot）

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `verifiedAt` | string | 本次核实时间 |
| `clis[]` | array | 每条：`{name, version, path, purpose, status, loginStatus, note, verifiedAt}` |

手动登记的记录带 `isUserAdded` 标记，自动刷新时保留不覆盖。清单里不存任何密钥，只记登录状态的文字描述。

示例见 `examples/clis.json`。

## 4. 项目监控（project monitor）

每个被监控项目一行，固定注册表（项目集合在服务端定义，界面只渲染）：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `key` | string | 项目唯一键 |
| `name` | string | 显示名 |
| `status` | `ok` \| `warn` \| `error` \| `stale` | 状态灯：正常/注意/异常/过期 |
| `keyStatus` | string | 一句话关键状态 |
| `detail` | string | 补充说明 |
| `lastVerifiedAt` | int | 上次核实时间（epoch 秒） |
| `refreshIntervalMinutes` | int | 该项目自己的刷新间隔 |
| `linkTarget` | string | 点击跳转目标（空间 slug 或对话名，可空） |

写入规则：`verified=true` 的条目盖上当前时间；`status=null` 表示本次核实不了，保留旧状态，界面按 `lastVerifiedAt` 显示「多久没核实了」。

示例见 `examples/projects.json`。

## 5. Skill 管理（附加字段）

技能清单本体在仪表盘快照里；Skill 管理页签额外存两样用户数据：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `favorite` | boolean | 是否标记「常用」置顶 |
| `note` | string | 用户备注 |
| 手动登记记录 | object | `{name, source, purpose}`，只登记、不安装 |
