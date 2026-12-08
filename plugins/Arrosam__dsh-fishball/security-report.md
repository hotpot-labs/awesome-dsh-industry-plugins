# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/Arrosam/dsh-fishball
- **校验时间**: 2026-12-08 10:17:24
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 14 | 12 | 7 |
| 🟡 推荐 | 14 | 7 | 7 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2021-06-04 (2013 天前); 公开仓库数: 35; 粉丝数: 3 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 2047; 包名: dsh-fishball-bundle; 描述: All-in-one Fishball embedded edition for DeepSeek Harness (DSH): bundles dsh-age — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - dsh-fishball/docs/history/hand-checks/pile-disclosure.md:124 → 绕过权限限制 (1 处) |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (1): v1.1.0-alpha.1; package.json version: 1.1.0-alpha.1; GitHub Releases (2): v0.1.0-alpha.0, v0.1.0 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | dsh-agent-connector: 1.1.0-alpha.1; dsh-connector-adapter: 1.1.0-alpha.1; dsh-connector-watchdog: 1.1.0-alpha.1; dsh-instance: 1.1.0-alpha.1; @deepseek-ai/dsh-agent: * |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}, "client": {"platform": "web", "inject": ["@deepseek-ai/d; Cordis/DSH 依赖: dsh-agent-connector, dsh-connector-adapter, dsh-connector-watchdog, dsh-instance, @deepseek-ai/dsh-agent; Cordis 配置文件: cordis.patch.yml<br>  - dsh-fishball-instance/README.md:28 → Monkey patch / prototype pollution<br>  - dsh-fishball-instance/integration/fishball-core/tests/core-patch.test.mjs:26 → Monkey patch / prototype pollution<br>  - dsh-fishball-instance/integration/fishball-core/tests/guards.test.mjs:62 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ⚠️  需人工复核 | try/catch: 1740 处, 函数: 36280 个, 比例: 4.8% — try/catch 覆盖比例较低 |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: client.amenities.js; 发现清理逻辑: dsh-fishball-instance/integration/connector/tests/succession.test.mjs; 发现清理逻辑: dsh-fishball-instance/integration/hosted-child/support/hosted-child.mjs |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - .gitignore:10 → 读取环境变量配置 (3 处)<br>  - dsh-fishball-instance/.gitignore:10 → 读取环境变量配置 (3 处)<br>  - dsh-fishball-instance/docs/proposals/child-plugin-updates/README.md:64 → 读取 npm 凭证 (1 处)<br>  - dsh-fishball-instance/integration/fishball-core/tests/shipped-files.test.mjs:23 → 读取环境变量配置 (1 处)<br>  - dsh-fishball-instance/integration/fishball-core/tests/support/compose.mjs:42 → 读取环境变量配置 (1 处)<br>  ... 共 202 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - docs/reviews/dsh-queue-probe.md:6 → 深层目录穿越 (2 处)<br>  - dsh-fishball-instance/docs/proposals/child-plugin-updates/placement.md:11 → 深层目录穿越 (92 处)<br>  - dsh-fishball-instance/docs/proposals/child-plugin-updates/inventory.md:3 → 深层目录穿越 (49 处)<br>  - dsh-fishball-instance/docs/testing/coverage.md:64 → 深层目录穿越 (1 处)<br>  - dsh-fishball-instance/docs/testing/regressions.md:45 → 深层目录穿越 (3 处)<br>  ... 共 429 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ⚠️  需人工复核 | 检测到命令执行:<br>  - tools/local-test-envs/provision.py:50 → Python subprocess (2 处)<br>  - tools/local-test-envs/fb-env:58 → Python subprocess (3 处)<br>  - tools/local-test-envs/test-cli.py:96 → Python subprocess (3 处)<br>  - tools/local-test-envs/model.py:70 → Python subprocess (1 处)<br>  - tools/local-test-envs/runtime.py:72 → Python subprocess (3 处)<br>⚠️ 检测到可能存在命令白名单机制, 需人工确认 |
| 3.4 | 无命令注入风险 | 必查 | ❌ 不通过 | 检测到命令注入风险:<br>  - dsh-fishball/packages/integration-release/tests/support/release.mjs:33 → exec 命令拼接 (1 处) |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - README.zh-CN.md:19 → 探测到 HTTP(S) 网络请求 (25 处)<br>  - README.md:19 → 探测到 HTTP(S) 网络请求 (20 处)<br>  - package.json:9 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - docs/RELEASING.md:99 → 探测到 HTTP(S) 网络请求 (4 处)<br>  - docs/reviews/live-check-dev-1.md:3 → 探测到 HTTP(S) 网络请求 (1 处)<br>涉及的域名: ..., 10.0.0.1, 127.0.0.1, 127.0.0.2, 192.168.1.5, a.example, account, agent-, agent.example, any-host.example (+79 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - dsh-fishball/docs/proposals/dsh-manager-prompt-map.md:36 → 代理/隧道 (1 处)<br>  - dsh-connector/packages/dsh-connector-adapter/README.md:23 → 代理/隧道 (1 处)<br>  - dsh-connector/packages/dsh-connector-adapter/index.js:24 → 代理/隧道 (1 处)<br>  - dsh-connector/packages/dsh-connector-adapter/src/server.js:288 → 代理/隧道 (1 处) |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - README.zh-CN.md:36 → API Key / Token 读取 (4 处)<br>  - README.zh-CN.md:181 → 敏感凭证读取 (6 处)<br>  - TESTING.md:30 → 敏感凭证读取 (1 处)<br>  - README.md:108 → API Key / Token 读取 (3 处)<br>  - README.md:211 → 敏感凭证读取 (3 处)<br>  ... 共 637 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - dsh-fishball-instance/integration/release/tests/support/release.mjs:85 → 写入配置文件 (1 处)<br>  - dsh-fishball-instance/integration/release/tests/support/release.mjs:85 → 写入 DSH 配置 (1 处)<br>  - dsh-fishball-instance/scripts/release/tools.mjs:22 → 写入配置文件 (1 处)<br>  - dsh-fishball-instance/scripts/release/tools.mjs:22 → 写入 DSH 配置 (1 处)<br>  - dsh-fishball-instance/packages/test-helpers/src/host-worker.mjs:70 → 修改设置 (1 处)<br>  ... 共 36 处 — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - dsh-fishball-instance/packages/dsh-instance/tests/stderr-log/stderr-log.test.mjs:229 → node:vm 任意代码执行 (1 处)<br>  - dsh-fishball-instance/packages/test-helpers/src/primitives.mjs:79 → new Function() 任意代码执行 (2 处)<br>  - dsh-fishball-instance/packages/test-helpers/src/browser-sandbox.mjs:76 → node:vm 任意代码执行 (1 处)<br>  - dsh-fishball/packages/integration-core-ui/tests/asks/cases.mjs:149 → node:vm 任意代码执行 (2 处)<br>  - dsh-fishball/packages/core/tests/contracts/multi-security-cases.mjs:109 → node:vm 任意代码执行 (1 处)<br>  ... 共 13 处 |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 28 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - dsh-fishball-instance/docs/proposals/child-plugin-updates/fishball-panel.js:188 → 定时任务 (4 处)<br>  - dsh-fishball-instance/integration/connector/tests/support/hosted-world.mjs:83 → 定时任务 (1 处)<br>  - dsh-fishball-instance/integration/connector/tests/support/hosted-world.mjs:39 → 文件写入 (1 处)<br>  - dsh-fishball-instance/integration/connector/tests/support/hosted-world.mjs:34 → 文件读取 (2 处)<br>  - dsh-fishball-instance/integration/connector/tests/support/declarations.mjs:20 → 文件读取 (1 处)<br>  ... 共 628 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - dsh-fishball-instance/packages/dsh-instance/src/host/remote-embed.js:128 → 云存储上传 (1 处)<br>  - .github/workflows/publish.yml:76 → 云存储上传 (1 处)<br>  - dsh-fishball/DESIGN.md:456 → 云存储上传 (1 处)<br>  - dsh-fishball/docs/proposals/fishball-tool-inventory.md:72 → 云存储上传 (2 处)<br>  - dsh-fishball/docs/history/connector-contract.md:664 → 云存储上传 (1 处)<br>  ... 共 22 处 — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 总依赖数: 4. repo: 4 deps + 0 devDeps |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 240457, 注释行: 50418 (21.0%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 28 个, 例如: tests |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ✅ 通过 | 检测到网络请求, 但 README 中有数据上传说明, 需确认 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - dsh-fishball-instance/packages/dsh-instance/src/native-runtime/constants.js:37 → 硬编码敏感信息 (1 处)<br>  - dsh-fishball-instance/packages/dsh-instance/src/lib/provider-sync-host.js:18 → 硬编码敏感信息 (1 处)<br>  - dsh-fishball-instance/packages/dsh-instance/tests/host/record-target.test.mjs:106 → 硬编码敏感信息 (1 处)<br>  - dsh-fishball-instance/packages/dsh-instance/tests/host/constants.mjs:166 → 硬编码敏感信息 (3 处)<br>  - dsh-fishball-instance/packages/dsh-instance/tests/stderr-log/rows.mjs:115 → 硬编码敏感信息 (5 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - docs/reviews/questions-review-server.md:9 → 读取 git 历史 (1 处)<br>  - docs/reviews/README.md:6 → 读取 git 历史 (1 处)<br>  - dsh-fishball-instance/integration/release/tests/placement-install.test.mjs:187 → 读取文档/压缩文件 (1 处)<br>  - dsh-fishball-instance/integration/release/tests/pack.test.mjs:215 → 读取文档/压缩文件 (1 处)<br>  - dsh-fishball-instance/packages/dsh-instance/tests/placement/set.test.mjs:71 → 遍历用户目录 (1 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (143 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (63 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - dsh-fishball-instance/docs/proposals/child-plugin-updates/README.md:61 → 创建开机自启/系统服务 (1 处)<br>  - dsh-fishball-instance/docs/testing/coverage.md:60 → 创建开机自启/系统服务 (1 处)<br>  - dsh-fishball-instance/integration/hosted-child/support/hosted-child.mjs:516 → 修改系统目录 (1 处)<br>  - dsh-fishball-instance/integration/hosted-child/tests/hosted-token.test.mjs:293 → 创建开机自启/系统服务 (1 处)<br>  - dsh-fishball-instance/scripts/test-package.mjs:1 → 修改系统目录 (1 处)<br>  ... 共 85 处 |
| 6.3 | 支持沙箱运行 | 必查 | ✅ 通过 | 检测到沙箱支持声明: workspace |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (55 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 6 天; 提交总数: 2233 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ⚠️  需人工复核 | 有文档但缺少: CHANGELOG |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 4, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-fishball |
| 校验 URL | https://github.com/Arrosam/dsh-fishball |
| 必查项通过率 | 14/33 (42%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-08 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
