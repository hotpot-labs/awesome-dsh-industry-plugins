# Applepinea/dsh-wechat-access

- **仓库地址**: https://github.com/Applepinea/dsh-wechat-access
- **收录分类**: 其他
- **插件简介**: 把 dsh 接到个人微信：通过 HTTP 连接本机 agent-wechat 守护进程（不自带客户端），用 SSE 事件流收消息并按游标续传，异步发送带幂等键；支持本地消息归档、私聊/群聊 AI 回复（含图片理解与分条节流）、群内 @ 与撤回自己刚发的消息，并提供 28 个 wx_* 工具，覆盖记忆、情感、内分泌、虚拟人生、表情包、Steam、天气与联网搜索。主人专属工具仍只对主人生效。首次配置面板会给出 agent-wechat 下载链接与 wx tokens create 命令。它的 HTTP 路由没有 DSH 的访问检查，浏览器里打开的网页可以调用它们。
- **收录来源**: awesome-dsh-plugin
- **审核日期**: 2026-12-04
- **审核定级**: 🔴 黑名单 (禁止使用)

完整审核报告见同目录 [security-report.md](./security-report.md)。

> ⚠️ 自动审核不等于人工审计，报告中标注「需人工复核」的检查项以人工复核结论为准。
