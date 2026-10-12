# 指令参考

在 GUI 输入 `/` 或打开“/ 指令说明”，可以搜索并选择指令。任务操作需要先选中任务，执行仍需独立确认。

| 指令 | 用途 | 支持范围与说明 |
| --- | --- | --- |
| `/新建` | 创建新会话 | GUI：新建一个独立会话，挂载设置独立保存。 |
| `/任务` | 查看任务 | GUI：查看当前会话的任务，点击卡片选择操作对象。 |
| `/状态` | 查看进度 | GUI：展示所选任务步骤和状态。 |
| `/结果` | 查看结果 | GUI：展示所选任务保存的结果与摘要校验。 |
| `/继续` | 审阅代码 | GUI：打开当前 Python 步骤代码预览，仍需输入 EXECUTE。 |
| `/暂停` | 暂停任务 | GUI：确认后阻止启动后续步骤，在途调用可能完成。 |
| `/恢复` | 解除暂停 | GUI：确认解除暂停，不会自动执行代码。 |
| `/取消任务` | 取消任务 | GUI：确认取消，已产生的外部效果不保证撤销。 |
| `/技能` | 技能与挂载 | GUI：查看本地技能内容，选择新任务的指导技能。 |
| `/工具` | 工具与挂载 | GUI：查看可信工具契约，选择新任务可用工具。 |
| `/帮助` | 指令说明 | GUI：查看全部指令及其支持范围。 |
| `/允许` | 审批文件读取 | GUI：预览当前步骤的工具与准确文件路径，确认后读取一次。 |
| `/拒绝` | 拒绝步骤 | CLI：在 CLI 拒绝当前步骤。 |
| `/重规划` | 重规划 | CLI：在 CLI 起草当前任务的新计划并查看差异。 |
| `/确认` | 确认重规划 | CLI：在 CLI 确认已审阅的重规划。 |
| `/取消` | 取消重规划 | CLI：在 CLI 取消重规划草案。 |
| `/诊断` | 恢复诊断 | CLI：在 CLI 核对检查点及结果证据。 |
| `/失败` | 失败分类 | CLI：在 CLI 查看失败事件及诊断。 |
| `/tool-contracts` | 工具连接检查 | CLI：在 CLI 连接 MCP 并核对契约。 |
| `/help advanced` | 高级指令 | CLI：在 CLI 查看兼容与开发者指令。 |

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
```

授权类、恢复类和重规划类命令需在 CLI 查看当前操作范围并按提示确认。GUI 的挂载不替代这些授权。
