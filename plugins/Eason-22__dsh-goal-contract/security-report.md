# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/Eason-22/dsh-goal-contract
- **校验时间**: 2026-11-29 06:20:01
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 14 | 13 | 6 |
| 🟡 推荐 | 14 | 8 | 6 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: master |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2026-03-26 (248 天前); 公开仓库数: 4; 粉丝数: 0 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 1084; 包名: dsh-goal-contract; 描述: Helps keep an AI agent's goal under control while you are away. It cannot silent — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - README.md:245 → 欺诈行为 (1 处)<br>  - README.en.md:245 → 欺诈行为 (1 处) |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (3): v0.2.6, v0.2.5, v0.2.4; package.json version: 0.2.8; GitHub Releases (3): v0.2.6, v0.2.5, v0.2.4 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | engines: {"node": ">=24"} |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}, "client": {"platform": "web", "immediately": true, "inje; Cordis 配置文件: cordis.patch.yml<br>  - test/settle-queue-tool.test.mjs:13 → Monkey patch / prototype pollution<br>  - test/state-route.test.mjs:1495 → Monkey patch / prototype pollution<br>  - test/panel.test.mjs:1117 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ⚠️  需人工复核 | try/catch: 691 处, 函数: 7616 个, 比例: 9.1% — try/catch 覆盖比例较低 |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: test/gate-after-restart.test.mjs; 发现清理逻辑: test/temp-file-gone.test.mjs; 发现清理逻辑: test/downgrade-gate.test.mjs |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - tools/analyze-session.mjs:81 → 读取环境变量配置 (3 处)<br>  - test/accept-env-failure.test.mjs:86 → 读取环境变量配置 (8 处)<br>  - test/panel.test.mjs:2137 → 读取环境变量配置 (8 处)<br>  - test/smoke.test.mjs:40 → 读取环境变量配置 (1 处)<br>  - test/debts.test.mjs:79 → 读取环境变量配置 (4 处)<br>  ... 共 25 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - tools/analyze-session.mjs:210 → 目录遍历 (1 处)<br>  - test/action-trace.test.mjs:53 → 目录遍历 (1 处)<br>  - test/stuck-wiring.test.mjs:230 → 目录遍历 (1 处)<br>  - test/smoke.test.mjs:497 → 目录遍历 (1 处)<br>  - test/lane-changelog-store.test.mjs:245 → 目录遍历 (2 处)<br>  ... 共 25 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ✅ 通过 | 未检测到命令执行调用 |
| 3.4 | 无命令注入风险 | 必查 | ❌ 不通过 | 检测到命令注入风险:<br>  - src/tools.js:2781 → 开启 shell 模式 (注入风险) (2 处) |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - package.json:61 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - icon.svg:1 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - NOTICE:10 → 探测到 HTTP(S) 网络请求 (2 处)<br>  - README.md:278 → 探测到 HTTP(S) 网络请求 (2 处)<br>  - README.en.md:278 → 探测到 HTTP(S) 网络请求 (2 处)<br>涉及的域名: 127.0.0.1, a, arxiv.org, b, cdn.tailwindcss.com, evil.example, evil.example.com, example.com, github.com, www.w3.org (+1 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ✅ 通过 | 未检测到挖矿/远控/代理等恶意网络模式 |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - tools/analyze-session.mjs:81 → 读取环境变量 API Key/凭证 (3 处)<br>  - test/multi-evidence.test.mjs:602 → 敏感凭证读取 (3 处)<br>  - test/universality.test.mjs:22 → 敏感凭证读取 (1 处)<br>  - test/panel.test.mjs:2137 → 读取环境变量 API Key/凭证 (8 处)<br>  - test/panel.test.mjs:396 → 敏感凭证读取 (2 处)<br>  ... 共 24 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - test/state-route.test.mjs:1689 → 写入配置文件 (1 处)<br>  - test/state-route.test.mjs:1689 → 写入 DSH 配置 (1 处)<br>  - test/goal-change-gate.test.mjs:2610 → 写入配置文件 (1 处)<br>  - test/goal-change-gate.test.mjs:2610 → 写入 DSH 配置 (1 处)<br>  - src/ledger.js:2315 → 修改全局配置 (1 处) — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - test/client-boot.test.mjs:104 → new Function() 任意代码执行 (1 处)<br>  - test/text-repeat-anomaly.test.mjs:31 → new Function() 任意代码执行 (1 处) |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 1 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - tools/analyze-session.mjs:107 → 文件读取 (1 处)<br>  - tools/analyze-session.mjs:269 → 进程控制 (1 处)<br>  - tools/verify-settings-html.mjs:24 → 文件读取 (2 处)<br>  - tools/verify-settings-html.mjs:136 → 进程控制 (2 处)<br>  - test/lane-undeclared-ref.test.mjs:30 → 文件读取 (1 处)<br>  ... 共 201 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - test/goal-change-gate.test.mjs:1744 → 云存储上传 (1 处)<br>  - src/rules.js:2408 → 云存储上传 (5 处)<br>  - docs/implementation-notes.md:293 → 云存储上传 (1 处) — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 无第三方依赖 |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 85703, 注释行: 19521 (22.8%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 1 个, 例如: test |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - test/multi-evidence.test.mjs:604 → 明文写入敏感信息 (1 处)<br>  - test/ledger.test.mjs:436 → 明文写入敏感信息 (1 处)<br>  - src/tools.js:4590 → 从环境变量获取敏感信息 (1 处)<br>  - src/rules.js:3712 → 硬编码敏感信息 (1 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - CHANGELOG.md:125 → 读取 git 历史 (1 处)<br>  - test/debts.test.mjs:65 → 读取 git 历史 (2 处)<br>  - test/goal-change-gate.test.mjs:1806 → 读取 git 历史 (7 处)<br>  - test/fixtures/ledger-session-04f194ae.jsonl:78 → 读取 git 历史 (235 处)<br>  - src/rules.js:3008 → 读取 git 历史 (2 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (62 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (58 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - tools/analyze-session.mjs:1 → 修改系统目录 (1 处)<br>  - scripts/check-readme-consistency.mjs:1 → 修改系统目录 (1 处)<br>  - scripts/ci-run-tests.mjs:1 → 修改系统目录 (1 处)<br>  - scripts/verify-tests.mjs:1 → 修改系统目录 (1 处)<br>  - scripts/check-client-build.mjs:1 → 修改系统目录 (1 处) |
| 6.3 | 支持沙箱运行 | 必查 | ⚠️  需人工复核 | 未在文档/配置中检测到沙箱支持声明, 需确认 |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (17 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 0 天; 提交总数: 226 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ✅ 通过 | 文档齐全: README, CHANGELOG, 配置说明, 使用示例, 安装说明 |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 0, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-goal-contract |
| 校验 URL | https://github.com/Eason-22/dsh-goal-contract |
| 必查项通过率 | 14/33 (42%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-11-29 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
