# 指令参考

在 GUI 输入 `/` 或打开“/ 指令说明”，可以搜索并选择指令。任务操作需要先选中任务；步骤按当前对话审批模式推进；平衡模式下覆盖和代码执行仍需确认，自主执行需用户明确授权。

| 指令 | 用途 | 支持范围与说明 |
| --- | --- | --- |
| `/projects` · `/项目` · `/project` | 项目工作区 | GUI：CLI：/projects、/project-new 名称、/project-use 编号、/project-show、/project-instructions 内容、/project-off；GUI 使用侧栏项目。 |
| `/library` · `/资料库` | 资料库 | GUI：CLI：/library add 文件路径、search 问题、list、mount ID、unmount ID、remove ID；GUI 使用侧栏资料库。 |
| `/memory` · `/记忆` | 会话记忆 | GUI：CLI：/memory [检索词] 查看当前对话的摘要、预算和相关记忆。 |
| `/expert` · `/专家` | 专家模式 | GUI：CLI：/expert list、use ID、off、show、status、import JSON路径、remove ID；GUI 使用侧栏专家模式。 |
| `/autonomy` · `/审批模式` | 审批模式 | GUI：CLI：/autonomy strict\|balanced\|autonomous；自主执行需要确认，仅作用于当前对话。 |
| `/终端` · `/term` | 终端与 Agent | GUI：在指定目录打开持续 PowerShell，直接输入命令或交给 Agent 连续工作；也支持单次审批。 |
| `/terminal` · `/单次终端` | CLI 终端 | CLI：CLI 用法：/terminal {"cwd":"绝对目录","command":"命令","timeout_seconds":60}；再 /tool-approve 编号。 |
| `/聊天` · `/chat` | 普通对话 | GUI：直接对话，按需搜索公开资料；复杂执行可确认创建任务，历史与 CLI 共用。 |
| `/任务模式` · `/task-mode` | 任务模式 | GUI：自动选择能力；按权限执行低风险步骤，覆盖文件和代码执行需要确认。 |
| `/新建` · `/new` | 创建新会话 | GUI：新建一个独立会话，挂载设置独立保存。 |
| `/任务` · `/workflow` | 查看任务 | GUI：查看当前会话的任务，点击卡片选择操作对象。 |
| `/流程` · `/flow` | 逐步查看任务流程 | GUI：GUI 点击流程节点查看输入与输出；CLI：/流程 任务编号。 |
| `/状态` · `/progress` | 查看进度 | GUI：展示所选任务步骤和状态。 |
| `/结果` · `/results` | 查看结果 | GUI：展示所选任务保存的结果与摘要校验。 |
| `/继续` · `/continue` | 审阅代码 | GUI：打开当前 Python 步骤代码预览，仍需输入 EXECUTE。 |
| `/暂停` · `/pause` | 暂停任务 | GUI：确认后阻止启动后续步骤，在途调用可能完成。 |
| `/恢复` · `/unpause` | 解除暂停 | GUI：确认解除暂停，不会自动执行代码。 |
| `/取消任务` · `/cancel-task` | 取消任务 | GUI：确认取消，已产生的外部效果不保证撤销。 |
| `/技能` · `/skills` | 技能与挂载 | GUI：查看本地技能内容，选择新任务的指导技能。 |
| `/skill-search` · `/搜索技能` | 在线技能检索 | CLI：CLI：/skill-search 关键词；查询官方 Skill 目录。GUI 在技能库中搜索。 |
| `/skill-install` · `/安装技能` | 安装在线技能 | CLI：CLI：/skill-install anthropic-技能名；安装并挂载到当前会话。 |
| `/工具` · `/tool-inbox` · `/tools` | 工具库 | GUI：查看自动选择的可信工具；在权限设置中禁用工具。 |
| `/agent` · `/自动任务` | 自动任务 | CLI：CLI 用法：/agent 目标；自动规划并推进允许的步骤。 |
| `/tool-approve` · `/审批工具` | 确认工具步骤 | CLI：CLI 用法：/tool-approve 任务序号；查看参数并确认。 |
| `/mcp-tools` · `/发现工具` | MCP 服务发现 | CLI：CLI 用法：/mcp-tools [配置文件]；连接标准 MCP 并列出工具。 |
| `/tool-modes` · `/工具权限` | 查看工具权限 | GUI：CLI 查看与 GUI 共用的工具策略和工作目录。 |
| `/tool-mode` · `/设置工具权限` | 设置工具权限 | CLI：CLI 用法：/tool-mode 工具名 auto\|ask\|deny；立即作用于两端。 |
| `/帮助` · `/help` · `/?` | 指令说明 | GUI：查看全部指令及其支持范围。 |
| `/允许` · `/allow` | 审批文件读取 | GUI：预览当前步骤的工具与准确文件路径，确认后读取一次。 |
| `/拒绝` · `/reject` | 拒绝步骤 | CLI：在 CLI 拒绝当前步骤。 |
| `/重规划` · `/replan` | 重规划 | CLI：在 CLI 起草当前任务的新计划并查看差异。 |
| `/确认` · `/confirm-replan` | 确认重规划 | CLI：在 CLI 确认已审阅的重规划。 |
| `/取消` · `/cancel-replan` | 取消重规划 | CLI：在 CLI 取消重规划草案。 |
| `/诊断` · `/diagnose` | 恢复诊断 | CLI：在 CLI 核对检查点及结果证据。 |
| `/失败` · `/failures` | 失败分类 | CLI：在 CLI 查看失败事件及诊断。 |
| `/tool-contracts` · `/工具契约` | 工具连接检查 | CLI：在 CLI 连接 MCP 并核对契约。 |
| `/help advanced` · `/帮助 高级` · `/help all` · `/帮助 全部` | 高级指令 | CLI：在 CLI 查看兼容与开发者指令。 |

