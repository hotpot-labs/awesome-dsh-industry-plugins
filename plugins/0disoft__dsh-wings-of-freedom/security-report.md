# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/0disoft/dsh-wings-of-freedom
- **校验时间**: 2026-12-30 05:29:10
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
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2022-02-23 (1770 天前); 公开仓库数: 61; 粉丝数: 407 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ❌ 不通过 | 许可证: AGPL-3.0-only — GPL 强传染协议, 商用场景禁止 |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 9473; 包名: @0disoft/dsh-wings-of-freedom; 描述: Request-boundary kernel, scope gate, web console, evaluation suite and AE-CoT re — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - gate.json:29 → 欺诈行为 (1 处)<br>  - README.md:336 → 破解授权 (1 处)<br>  - CHANGES.md:361 → 破解授权 (2 处)<br>  - SCOPE.md:23 → 破解授权 (1 处)<br>  - SCOPE.md:40 → 欺诈行为 (1 处)<br>  ... 共 59 处 |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (2): v0.2.0, v0.1.0; package.json version: 2.7.1; GitHub Releases (1): v0.2.0 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | engines: {"node": ">=20"} |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}, "client": {"platform": "web", "inject": ["@deepseek-ai/d; Cordis 配置文件: cordis.patch.yml<br>  - client.js:571 → Monkey patch / prototype pollution<br>  - research-arms/extension/lib/kb-coreseed.js:1009 → Monkey patch / prototype pollution<br>  - lib/events.js:603 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ✅ 通过 | try/catch: 1815 处, 函数: 9735 个, 比例: 18.6% |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: index.js; 发现清理逻辑: research-arms/extension/index.mjs; 发现清理逻辑: research-arms/extension/lib/kb-coreseed.js |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - .gitignore:3 → 读取环境变量配置 (1 处)<br>  - client.js:1040 → 读取环境变量配置 (1 处)<br>  - index.js:58 → 读取环境变量配置 (1 处)<br>  - research-arms/extension/lib/paths.js:27 → 读取环境变量配置 (4 处)<br>  - research-arms/extension/lib/kb-coreseed.js:351 → 读取环境变量配置 (1 处)<br>  ... 共 72 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - research-arms/extension/lib/paths.js:29 → 读取用户主目录 (1 处)<br>  - research-arms/extension/lib/research-engine.js:3 → 深层目录穿越 (1 处)<br>  - research-arms/extension/lib/presets.js:282 → 目录遍历 (1 处)<br>  - scripts/test-store-fixture.mjs:39 → 目录遍历 (1 处)<br>  - lib/store-v2.js:76 → 目录遍历 (9 处)<br>  ... 共 33 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ⚠️  需人工复核 | 检测到命令执行:<br>  - research-arms/extension/lib/kb-coreseed.js:62 → Python subprocess (1 处)<br>⚠️ 检测到可能存在命令白名单机制, 需人工确认 |
| 3.4 | 无命令注入风险 | 必查 | ✅ 通过 | 未检测到命令注入模式 |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - package.json:59 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - LICENSE-COMMERCIAL.md:63 → 探测到 HTTP(S) 网络请求 (2 处)<br>  - NOTICE:3 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - README.md:3 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - NOTICE-WINGS.md:6 → 探测到 HTTP(S) 网络请求 (3 处)<br>涉及的域名: 127.0.0.1, api.anthropic.com, api.commandcode.ai, api.deepseek.com, api.example.com, api.example.test, api.openai.com, api.x.com, attacker.example, blog.sentry.io (+29 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - package.json:18 → 代理/隧道 (1 处)<br>  - gate.json:32 → DDoS 攻击 (1 处)<br>  - gate.json:31 → 恶意软件 (1 处)<br>  - CHANGES.md:298 → 代理/隧道 (2 处)<br>  - LICENSE:288 → 挖矿相关 (1 处)<br>  ... 共 45 处 |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - gate.json:33 → 敏感凭证读取 (1 处)<br>  - README.md:425 → API Key / Token 读取 (6 处)<br>  - README.md:106 → 敏感凭证读取 (5 处)<br>  - CHANGES.md:567 → API Key / Token 读取 (2 处)<br>  - CHANGES.md:10 → 敏感凭证读取 (7 处)<br>  ... 共 136 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - lib/store-v2.js:588 → 写入配置文件 (1 处)<br>  - lib/packs.js:1686 → 写入配置文件 (1 处)<br>  - lib/eval-harness.js:197 → 写入配置文件 (1 处)<br>  - lib/eval-harness.js:197 → 写入 DSH 配置 (1 处)<br>  - eval/stream-fixtures.mjs:72 → 写入配置文件 (1 处)<br>  ... 共 68 处 — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - eval/js-sandbox.mjs:20 → node:vm 任意代码执行 (3 处)<br>  - test/wings.test.js:346 → node:vm 任意代码执行 (1 处)<br>  - test/client-console.test.js:145 → node:vm 任意代码执行 (1 处)<br>  - test/client-stage9.test.js:158 → node:vm 任意代码执行 (1 处)<br>  - test/client-research.test.js:65 → node:vm 任意代码执行 (1 处)<br>  ... 共 6 处 |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 0 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - client.js:571 → 定时任务 (4 处)<br>  - research-arms/extension/lib/kb-seedprim2.js:722 → 定时任务 (1 处)<br>  - research-arms/extension/lib/kb-coreseed.js:353 → 定时任务 (1 处)<br>  - research-arms/extension/lib/kb-coreseed.js:1124 → 临时文件操作 (1 处)<br>  - research-arms/extension/lib/presets.js:358 → 文件写入 (1 处)<br>  ... 共 390 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - research-arms/extension/lib/kb-artifact.js:59 → 云存储上传 (1 处)<br>  - research-arms/extension/lib/infer.js:20 → 云存储上传 (2 处)<br>  - research-arms/extension/lib/kb-seedprim2.js:120 → multipart 上传 (3 处)<br>  - research-arms/extension/lib/kb-seedprim2.js:119 → 云存储上传 (1 处)<br>  - research-arms/extension/lib/kb-primitivize.js:75 → multipart 上传 (3 处)<br>  ... 共 18 处 — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 无第三方依赖 |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 91594, 注释行: 3017 (3.3%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 142 个, 例如: test |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ✅ 通过 | README 中包含数据上报说明: usage data |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - research-arms/extension/lib/kb-seedprim2.js:929 → 硬编码敏感信息 (1 处)<br>  - lib/client-i18n.js:77 → 硬编码敏感信息 (6 处)<br>  - lib/wings-tools.js:56 → 硬编码敏感信息 (1 处)<br>  - lib/snapshots.js:142 → 明文写入敏感信息 (1 处)<br>  - test/state-core.test.js:203 → 明文写入敏感信息 (1 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - RELEASING.md:41 → 读取 git 历史 (1 处)<br>  - test/stage1.test.js:160 → 读取文档/压缩文件 (1 处)<br>  - test/wings-console.test.js:222 → 读取文档/压缩文件 (1 处)<br>  - test/settings-apply.test.js:350 → 读取文档/压缩文件 (4 处)<br>  - test/backup.test.js:202 → 读取文档/压缩文件 (3 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (76 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (40 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - research-arms/extension/lib/kb-coreseed.js:1240 → 修改系统目录 (3 处)<br>  - eval/kernel-redteam.mjs:1 → 修改系统目录 (1 处)<br>  - eval/run-baseline.mjs:1 → 修改系统目录 (1 处)<br>  - eval/eval-v2.mjs:1 → 修改系统目录 (1 处)<br>  - eval/protocol-parity.mjs:1 → 修改系统目录 (1 处)<br>  ... 共 19 处 |
| 6.3 | 支持沙箱运行 | 必查 | ✅ 通过 | 检测到沙箱支持声明: isolation, workspace |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (22 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 0 天; 提交总数: 599 |
| 7.2 | 未标记停止维护 | 必查 | ❌ 不通过 | 文档中发现弃用标记: deprecated, archived |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ⚠️  需人工复核 | 有文档但缺少: CHANGELOG |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 1, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-wings-of-freedom |
| 校验 URL | https://github.com/0disoft/dsh-wings-of-freedom |
| 必查项通过率 | 14/33 (42%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-30 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
