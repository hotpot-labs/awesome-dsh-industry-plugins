# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/379385796-sys/dsh-sekai-simulator
- **校验时间**: 2026-12-21 04:37:59
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 17 | 11 | 5 |
| 🟡 推荐 | 14 | 8 | 6 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2026-10-21 (60 天前); 公开仓库数: 5; 粉丝数: 0 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 1944; 包名: @local/dsh-sekai-simulator; 描述: SEKAI Simulator：面向 DeepSeek Harness 的人物与故事推演引擎（AI-powered Fanfiction, Roleplay & — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ✅ 通过 | 未检测到明显的违法违规模式 |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (5): v1.0.3, v1.0.2, v1.0.1-beta.2, v1.0.1-beta.1, v1.0.1; package.json version: 1.0.3; GitHub Releases (5): v1.0.3, v1.0.2, v1.0.1, v1.0.1-beta.2, v1.0.1-beta.1 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | @deepseek-ai/cordis: 4.2.1; @deepseek-ai/dsh-llm: 0.3.0-rc.4; @deepseek-ai/dsh-home-paths: 0.3.0-rc.4; @deepseek-ai/dsh-scope: 0.3.0-rc.4; @deepseek-ai/dsh-tools: 0.3.0-rc.4 |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./source/cordis.patch.yml"}, "client": {"platform": "web", "inject": ["@deepse; Cordis/DSH 依赖: @deepseek-ai/cordis, @deepseek-ai/dsh-llm, @deepseek-ai/dsh-home-paths, @deepseek-ai/dsh-scope, @deepseek-ai/dsh-tools<br>  - source/client.js:1221 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ⚠️  需人工复核 | try/catch: 665 处, 函数: 6803 个, 比例: 9.8% — try/catch 覆盖比例较低 |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: source/deactivation.js; 发现清理逻辑: source/index.js; 发现清理逻辑: source/semantic/autopilot.js |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - .gitignore:2 → 读取环境变量配置 (2 处)<br>  - source/index.js:7301 → 读取环境变量配置 (9 处)<br>  - source/rule-pack.js:52 → 读取环境变量配置 (2 处)<br>  - source/test/m8j-scene-state.test.mjs:297 → 读取环境变量配置 (1 处)<br>  - source/test/m14-rule-integrity.test.mjs:50 → 读取环境变量配置 (2 处)<br>  ... 共 24 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - probes/lib/bound.mjs:11 → 深层目录穿越 (2 处)<br>  - source/deploy-production-rules.mjs:35 → 读取用户主目录 (1 处)<br>  - source/test/semantic.test.mjs:6 → 深层目录穿越 (1 处)<br>  - source/test/m14-rule-integrity.test.mjs:280 → 深层目录穿越 (1 处)<br>  - source/test/dialogue.test.mjs:2 → 深层目录穿越 (1 处)<br>  ... 共 17 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ✅ 通过 | 未检测到命令执行调用 |
| 3.4 | 无命令注入风险 | 必查 | ✅ 通过 | 未检测到命令注入模式 |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - README.md:2 → 探测到 HTTP(S) 网络请求 (21 处)<br>  - RELEASE_NOTES_1.0.1-beta.2.md:372 → 探测到 HTTP(S) 网络请求 (8 处)<br>  - RELEASE_NOTES_1.0.1-beta.1.md:5 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - source/client.js:49 → fetch 网络请求 (1 处)<br>  - source/index.js:7439 → 探测到 HTTP(S) 网络请求 (1 处)<br>涉及的域名: 127.0.0.1, example.com, github.com, img.shields.io, localhost, static.cloudflareinsights.com<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ✅ 通过 | 未检测到挖矿/远控/代理等恶意网络模式 |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - .gitignore:5 → 敏感凭证读取 (1 处)<br>  - CHANGELOG.md:247 → 敏感凭证读取 (1 处)<br>  - probes/lib/bound.mjs:29 → 敏感凭证读取 (3 处)<br>  - source/memory.js:27 → 敏感凭证读取 (5 处)<br>  - source/README.md:216 → 敏感凭证读取 (2 处)<br>  ... 共 75 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - validation/collect-validation.mjs:40 → 写入配置文件 (1 处) — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - source/test/m11-1-output-isolation.test.mjs:70 → node:vm 任意代码执行 (1 处)<br>  - source/test/m10-4b-prologue-fix.test.mjs:225 → node:vm 任意代码执行 (1 处) |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 6 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - scripts/check-package.mjs:31 → 进程控制 (1 处)<br>  - source/client.js:1325 → 定时任务 (5 处)<br>  - source/index.js:327 → 定时任务 (4 处)<br>  - source/semantic/autopilot.js:265 → 定时任务 (4 处)<br>  - source/test/m14-rule-integrity.test.mjs:309 → 开启监听端口 (2 处)<br>  ... 共 17 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ✅ 通过 | 未检测到文件窃取/静默上传模式 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 总依赖数: 1. repo: 1 deps + 0 devDeps |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 64761, 注释行: 5623 (8.7%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 1 个, 例如: test |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - source/test/m6i1-cognition.test.mjs:5 → 硬编码敏感信息 (1 处)<br>  - source/test/stage3-gate1-p0-integration.test.mjs:17 → 硬编码敏感信息 (2 处)<br>  - source/test/material-library.test.mjs:40 → 明文写入敏感信息 (1 处)<br>  - source/test/m6i2-evidence-lifecycle.test.mjs:11 → 硬编码敏感信息 (1 处)<br>  - source/test/stage2-jobs.test.mjs:436 → 硬编码敏感信息 (40 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - CHANGELOG.md:734 → 读取 git 历史 (1 处)<br>  - AGENTS.md:41 → 读取 git 历史 (1 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (11 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (5 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - scripts/verify-release.mjs:1 → 修改系统目录 (1 处)<br>  - scripts/check-package.mjs:1 → 修改系统目录 (1 处)<br>  - validation/prepare-validation.mjs:1 → 修改系统目录 (1 处)<br>  - validation/check-isolation.mjs:1 → 修改系统目录 (1 处)<br>  - validation/collect-validation.mjs:1 → 修改系统目录 (1 处) |
| 6.3 | 支持沙箱运行 | 必查 | ✅ 通过 | 检测到沙箱支持声明: sandbox, 隔离, workspace |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (3 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 0 天; 提交总数: 38 |
| 7.2 | 未标记停止维护 | 必查 | ❌ 不通过 | 文档中发现弃用标记: 不再更新 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ✅ 通过 | 文档齐全: README, CHANGELOG, 配置说明, 使用示例, 安装说明 |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 0, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-sekai-simulator |
| 校验 URL | https://github.com/379385796-sys/dsh-sekai-simulator |
| 必查项通过率 | 17/33 (52%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-21 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