## CLI 兼容命令

CLI 的 `/help advanced` 列出高级与兼容命令。以下为现有帮助原文，GUI 不将其转换为任意终端命令。

```text
兼容及开发者命令（高级）
/multi /multi-status /multi-approve /multi-deny
/flow-code /flow-status /flow-approve /flow-deny
/auto on|off /auto-status
/code-propose /code-approve /code-deny /code-status
/permissions /permit /deny-read /allow-read /revoke-read
/skills /agent-step-run /agent-step-approve /agent-step-result
/step-run /step-approve /step-result
/plan-new /plans /plan /plan-approve /plan-reject
/task-new /tasks /task /step /task-events /task-cancel
/new /use /sessions /runs /events /status /interrupted /resume /approve-resume

中英文指令对照（参数保持原样）
/help · /帮助 · /?   高级=advanced / 全部=all
/chat · /聊天
/task-mode · /任务模式
/history · /对话记录
/new · /新建
/sessions · /会话
/use · /切换会话
/rename-session · /重命名会话
/rename-task · /重命名任务
/delete-session · /删除会话
/delete-task · /删除任务
/delete-confirm · /确认删除
/delete-cancel · /取消删除
/projects · /项目 · /project
/project-new · /新建项目
/project-use · /切换项目
/project-show · /当前项目
/project-off · /移出项目
/project-instructions · /项目指令
/library · /资料库   列表=list / 添加=add / 搜索=search / 挂载=mount / 卸载=unmount / 删除=remove
/memory · /记忆
/expert · /专家   列表=list / 使用=use / 关闭=off / 详情=show / 状态=status / 导入=import / 删除=remove
/autonomy · /审批模式   严格=strict / 平衡=balanced / 自主=autonomous
/term · /终端   打开=open / 列表=list / 读取=read / 发送=send / 代理=agent / 批准=approve / 中断=interrupt / 关闭=close / 信任=trust / 撤销=revoke
/terminal · /单次终端
/agent · /自动任务
/tool-approve · /审批工具
/mcp-tools · /发现工具
/tool-modes · /工具权限
/tool-mode · /设置工具权限   自动=auto / 询问=ask / 禁用=deny
/skills · /技能
/skill-search · /搜索技能
/skill-install · /安装技能
/tool-inbox · /工具 · /tools
/tool-sync · /同步工具
/tool-review · /知悉工具
/tool-info · /工具详情
/tool-contracts · /工具契约
/permissions · /权限
/permission-set · /设置权限   自动=auto / 询问=always_ask / 禁用=deny
/permission-info · /权限详情
/permission-reset · /重置权限
/permission-requests · /权限申请列表
/permission-request · /申请权限
/permission-confirm · /确认权限
/permission-cancel · /取消权限申请
/permit · /授权读取   本次=once / 会话=session / 永久=always
/deny-read · /拒绝读取
/allow-read · /允许读取
/revoke-read · /撤销读取
/agent-pending · /待处理请求
/agent-cancel · /取消请求
/recovery-status · /恢复状态
/recovery-check · /恢复检查
/runs · /运行记录
/events · /运行事件
/status · /运行状态
/interrupted · /中断记录
/resume · /恢复运行
/approve-resume · /批准恢复
/task-list · /待处理任务
/task-continue · /继续任务
/task-replan · /重新规划任务
/task-status · /任务状态
/approve · /批准任务
/deny · /拒绝任务
/task-catalog · /任务目录
/multi · /多步计划
/multi-status · /多步状态
/multi-approve · /批准步骤
/multi-deny · /拒绝步骤
/multi-result · /步骤结果
/multi-results · /全部结果
/multi-pause · /暂停多步任务
/multi-recover · /恢复多步任务
/multi-cancel · /取消多步任务
/multi-diagnose · /诊断多步任务
/multi-dag · /依赖图
/multi-replan · /多步重规划
/multi-replan-status · /重规划状态
/multi-replan-approve · /批准重规划
/multi-replan-deny · /拒绝重规划
/goal-status · /目标状态
/goal-spec · /目标说明
/flow-code · /代码流程
/flow-status · /流程状态
/flow-approve · /批准流程
/flow-deny · /拒绝流程
/auto · /自动模式   开启=on / 关闭=off
/auto-status · /自动模式状态
/code-propose · /提议代码
/code-approve · /批准代码
/code-deny · /拒绝代码
/code-status · /代码状态
/agent-step-run · /运行代理步骤
/agent-step-approve · /批准代理步骤
/agent-step-result · /代理步骤结果
/step-run · /运行步骤
/step-approve · /确认步骤
/step-result · /查看步骤结果
/plan-new · /新建计划
/plans · /计划列表
/plan · /计划详情
/plan-approve · /批准计划
/plan-reject · /拒绝计划
/task-new · /新建手动任务
/tasks · /手动任务列表
/task · /手动任务详情
/step · /步骤详情
/task-events · /任务事件
/task-cancel · /取消手动任务
/debug · /调试
/任务 · /workflow
/当前 · /current
/状态 · /progress
/结果 · /results
/继续 · /continue
/允许 · /allow
/拒绝 · /reject
/重规划 · /replan
/确认 · /confirm-replan
/取消 · /cancel-replan
/暂停 · /pause
/恢复 · /unpause
/取消任务 · /cancel-task
/诊断 · /diagnose
/失败 · /failures
/流程 · /flow
```

高级恢复与重规划以 CLI 预览提示为准。GUI 支持文件与工具审批；技能挂载不授予执行权限。当前对话的审批模式优先于旧帮助中逐步确认的默认描述，工具禁用始终优先。
