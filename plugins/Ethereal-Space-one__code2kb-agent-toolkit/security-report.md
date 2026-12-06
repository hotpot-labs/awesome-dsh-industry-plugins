# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/Ethereal-Space-one/code2kb-agent-toolkit
- **校验时间**: 2026-12-06 06:27:18
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 17 | 10 | 6 |
| 🟡 推荐 | 14 | 7 | 7 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2025-02-08 (665 天前); 公开仓库数: 7; 粉丝数: 4 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: Apache-2.0 (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 567; 包名: code2kb-dsh; 描述: DeepSeek Harness plugin that ships the Code2KB Agent Toolkit: extract evidence-c — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ✅ 通过 | 未检测到明显的违法违规模式 |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (18): v2.5.1, v2.5.0, v2.4.1, v2.4.0, v2.3.0; package.json version: 2.5.1; GitHub Releases (5): v2.5.1, v2.4.1, v2.4.0, v2.3.0, v2.2.0 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | engines: {"node": ">=20"} |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"manifestVersion": 1, "engines": {"dsh": ">=0.2.2-rc.1"}, "bundle": {"patch": "./cordis.patch.yml"}; Cordis 配置文件: cordis.patch.yml<br>  - conformance/full-stack/browser-service/sources/support/gateway.py:3 → Monkey patch / prototype pollution<br>  - validation/tests/test_governance.py:770 → Monkey patch / prototype pollution<br>  - validation/tests/test_ts_java.py:42 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ✅ 通过 | try/catch: 3 处, 函数: 14 个, 比例: 21.4% |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 未使用定时器, 无资源释放问题 |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - .gitignore:109 → 读取环境变量配置 (1 处)<br>  - conformance/full-stack/browser-service/sources/support/handler.py:7 → 读取环境变量配置 (1 处)<br>  - validation/evidence_trial.py:34 → 读取环境变量配置 (2 处)<br>  - validation/governance.py:349 → 读取环境变量配置 (2 处)<br>  - validation/knowledge.py:211 → 读取环境变量配置 (1 处)<br>  ... 共 24 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - conformance/rule-precedence/README.md:7 → 深层目录穿越 (2 处)<br>  - conformance/collection-scope/README.md:44 → 深层目录穿越 (1 处)<br>  - conformance/public-source/petclinic/README.md:20 → 深层目录穿越 (1 处)<br>  - conformance/public-source/petclinic/frontend/src/app/owners/owner.service.ts:26 → 深层目录穿越 (1 处)<br>  - conformance/ui-behavior/README.md:25 → 深层目录穿越 (2 处)<br>  ... 共 18 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ⚠️  需人工复核 | 检测到命令执行:<br>  - validation/upgrade_plan.py:36 → Python subprocess (2 处)<br>  - validation/protocol_migration.py:32 → Python subprocess (1 处)<br>  - validation/evidence_trial.py:40 → Python subprocess (1 处)<br>  - validation/workflow.py:50 → Python subprocess (7 处)<br>  - validation/evidence_snapshot.py:29 → Python subprocess (1 处)<br>  ... 共 40 处<br>⚠️ 检测到可能存在命令白名单机制, 需人工确认 |
| 3.4 | 无命令注入风险 | 必查 | ✅ 通过 | 未检测到命令注入模式 |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - package.json:39 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - LICENSE:3 → 探测到 HTTP(S) 网络请求 (2 处)<br>  - pyproject.toml:22 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - plugin.json:2 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - ROADMAP.md:53 → 探测到 HTTP(S) 网络请求 (1 处)<br>涉及的域名: 127.0.0.1, agent-plugins.org, api.github.com, code.claude.com, code.example.invalid, developers.openai.com, docs.github.com, docs.npmjs.com, dsh-plugin.org, example.com (+13 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - LICENSE:149 → 挖矿相关 (1 处) |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - conformance/public-source/petclinic/backend/src/main/resources/openapi.yml:2350 → 敏感凭证读取 (3 处)<br>  - validation/evidence_trial.py:11 → 敏感凭证读取 (2 处)<br>  - validation/tests/test_governance.py:884 → 敏感凭证读取 (1 处)<br>  - validation/tests/test_retrieval.py:537 → 敏感凭证读取 (1 处)<br>  - docs/open-source-audit-0.1.0.md:26 → 敏感凭证读取 (1 处)<br>  ... 共 14 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ✅ 通过 | 未检测到明显的全局配置修改模式 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ❌ 不通过 | 检测到潜在混淆代码:<br>  - validation/ui_model.py:42 → 连续十六进制转义 (混淆) (1 处) |
| 4.2 | 无 eval/vm/new Function | 必查 | ✅ 通过 | 未检测到危险 API 调用 |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 0 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - conformance/collection-scope/README.md:59 → 临时文件操作 (1 处)<br>  - conformance/ui-behavior/README.md:38 → 临时文件操作 (1 处)<br>  - validation/tests/test_knowledge.py:508 → 临时文件操作 (1 处)<br>  - docs/batch-review-efficiency-results.md:51 → 临时文件操作 (1 处)<br>  - docs/ui-behavior-contract.md:158 → 临时文件操作 (1 处)<br>  ... 共 7 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - docs/2.5.1-release-notes.md:35 → 云存储上传 (1 处)<br>  - .github/tests/test_release_promotion.py:1 → 云存储上传 (23 处)<br>  - .github/tests/fixtures/fake_release_service.py:59 → 云存储上传 (3 处)<br>  - .github/workflows/publish.yml:26 → 云存储上传 (11 处)<br>  - .github/workflows/release-rehearsal.yml:78 → 云存储上传 (8 处) — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 无第三方依赖 |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 19852, 注释行: 201 (1.0%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 3 个, 例如: spec |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ✅ 通过 | 未检测到明文存储敏感信息 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - CONTRIBUTING.md:19 → 读取 git 历史 (1 处)<br>  - docs/0.5.0-implementation-plan.md:35 → 读取 git 历史 (1 处)<br>  - docs/release-process.md:26 → 读取 git 历史 (1 处)<br>  - docs/validation.md:10 → 读取 git 历史 (1 处)<br>  - docs/full-stack-adaptation-report.md:22 → 读取 git 历史 (1 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (1 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ⚠️  需人工复核 | 未发现一键清理功能, 需确认是否有数据清理机制 |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - conformance/full-stack/native-resource/sources/support/Dockerfile:6 → 修改系统目录 (1 处)<br>  - validation/knowledge.py:1 → 修改系统目录 (1 处)<br>  - scripts/check_conformance.py:1 → 修改系统目录 (1 处)<br>  - scripts/check_relation_conformance.py:1 → 修改系统目录 (1 处)<br>  - scripts/release_receipt.py:1 → 修改系统目录 (1 处)<br>  ... 共 16 处 |
| 6.3 | 支持沙箱运行 | 必查 | ✅ 通过 | 检测到沙箱支持声明: 隔离 |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (1 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 5 天; 提交总数: 53 |
| 7.2 | 未标记停止维护 | 必查 | ❌ 不通过 | 文档中发现弃用标记: 不再支持 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ✅ 通过 | 文档齐全: README, CHANGELOG, 配置说明, 使用示例, 安装说明 |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 86, Forks: 0, Watchers: 0 — 有一定社区基础 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | code2kb-agent-toolkit |
| 校验 URL | https://github.com/Ethereal-Space-one/code2kb-agent-toolkit |
| 必查项通过率 | 17/33 (52%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-06 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
