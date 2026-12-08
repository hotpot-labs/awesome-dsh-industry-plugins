# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/Dclef/dsh-cursor-acp
- **校验时间**: 2026-12-08 10:18:37
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 19 | 10 | 4 |
| 🟡 推荐 | 14 | 6 | 8 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2018-09-04 (3016 天前); 公开仓库数: 38; 粉丝数: 27 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 1170; 包名: dsh-bundle-cursor-acp; 描述: DeepSeek Harness host bundle that integrates the official Cursor CLI ACP server  — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ✅ 通过 | 未检测到明显的违法违规模式 |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (1): v0.1.1; package.json version: 0.1.1; GitHub Releases (1): v0.1.1 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | @deepseek-ai/cordis: >=4.0.4 <5; @deepseek-ai/dsh-llm: >=0.2.0-rc.1 <0.2.1-0 \|\| >=0.2.1-0 <0.3.0-0; @deepseek-ai/dsh-subprocess: >=0.2.0-rc.1 <0.2.1-0 \|\| >=0.2.1-0 <0.3.0-0; engines: {"node": ">=22.19", "dsh": ">=0.2.0-rc.1 <0.2.1-0 \|\| >=0.2.1-0 <0.3.0-0"} |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}, "client": {"platform": "web", "inject": ["@deepseek-ai/d; Cordis/DSH 依赖: @deepseek-ai/cordis, @deepseek-ai/dsh-llm, @deepseek-ai/dsh-subprocess; Cordis 配置文件: cordis.patch.yml<br>  - src/session/session-store.ts:79 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ✅ 通过 | try/catch: 178 处, 函数: 929 个, 比例: 19.2% |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: src/index.ts; 发现清理逻辑: src/session/adapter.ts; 发现清理逻辑: src/host/routes.ts |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - src/accounts/paths.ts:8 → 读取环境变量配置 (1 处)<br>  - src/runtime/cursor-cli.ts:140 → 读取环境变量配置 (5 处)<br>  - src/runtime/process-env.ts:31 → 读取环境变量配置 (1 处)<br>  - src/runtime/proxy.ts:70 → 读取环境变量配置 (3 处)<br>  - src/runtime/binary.ts:144 → 读取环境变量配置 (3 处)<br>  ... 共 7 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - src/accounts/paths.ts:9 → 读取用户主目录 (1 处)<br>  - src/runtime/cursor-cli.ts:149 → 读取用户主目录 (1 处)<br>  - src/runtime/binary.ts:191 → 读取用户主目录 (2 处)<br>  - tests/integration-real-cursor.test.ts:79 → 读取用户主目录 (1 处) — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ⚠️  需人工复核 | 检测到命令执行:<br>  - src/accounts/login-driver.ts:41 → 进程执行 (1 处)<br>  - src/runtime/cursor-cli.ts:62 → 进程执行 (1 处)<br>  - src/protocol/agent-link.ts:560 → 进程执行 (1 处)<br>⚠️ 检测到可能存在命令白名单机制, 需人工确认 |
| 3.4 | 无命令注入风险 | 必查 | ✅ 通过 | 未检测到命令注入模式 |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - package-lock.json:38 → 探测到 HTTP(S) 网络请求 (276 处)<br>  - icon.svg:1 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - README.md:5 → 探测到 HTTP(S) 网络请求 (4 处)<br>  - package.json:21 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - docs/claims.md:24 → 探测到 HTTP(S) 网络请求 (1 处)<br>涉及的域名: 127.0.0.1, api2.cursor.sh, cursor.com, github.com, localhost, opencollective.com, registry.npmjs.org, tidelift.com, www.w3.org<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - src/index.ts:23 → 代理/隧道 (1 处)<br>  - src/accounts/manager.ts:10 → 代理/隧道 (1 处)<br>  - src/accounts/login-driver.ts:13 → 代理/隧道 (1 处)<br>  - src/runtime/cursor-cli.ts:18 → 代理/隧道 (1 处)<br>  - src/runtime/acp-runtime.ts:34 → 代理/隧道 (1 处)<br>  ... 共 7 处 |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - README.md:35 → 敏感凭证读取 (2 处)<br>  - docs/claims.md:24 → 敏感凭证读取 (1 处)<br>  - src/accounts/manager.ts:8 → API Key / Token 读取 (2 处)<br>  - src/accounts/login-driver.ts:2 → 敏感凭证读取 (1 处)<br>  - src/runtime/redact.ts:9 → API Key / Token 读取 (3 处)<br>  ... 共 17 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - tests/runtime-accounts-and-client.test.ts:236 → 写入配置文件 (1 处) — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ✅ 通过 | 未检测到危险 API 调用 |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 11 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - src/session/adapter.ts:641 → 定时任务 (1 处)<br>  - src/session/turn-runner.ts:137 → 定时任务 (1 处)<br>  - src/host/panel.ts:2524 → 定时任务 (3 处)<br>  - src/accounts/login-driver.ts:62 → 定时任务 (1 处)<br>  - src/runtime/cursor-cli.ts:52 → 定时任务 (2 处)<br>  ... 共 13 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ✅ 通过 | 未检测到文件窃取/静默上传模式 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 总依赖数: 11. repo: 4 deps + 7 devDeps |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 13142, 注释行: 624 (4.7%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 5 个, 例如: tests |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - src/host/panel.ts:1911 → 明文写入敏感信息 (3 处)<br>  - src/runtime/cursor-cli.ts:201 → 硬编码敏感信息 (1 处)<br>  - tests/runtime-accounts-and-client.test.ts:30 → 硬编码敏感信息 (4 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ✅ 通过 | 未检测到明显的未授权读取模式 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (4 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (1 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - src/runtime/cursor-cli.ts:190 → 修改系统目录 (1 处)<br>  - tests/runtime-accounts-and-client.test.ts:30 → 修改系统目录 (1 处)<br>  - tests/protocol-and-bridge.test.ts:101 → 修改系统目录 (1 处) |
| 6.3 | 支持沙箱运行 | 必查 | ✅ 通过 | 检测到沙箱支持声明: sandbox, 沙箱, 隔离, isolation |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ⚠️  需人工复核 | 未发现临时文件清理逻辑, 需确认 |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 1 天; 提交总数: 13 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ⚠️  需人工复核 | 有文档但缺少: CHANGELOG |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 0, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-cursor-acp |
| 校验 URL | https://github.com/Dclef/dsh-cursor-acp |
| 必查项通过率 | 19/33 (58%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-08 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
