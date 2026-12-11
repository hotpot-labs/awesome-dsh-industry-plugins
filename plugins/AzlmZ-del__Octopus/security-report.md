# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/AzlmZ-del/Octopus
- **校验时间**: 2026-12-11 14:08:23
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 12 | 12 | 9 |
| 🟡 推荐 | 14 | 7 | 7 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2020-01-27 (2510 天前); 公开仓库数: 4; 粉丝数: 2 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ❌ 不通过 | 许可证: AGPL-3.0-only — GPL 强传染协议, 商用场景禁止 |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 237; 包名: dsh-octopus-gateway; 描述: Streamlined Octopus LLM aggregation & failover gateway integrated natively into  — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - src/legacy/client-prefix.js.txt:12 → 破解授权 (2 处)<br>  - src/legacy/client-prefix.js.txt:4 → 盗版/侵权 (8 处) |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (2): v1.1.0, v1.0.0; package.json version: 1.1.0; GitHub Releases (2): v1.1.0, v1.0.0 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | engines: {"node": ">=22.19.0"} |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}, "client": {"platform": "web", "immediately": true, "exte; Cordis 配置文件: cordis.patch.yml<br>  - test/balance.test.js:29 → Monkey patch / prototype pollution<br>  - web/test/channel-balance-ui.test.mjs:114 → Monkey patch / prototype pollution<br>  - web/src/components/modules/channel/FormBalance.tsx:16 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ⚠️  需人工复核 | try/catch: 314 处, 函数: 5445 个, 比例: 5.8% — try/catch 覆盖比例较低 |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: test/model-refresh.test.js; 发现清理逻辑: test/group-panel-position.test.js; 发现清理逻辑: test/group-drag-shadow.test.js |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - package.json:51 → 读取 npm 凭证 (1 处)<br>  - .gitignore:5 → 读取环境变量配置 (3 处)<br>  - reference/upstream-v0.13.13/web/vite.config.ts:21 → 读取环境变量配置 (7 处)<br>  - reference/upstream-v0.13.13/web/.gitignore:30 → 读取环境变量配置 (1 处)<br>  - reference/upstream-v0.13.13/web/src/main.tsx:34 → 读取环境变量配置 (1 处)<br>  ... 共 27 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - licenses/npm/MANIFEST.json:6 → 深层目录穿越 (1 处)<br>  - web/test/portal-container.test.mjs:33 → 深层目录穿越 (1 处)<br>  - web/test/model-discovery.test.mjs:6 → 深层目录穿越 (1 处)<br>  - web/test/model-runtime.test.mjs:27 → 深层目录穿越 (2 处)<br>  - web/test/platform-compat.test.mjs:5 → 深层目录穿越 (3 处)<br>  ... 共 12 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ✅ 通过 | 未检测到命令执行调用 |
| 3.4 | 无命令注入风险 | 必查 | ❌ 不通过 | 检测到命令注入风险:<br>  - src/legacy/client-prefix.js.txt:128 → exec 命令拼接 (18 处) |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - package.json:6 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - NOTICE.md:9 → 探测到 HTTP(S) 网络请求 (10 处)<br>  - icon.svg:1 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - LICENSE:4 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - README.md:62 → 探测到 HTTP(S) 网络请求 (4 处)<br>涉及的域名: 127.0.0.1, 198.18.0.182, 93.184.216.34, ai.google.dev, aistudio.google.com, api.deepseek.com, api.github.com, api.moonshot.cn, api.openai.com, api.shihuiapi.com (+48 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - LICENSE:288 → 挖矿相关 (1 处)<br>  - README.md:88 → 代理/隧道 (3 处)<br>  - reference/upstream-v0.13.13/LICENSE:288 → 挖矿相关 (1 处)<br>  - test/proxy-availability.test.js:60 → 代理/隧道 (6 处)<br>  - test/proxy-transport.test.js:158 → 代理/隧道 (2 处)<br>  ... 共 10 处 |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - LICENSE:328 → 敏感凭证读取 (1 处)<br>  - .gitignore:4 → 敏感凭证读取 (1 处)<br>  - reference/upstream-v0.13.13/LICENSE:328 → 敏感凭证读取 (1 处)<br>  - reference/upstream-v0.13.13/SNAPSHOT.json:127 → API Key / Token 读取 (3 处)<br>  - reference/upstream-v0.13.13/web/vite.config.ts:21 → 读取环境变量 API Key/凭证 (5 处)<br>  ... 共 146 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - test/model-sync.test.js:165 → 修改设置 (1 处) — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ❌ 不通过 | 检测到潜在混淆代码:<br>  - src/legacy/client-prefix.js.txt:26 → 连续十六进制转义 (混淆) (3 处) |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - reference/upstream-v0.13.13/web/tests/channel-presets.test.cjs:17 → node:vm 任意代码执行 (1 处)<br>  - reference/upstream-v0.13.13/web/tests/channel-multi-key.test.cjs:20 → node:vm 任意代码执行 (1 处)<br>  - web/tests/channel-presets.test.cjs:17 → node:vm 任意代码执行 (1 处)<br>  - web/tests/channel-multi-key.test.cjs:20 → node:vm 任意代码执行 (1 处) |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 1 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - reference/upstream-v0.13.13/web/vite.config.ts:45 → 文件写入 (1 处)<br>  - reference/upstream-v0.13.13/web/vite.config.ts:44 → 文件读取 (1 处)<br>  - reference/upstream-v0.13.13/web/tests/channel-presets.test.cjs:9 → 文件读取 (1 处)<br>  - reference/upstream-v0.13.13/web/tests/channel-multi-key.test.cjs:12 → 文件读取 (1 处)<br>  - reference/upstream-v0.13.13/web/src/components/app.tsx:43 → 定时任务 (1 处)<br>  ... 共 63 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - reference/upstream-v0.13.13/web/src/api/setting.ts:128 → FormData 上传 (1 处)<br>  - reference/upstream-v0.13.13/web/src/components/modules/setting/Backup.tsx:3 → 云存储上传 (2 处)<br>  - licenses/npm/lucide-react@1.38.0/LICENSE:21 → 云存储上传 (1 处)<br>  - web/test/api-direct-paths.test.mjs:107 → multipart 上传 (1 处)<br>  - web/src/api/setting.ts:131 → FormData 上传 (1 处)<br>  ... 共 12 处 — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 总依赖数: 1. repo: 1 deps + 0 devDeps |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 36828, 注释行: 1692 (4.6%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 77 个, 例如: test |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - reference/upstream-v0.13.13/web/src/api/user.ts:118 → 硬编码敏感信息 (3 处)<br>  - test/xingchi-login-browser.test.js:50 → 硬编码敏感信息 (12 处)<br>  - test/xingchi-login.test.js:22 → 硬编码敏感信息 (6 处)<br>  - test/balance-newapi-ui.test.js:11 → 硬编码敏感信息 (3 处)<br>  - test/balance-scaling-integration.test.js:28 → 硬编码敏感信息 (1 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ✅ 通过 | 未检测到明显的未授权读取模式 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (28 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (16 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - reference/upstream-v0.13.13/web/src/locales/en.json:298 → 创建开机自启/系统服务 (1 处)<br>  - web/src/locales/en.json:305 → 创建开机自启/系统服务 (1 处)<br>  - lib/xingchi-login-browser.js:18 → 修改系统目录 (6 处)<br>  - src/legacy/client-suffix.js.txt:413 → 创建开机自启/系统服务 (1 处)<br>  - src/legacy/client-prefix.js.txt:309 → 创建开机自启/系统服务 (1 处) |
| 6.3 | 支持沙箱运行 | 必查 | ⚠️  需人工复核 | 未在文档/配置中检测到沙箱支持声明, 需确认 |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (5 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 1 天; 提交总数: 34 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ⚠️  需人工复核 | 有文档但缺少: CHANGELOG |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 0, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | Octopus |
| 校验 URL | https://github.com/AzlmZ-del/Octopus |
| 必查项通过率 | 12/33 (36%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-11 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
