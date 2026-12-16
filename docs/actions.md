# 动作清单

空间对外发布的动作分三类：读、存快照、触发刷新。命名用小写连写（与真实空间一致）。

## 读动作（界面调用）

| 动作 | 说明 |
| --- | --- |
| `getdashboard` | 返回仪表盘快照（记忆、文件、空间、技能、定时任务、项目、服务）+ 上次同步时间 |
| `getagentusage` | 返回 Agent 用量页数据（总量、按项目/功能拆分、趋势、Top Agent）+ 同步时间 |
| `getclis` | 返回 CLI 清单（名称、版本、路径、用途、登录状态、上次核实时间），不含任何密钥 |
| `getprojects` | 返回项目监控行（状态灯、关键状态、上次核实、刷新间隔、跳转目标） |

## 存快照动作（后台刷新完成后调用）

| 动作 | 说明 |
| --- | --- |
| `savedashboardsnapshot` | 写入仪表盘快照；区块传 `null` 保留旧值；`snapshotAt` 必填 |
| `saveagentsnapshot` | 写入 Agent 用量快照；区块传 `null` 保留旧值 |
| `saveclisnapshot` | 写入 CLI 清单；手动登记的记录自动保留 |
| `saveprojectsnapshot` | 写入项目监控状态；`verified=true` 盖当前时间，`status=null` 保留旧状态 |
| `seedsnapshot` | 表为空时种入初始示例快照（首次搭建用） |

字段结构见 `data-model.md`，示例数据见 `../examples/`。

## 触发刷新动作

| 动作 | 说明 |
| --- | --- |
| `refreshall` | 综合刷新：后台核实仪表盘、Agent 用量、CLI、项目监控四块（定时任务的目标动作） |
| `refreshdashboard` | 只刷新仪表盘 |
| `refreshagents` | 只刷新 Agent 用量（重新统计本地 Agent 记录后存快照） |
| `refreshclis` | 只刷新 CLI 清单（核实版本、路径、登录状态） |
| `refreshprojects` | 只刷新项目监控（逐个去真实来源核实，核实不了的保留旧值） |
| `requestsync` | 记录手动同步请求并触发后台核实（界面同步按钮调用） |

## 用户编辑动作

| 动作 | 说明 |
| --- | --- |
| `addskill` | 登记一条自定义技能记录（名称、来源、用途），只登记不安装 |
| `setskillfavorite` | 标记/取消技能「常用」置顶 |
| `updateskillnote` | 保存技能备注 |
| `addcli` | 登记一条 CLI 记录（名称、版本、用途、路径），只登记不安装 |
