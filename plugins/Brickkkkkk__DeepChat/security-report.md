# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/Brickkkkkk/DeepChat
- **校验时间**: 2026-12-26 05:01:42
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 13 | 12 | 8 |
| 🟡 推荐 | 14 | 7 | 7 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2017-08-27 (3407 天前); 公开仓库数: 19; 粉丝数: 0 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ❌ 不通过 | 未找到许可证声明 (package.json 无 license 字段且无 LICENSE 文件) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 284; 包名: dsh-plugin-dchat-lite; 描述: DeepChat adds private and group chats, realtime inbox alerts and optional email  — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ✅ 通过 | 未检测到明显的违法违规模式 |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (11): v0.9.0, v0.8.0, v0.7.1, v0.7.0, v0.6.1; package.json version: 0.9.0; GitHub Releases (5): v0.9.0, v0.8.0, v0.7.1, v0.7.0, v0.6.1 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ❌ 不通过 | 未在 package.json 中发现 DSH/Cordis 依赖或 engines 字段 |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"manifestVersion": 1, "bundle": {"patch": "./cordis.patch.yml"}, "client": {"platform": "web", "inj; Cordis 配置文件: cordis.patch.yml<br>  - cloud/http.js:61 → Monkey patch / prototype pollution<br>  - cloud/tests/fixture.js:35 → Monkey patch / prototype pollution<br>  - cloud/tests/mailbox.test.js:17 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ⚠️  需人工复核 | try/catch: 118 处, 函数: 1376 个, 比例: 8.6% — try/catch 覆盖比例较低 |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: client.js; 发现清理逻辑: mobile/wallet-link.mjs; 发现清理逻辑: mobile/agents.mjs |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - .gitignore:11 → 读取环境变量配置 (2 处)<br>  - tests/smoke.py:36 → 读取环境变量配置 (1 处)<br>  - tests/desktop-email.cjs:9 → 读取环境变量配置 (3 处)<br>  - src/chat/inbox.rs:248 → 读取环境变量配置 (13 处)<br>  - src/chat/integration.rs:23 → 读取环境变量配置 (4 处)<br>  ... 共 21 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - mobile/wallet-link.mjs:10 → 读取用户主目录 (1 处)<br>  - mobile/config.mjs:8 → 读取用户主目录 (2 处)<br>  - cloud/tests/mailer.test.js:8 → 深层目录穿越 (2 处)<br>  - android/src/MainActivity.java:224 → 读取用户主目录 (1 处)<br>  - android/chat/session.test.js:6 → 深层目录穿越 (4 处)<br>  ... 共 7 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ⚠️  需人工复核 | 检测到命令执行:<br>  - tests/smoke.py:38 → Python subprocess (3 处)<br>  - mobile/balances.mjs:37 → 进程执行 (1 处)<br>  - deploy/cloud.py:114 → Python subprocess (1 处)<br>⚠️ 检测到可能存在命令白名单机制, 需人工确认 |
| 3.4 | 无命令注入风险 | 必查 | ✅ 通过 | 未检测到命令注入模式 |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - package.json:6 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - README.md:7 → 探测到 HTTP(S) 网络请求 (9 处)<br>  - USAGE.md:3 → 探测到 HTTP(S) 网络请求 (5 处)<br>  - plugin.test.mjs:13 → 探测到 HTTP(S) 网络请求 (6 处)<br>  - DEPLOY.md:3 → 探测到 HTTP(S) 网络请求 (21 处)<br>涉及的域名: -bad.run.app, ..., 127.0.0.1, a, a.b.c.firebasedatabase.app, a.run.app, antigravity.google, api-docs.deepseek.com, api.deepseek.com, app (+68 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - src/mcp.rs:2 → 远控/反向 shell (1 处) |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - Cargo.toml:18 → 敏感凭证读取 (1 处)<br>  - plugin.test.mjs:98 → 敏感凭证读取 (1 处)<br>  - DEPLOY.md:145 → API Key / Token 读取 (1 处)<br>  - DEPLOY.md:23 → 敏感凭证读取 (4 处)<br>  - client.js:31 → 敏感凭证读取 (1 处)<br>  ... 共 85 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ✅ 通过 | 未检测到明显的全局配置修改模式 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ❌ 不通过 | 检测到潜在混淆代码:<br>  - src/mailbox.rs:142 → 连续十六进制转义 (混淆) (1 处)<br>  - android/chat/session.js:60 → 连续十六进制转义 (混淆) (1 处) |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - plugin.test.mjs:52 → node:vm 任意代码执行 (1 处)<br>  - cloud/tests/mailer.test.js:27 → node:vm 任意代码执行 (1 处) |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 0 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - client.js:25 → 定时任务 (1 处)<br>  - .github/workflows/release.yml:35 → 进程控制 (1 处)<br>  - web/app.js:57 → 定时任务 (6 处)<br>  - mobile/wallet-link.mjs:128 → 定时任务 (1 处)<br>  - mobile/server.mjs:63 → 定时任务 (1 处)<br>  ... 共 16 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - tools/install-windows.ps1:113 → 云存储上传 (1 处)<br>  - .github/workflows/release.yml:105 → 云存储上传 (1 处)<br>  - src/chat/integration.rs:85 → 云存储上传 (1 处)<br>  - cloud/package.json:12 → 云服务 SDK (可能用于隐蔽上传) (1 处)<br>  - cloud/package-lock.json:11 → 云服务 SDK (可能用于隐蔽上传) (6 处)<br>  ... 共 6 处 — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 无第三方依赖 |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 12237, 注释行: 263 (2.1%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 10 个, 例如: tests |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ✅ 通过 | 检测到网络请求, 但 README 中有数据上传说明, 需确认 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - tests/desktop-email.cjs:214 → 硬编码敏感信息 (1 处)<br>  - src/chat/local_tests.rs:158 → 硬编码敏感信息 (1 处)<br>  - mobile/tests/balances.test.mjs:13 → 硬编码敏感信息 (1 处)<br>  - mobile/tests/agents.test.mjs:36 → 硬编码敏感信息 (2 处)<br>  - cloud/tests/signals.test.js:12 → 硬编码敏感信息 (4 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - .github/workflows/publish-v0.1.0.yml:30 → 读取 git 历史 (2 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (13 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (6 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - tools/install-macos.sh:75 → 修改系统目录 (3 处)<br>  - mobile/Start-Mac.command:4 → 修改系统目录 (1 处)<br>  - mobile/tests/fixtures/agent.cjs:1 → 修改系统目录 (1 处)<br>  - cloud/email.js:2 → 创建开机自启/系统服务 (1 处)<br>  - android/sign.sh:1 → 修改系统目录 (1 处)<br>  ... 共 10 处 |
| 6.3 | 支持沙箱运行 | 必查 | ⚠️  需人工复核 | 未在文档/配置中检测到沙箱支持声明, 需确认 |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (5 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 1 天; 提交总数: 54 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ⚠️  需人工复核 | 有文档但缺少: CHANGELOG |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 0, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | DeepChat |
| 校验 URL | https://github.com/Brickkkkkk/DeepChat |
| 必查项通过率 | 13/33 (39%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-26 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
