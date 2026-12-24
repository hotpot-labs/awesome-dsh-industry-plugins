# CilaWaller/dsh-goal-watchdog

- **仓库地址**: https://github.com/CilaWaller/dsh-goal-watchdog
- **收录分类**: 其他
- **插件简介**: DeepSeek Harness 设置页分区：列出带 Goal 的会话（含冷会话摘要）并按会话开启保护。受保护会话空闲且 Goal 未完成时，看门狗以最新 CAS revision 续跑，尊重 armed 状态与轮次预算；已完成、已 armed、无 Goal 或轮次耗尽的 Goal 不会续跑。事件驱动——不轮询、不生成提示词、不向 agent 暴露修改工具。
- **收录来源**: awesome-dsh-plugin
- **审核日期**: 2026-12-24
- **审核定级**: 🔴 黑名单 (禁止使用)

完整审核报告见同目录 [security-report.md](./security-report.md)。

> ⚠️ 自动审核不等于人工审计，报告中标注「需人工复核」的检查项以人工复核结论为准。
