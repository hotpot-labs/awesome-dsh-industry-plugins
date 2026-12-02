# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/4Nz/dsh-conch
- **校验时间**: 2026-12-02 20:41:33
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 17 | 10 | 6 |
| 🟡 推荐 | 14 | 8 | 6 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2018-11-18 (2936 天前); 公开仓库数: 5; 粉丝数: 0 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: Apache-2.0 (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 918; 包名: @nz_in_dva/dsh-conch; 描述: Blow the conch and connect DSH with local Claude Code, Codex, and Antigravity se — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - AGENTS.md:58 → 绕过权限限制 (1 处)<br>  - docs/roadmap/tasks.md:177 → 绕过权限限制 (1 处)<br>  - docs/research/T3.4-T6.6-T7.6-visible-handoff-validation.md:121 → 绕过权限限制 (1 处) |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (4): v0.3.2, v0.3.1, v0.3.0, v0.2.0; package.json version: 0.3.2; GitHub Releases (4): v0.3.2, v0.3.1, v0.3.0, v0.2.0 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | @deepseek-ai/dsh-home-paths: 0.2.1-rc.2; @deepseek-ai/cordis: ^4.0.4; @deepseek-ai/dsh-tools: 0.2.1-rc.2; engines: {"node": ">=24.0.0", "dsh": ">=0.2.0 <0.3.0"} |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ✅ 通过 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}, "client": {"inject": ["@deepseek-ai/dsh-client-ui-sideba; Cordis/DSH 依赖: @deepseek-ai/dsh-home-paths, @deepseek-ai/cordis, @deepseek-ai/dsh-tools; Cordis 配置文件: cordis.patch.yml |
| 2.3 | 具备异常捕获机制 | 必查 | ✅ 通过 | try/catch: 656 处, 函数: 3617 个, 比例: 18.1% |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: test/adapters/codex.test.js; 发现清理逻辑: test/adapters/agy.test.js; 发现清理逻辑: test/smoke/visible-codex-smoke.js |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - .gitignore:17 → 读取环境变量配置 (4 处)<br>  - test/adapters/codex-stdio.test.js:35 → 读取环境变量配置 (4 处)<br>  - test/smoke/session-bridge-host-smoke.js:33 → 读取环境变量配置 (4 处)<br>  - test/smoke/codex-smoke.js:18 → 读取环境变量配置 (4 处)<br>  - test/smoke/targeted-dsh-host-smoke.js:17 → 读取环境变量配置 (6 处)<br>  ... 共 45 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - test/adapters/message-progress.test.js:3 → 深层目录穿越 (2 处)<br>  - test/adapters/codex.test.js:12 → 深层目录穿越 (10 处)<br>  - test/adapters/codex-cli.test.js:5 → 深层目录穿越 (1 处)<br>  - test/adapters/codex-rpc.test.js:63 → 深层目录穿越 (8 处)<br>  - test/adapters/codex-stdio.test.js:23 → 深层目录穿越 (5 处)<br>  ... 共 110 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ✅ 通过 | 未检测到命令执行调用 |
| 3.4 | 无命令注入风险 | 必查 | ❌ 不通过 | 检测到命令注入风险:<br>  - test/storage/database.test.js:54 → 命令字符串拼接变量 (注入风险) (1 处)<br>  - test/storage/database.test.js:54 → exec 命令拼接 (1 处)<br>  - src/storage/database.ts:42 → 命令字符串拼接变量 (注入风险) (1 处)<br>  - src/storage/database.ts:42 → exec 命令拼接 (1 处) |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - package-lock.json:33 → 探测到 HTTP(S) 网络请求 (119 处)<br>  - package.json:19 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - LICENSE:4 → 探测到 HTTP(S) 网络请求 (2 处)<br>  - README.md:3 → 探测到 HTTP(S) 网络请求 (9 处)<br>  - README.en.md:43 → 探测到 HTTP(S) 网络请求 (8 处)<br>涉及的域名: 127.0.0.1, attacker.invalid, cli.github.com, developers.openai.com, docs.npmjs.com, example.com, github.com, localhost, opencollective.com, raw.githubusercontent.com (+5 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - LICENSE:150 → 挖矿相关 (1 处)<br>  - test/adapters/codex-rpc.test.js:63 → 代理/隧道 (1 处)<br>  - src/adapters/codex/reader.ts:4 → 代理/隧道 (1 处)<br>  - docs/research/T5.2-T7.4-codex-desktop-send-feasibility.md:75 → 远控/反向 shell (9 处)<br>  - docs/research/claude-session-relay-feasibility.md:124 → 远控/反向 shell (1 处) |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - README.en.md:63 → 敏感凭证读取 (5 处)<br>  - CHANGELOG.md:45 → 敏感凭证读取 (1 处)<br>  - test/adapters/codex.test.js:106 → 敏感凭证读取 (1 处)<br>  - test/adapters/codex-stdio.test.js:35 → 读取环境变量 API Key/凭证 (4 处)<br>  - test/adapters/codex-stdio.test.js:16 → 敏感凭证读取 (2 处)<br>  ... 共 76 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - test/adapters/agy.test.js:198 → 写入配置文件 (1 处)<br>  - test/smoke/visible-codex-smoke.js:27 → 写入配置文件 (1 处)<br>  - test/smoke/visible-claude-smoke.js:43 → 写入配置文件 (1 处)<br>  - test/scripts/skills.test.js:97 → 写入配置文件 (1 处)<br>  - test/services/agent-notify.test.js:82 → 写入配置文件 (3 处)<br>  ... 共 11 处 — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ✅ 通过 | 未检测到危险 API 调用 |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 7 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - test/adapters/codex.test.js:6 → 临时文件操作 (3 处)<br>  - test/adapters/codex-rpc.test.js:62 → 进程控制 (1 处)<br>  - test/adapters/codex-stdio.test.js:95 → 定时任务 (2 处)<br>  - test/adapters/codex-stdio.test.js:16 → 进程控制 (2 处)<br>  - test/adapters/agy.test.js:335 → 开启监听端口 (1 处)<br>  ... 共 90 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - .github/workflows/ci.yml:26 → 云存储上传 (1 处) — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 总依赖数: 7. repo: 1 deps + 6 devDeps |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 37307, 注释行: 634 (1.7%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 63 个, 例如: test |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - test/adapters/agy.test.js:295 → 明文写入敏感信息 (1 处)<br>  - test/adapters/agy.test.js:343 → 硬编码敏感信息 (1 处)<br>  - test/smoke/visible-codex-smoke.js:27 → 明文写入敏感信息 (1 处)<br>  - test/smoke/visible-codex-smoke.js:22 → 硬编码敏感信息 (1 处)<br>  - test/smoke/codex-smoke.js:83 → 硬编码敏感信息 (1 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - AGENTS.md:59 → 读取 git 历史 (1 处)<br>  - docs/superpowers/plans/T1-T2-T4-T5-T6-review-fixes-plan.md:5 → 读取 git 历史 (2 处)<br>  - docs/superpowers/plans/T2.3-T3-T6-non-T7-completion.md:22 → 读取 git 历史 (1 处)<br>  - docs/superpowers/plans/T0-T1-T3-T7-plugin-delivery-plan.md:54 → 读取 git 历史 (2 处)<br>  - docs/superpowers/plans/T1-T2-T3-T5-T6-T7-status-routing-fix.md:23 → 读取 git 历史 (1 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (40 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (5 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - test/adapters/claude.test.js:105 → 修改系统目录 (1 处)<br>  - test/services/visible-launch.test.js:23 → 修改系统目录 (1 处)<br>  - test/services/setup.test.js:85 → 修改系统目录 (3 处)<br>  - test/services/doubao-access.test.js:169 → 修改系统目录 (2 处)<br>  - skills/claude-notify/start.mjs:368 → 修改系统目录 (1 处)<br>  ... 共 15 处 |
| 6.3 | 支持沙箱运行 | 必查 | ✅ 通过 | 检测到沙箱支持声明: 沙箱, 隔离 |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (4 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 0 天; 提交总数: 164 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ✅ 通过 | 文档齐全: README, CHANGELOG, 配置说明, 使用示例, 安装说明 |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 1, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-conch |
| 校验 URL | https://github.com/4Nz/dsh-conch |
| 必查项通过率 | 17/33 (52%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-02 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
