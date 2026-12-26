# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/ChatCut-Inc/agent-plugin
- **校验时间**: 2026-12-26 05:02:04
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 18 | 8 | 7 |
| 🟡 推荐 | 14 | 7 | 7 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2024-12-13 (742 天前); 公开仓库数: 7; 粉丝数: 56 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: Apache-2.0 (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 2359; 包名: chatcut-agent-plugin; 描述: AI video editor for DeepSeek Harness — connects to local ChatCut Desktop MCP for — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - codex/skills/voice/SKILL.md:578 → 欺诈行为 (3 处)<br>  - codex/skills/voice/SKILL.md:130 → 盗版/侵权 (1 处)<br>  - codex/skills/video-gen/references/seedance2.md:31 → 盗版/侵权 (1 处)<br>  - codex/skills/shader-gen/SKILL.md:177 → 盗版/侵权 (1 处)<br>  - codex/skills/digital-human/SKILL.md:247 → 欺诈行为 (3 处)<br>  ... 共 39 处 |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (2): v1.12.0, v1.11.1; package.json version: 1.12.0; GitHub Releases (2): v1.12.0, v1.11.1 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | engines: {"node": ">=18", "dsh": ">=0.1.0-rc.7"} |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ✅ 通过 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}}; Cordis 配置文件: cordis.patch.yml |
| 2.3 | 具备异常捕获机制 | 必查 | ✅ 通过 | try/catch: 175 处, 函数: 1174 个, 比例: 14.9% |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: claude/scripts/mcp-launch.mjs; 发现清理逻辑: dsh/scripts/mcp-launch.mjs |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - codex/skills/visual-analysis/scripts/concat-images.mjs:46 → 读取环境变量配置 (1 处)<br>  - codex/skills/asset-import/scripts/upload-media.mjs:138 → 读取环境变量配置 (9 处)<br>  - claude-directory/skills/visual-analysis/scripts/concat-images.mjs:46 → 读取环境变量配置 (1 处)<br>  - qwen-assistant/scripts/build-zip.mjs:120 → 读取环境变量配置 (1 处)<br>  - tests/dsh-plugin.test.mjs:18 → 读取环境变量配置 (3 处)<br>  ... 共 17 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - tests/video-remake.test.mjs:22 → 深层目录穿越 (2 处)<br>  - tests/codex-store-package.test.mjs:133 → 深层目录穿越 (1 处)<br>  - tests/digital-human.test.mjs:21 → 深层目录穿越 (1 处)<br>  - tests/cursor-marketplace-split.test.mjs:90 → 深层目录穿越 (1 处)<br>  - grok/skills/talking-head-guide/references/multicam.md:3 → 深层目录穿越 (1 处)<br>  ... 共 10 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ✅ 通过 | 未检测到命令执行调用 |
| 3.4 | 无命令注入风险 | 必查 | ❌ 不通过 | 检测到命令注入风险:<br>  - codex/skills/visual-analysis/scripts/concat-images.mjs:261 → 命令字符串拼接变量 (注入风险) (1 处)<br>  - claude-directory/skills/visual-analysis/scripts/concat-images.mjs:261 → 命令字符串拼接变量 (注入风险) (1 处)<br>  - grok/skills/visual-analysis/scripts/concat-images.mjs:261 → 命令字符串拼接变量 (注入风险) (1 处)<br>  - claude/skills/visual-analysis/scripts/concat-images.mjs:261 → 命令字符串拼接变量 (注入风险) (1 处)<br>  - antigravity/skills/visual-analysis/scripts/concat-images.mjs:261 → 命令字符串拼接变量 (注入风险) (1 处) |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - package.json:7 → 探测到 HTTP(S) 网络请求 (4 处)<br>  - README.md:4 → 探测到 HTTP(S) 网络请求 (69 处)<br>  - SECURITY.md:12 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - gemini-extension.json:7 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - LICENSE:3 → 探测到 HTTP(S) 网络请求 (2 处)<br>涉及的域名: 127.0.0.1, ai.byteplus.com, ai.google.dev, antigravity.google, api.chatcut.io, app.chatcut.io, blog.google, catalog.msh.team, cdn.jsdelivr.net, chatcut.io (+17 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - LICENSE:149 → 挖矿相关 (1 处)<br>  - qwen-assistant/LICENSE:149 → 挖矿相关 (1 处)<br>  - qwen-assistant/chatcut-video-editor/LICENSE:149 → 挖矿相关 (1 处)<br>  - qwen-assistant/chatcut-audio-dubbing/LICENSE:149 → 挖矿相关 (1 处)<br>  - qwen-assistant/chatcut-motion-graphics-effects/LICENSE:149 → 挖矿相关 (1 处)<br>  ... 共 13 处 |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - SECURITY.md:14 → 敏感凭证读取 (1 处)<br>  - chatcut-desktop-codex-plugin/skills/connect-chatcut-desktop/SKILL.md:39 → 敏感凭证读取 (4 处)<br>  - codex/skills/visual-analysis/scripts/concat-images.mjs:46 → 读取环境变量 API Key/凭证 (1 处)<br>  - codex/skills/chatcut-plugin-basics/SKILL.md:14 → 敏感凭证读取 (1 处)<br>  - codex/skills/asset-import/SKILL.md:19 → 敏感凭证读取 (1 处)<br>  ... 共 40 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ✅ 通过 | 未检测到明显的全局配置修改模式 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ✅ 通过 | 未检测到危险 API 调用 |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 0 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - codex/skills/visual-analysis/scripts/concat-images.mjs:297 → 进程控制 (2 处)<br>  - codex/skills/multicam-sync/scripts/transcript-offset.mjs:74 → 文件读取 (1 处)<br>  - codex/skills/multicam-sync/scripts/transcript-offset.mjs:37 → 进程控制 (9 处)<br>  - codex/skills/create-motion-graphics/SKILL.md:132 → 临时文件操作 (1 处)<br>  - codex/skills/asset-import/scripts/serve-local-media.mjs:179 → 开启监听端口 (1 处)<br>  ... 共 55 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - chatcut-desktop-codex-plugin/skills/connect-chatcut-desktop/SKILL.md:56 → 云存储上传 (1 处)<br>  - codex/skills/visual-analysis/SKILL.md:19 → 云存储上传 (1 处)<br>  - codex/skills/known-errors/SKILL.md:20 → 云存储上传 (2 处)<br>  - codex/skills/voice/SKILL.md:3 → 云存储上传 (8 处)<br>  - codex/skills/voice/references/fix-spoken-mistakes.md:41 → 云存储上传 (2 处)<br>  ... 共 172 处 — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 无第三方依赖 |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 23032, 注释行: 485 (2.1%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 1 个, 例如: tests |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ✅ 通过 | 未检测到明文存储敏感信息 |
| 5.4 | 无未授权读取 | 必查 | ✅ 通过 | 未检测到明显的未授权读取模式 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (13 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ⚠️  需人工复核 | 未发现一键清理功能, 需确认是否有数据清理机制 |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ❌ 不通过 |   - README.md:71 → 要求 root/sudo 权限 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - codex/skills/visual-analysis/scripts/concat-images.mjs:1 → 修改系统目录 (7 处)<br>  - codex/skills/multicam-sync/scripts/transcript-offset.mjs:1 → 修改系统目录 (1 处)<br>  - codex/skills/asset-import/scripts/serve-local-media.mjs:1 → 修改系统目录 (1 处)<br>  - codex/skills/asset-import/scripts/upload-media.mjs:1 → 修改系统目录 (1 处)<br>  - claude-directory/skills/visual-analysis/scripts/concat-images.mjs:1 → 修改系统目录 (7 处)<br>  ... 共 27 处 |
| 6.3 | 支持沙箱运行 | 必查 | ⚠️  需人工复核 | 未在文档/配置中检测到沙箱支持声明, 需确认 |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (10 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 0 天; 提交总数: 207 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ⚠️  需人工复核 | 有文档但缺少: CHANGELOG |
| 7.6 | 有社区背书 | 推荐 | ✅ 通过 | Stars: 1227, Forks: 107, Watchers: 4 — 高 Star 量 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | agent-plugin |
| 校验 URL | https://github.com/ChatCut-Inc/agent-plugin |
| 必查项通过率 | 18/33 (55%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-26 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
