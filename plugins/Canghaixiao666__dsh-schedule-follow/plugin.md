# Canghaixiao666/dsh-schedule-follow

- **仓库地址**: https://github.com/Canghaixiao666/dsh-schedule-follow
- **收录分类**: 其他
- **插件简介**: 在 dsh-session-rotate 把会话换新后，把投递到已有旧会话的定时任务改投到新会话；须把 deferArchiveMinutes 设为至少 1（或关闭 archiveOnRotate），因为 DSH 0.3.0-rc.4 的立即归档会删掉指向旧会话的 active 任务；不改 new 和 new_once 目标。
- **收录来源**: awesome-dsh-plugin
- **审核日期**: 2026-12-21
- **审核定级**: 🔴 黑名单 (禁止使用)

完整审核报告见同目录 [security-report.md](./security-report.md)。

> ⚠️ 自动审核不等于人工审计，报告中标注「需人工复核」的检查项以人工复核结论为准。
