# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/6qimingzl/dsh-process-voyager
- **校验时间**: 2027-01-01 05:52:23
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 16 | 10 | 7 |
| 🟡 推荐 | 14 | 7 | 7 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2026-02-08 (327 天前); 公开仓库数: 3; 粉丝数: 0 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 711; 包名: dsh-process-voyager; 描述: 在对话右侧跟进长任务。查看当前进展和需要你确认的事项，用流程图回顾关键步骤，点开操作记录查看原文。 — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - src/client/useLiveReadingGrant.ts:24 → 盗版/侵权 (1 处) |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (1): v0.1.0-beta.6; package.json version: 0.1.0-beta.6; GitHub Releases (1): v0.1.0-beta.6 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | engines: {"dsh": "^0.3.0-rc.2 \|\| 0.4.0-rc.1", "node": ">=22"} |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}, "client": {"platform": "web", "immediately": true, "inje; Cordis 配置文件: cordis.patch.yml<br>  - src/client/components/PlaybackPanel.tsx:25 → Monkey patch / prototype pollution<br>  - src/client/components/SummarySettings.tsx:274 → Monkey patch / prototype pollution<br>  - src/client/components/ProcessSidebar.tsx:1214 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ⚠️  需人工复核 | try/catch: 359 处, 函数: 5766 个, 比例: 6.2% — try/catch 覆盖比例较低 |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: src/client/hooks.ts; 发现清理逻辑: src/client/storyPreview.ts; 发现清理逻辑: src/client/useDecisionGoal.ts |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - .gitignore:5 → 读取环境变量配置 (2 处)<br>  - src/client/playbackProjection.ts:18 → 读取环境变量配置 (1 处)<br>  - src/client/playbackProjection.ts:18 → 读取 SSH 私钥 (1 处)<br>  - src/core/fileOutcome.ts:10 → 读取环境变量配置 (1 处)<br>  - src/core/publicReceiptScope.ts:282 → 读取环境变量配置 (2 处)<br>  ... 共 23 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - src/client/components/MapSingleScope.tsx:2 → 深层目录穿越 (1 处)<br>  - src/client/components/StoryMapReader.tsx:1 → 深层目录穿越 (8 处)<br>  - src/client/components/SemanticTrialOnce.tsx:2 → 深层目录穿越 (3 处)<br>  - src/client/components/ReturnBriefCard.tsx:2 → 深层目录穿越 (2 处)<br>  - src/client/components/LivePublicNote.tsx:4 → 深层目录穿越 (1 处)<br>  ... 共 41 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ✅ 通过 | 未检测到命令执行调用 |
| 3.4 | 无命令注入风险 | 必查 | ❌ 不通过 | 检测到命令注入风险:<br>  - src/core/summarizer/nodeSpecReceipt.ts:47 → exec 命令拼接 (2 处)<br>  - lib/index.js:1720 → exec 命令拼接 (2 处) |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - package-lock.json:25 → 探测到 HTTP(S) 网络请求 (34 处)<br>  - README.md:7 → 探测到 HTTP(S) 网络请求 (12 处)<br>  - package.json:9 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - icon.svg:1 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - src/client/api.ts:69 → fetch 网络请求 (1 处)<br>涉及的域名: 127.0.0.1, build.lan, example.org, github.com, huggingface.co, img.shields.io, preview.example.org, registry.npmjs.org<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ✅ 通过 | 未检测到挖矿/远控/代理等恶意网络模式 |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - src/client/globalSettingsLocale.ts:75 → 敏感凭证读取 (1 处)<br>  - src/client/mapTurnRequest.ts:3 → 敏感凭证读取 (2 处)<br>  - src/client/api.ts:7 → 敏感凭证读取 (4 处)<br>  - src/client/commandGrant.ts:50 → 敏感凭证读取 (1 处)<br>  - src/client/provenance.ts:1 → 敏感凭证读取 (6 处)<br>  ... 共 56 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - src/core/summarizer/semanticRequest.ts:107 → 修改全局配置 (1 处)<br>  - lib/index.js:12921 → 修改全局配置 (1 处) — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ❌ 不通过 | 检测到潜在混淆代码:<br>  - src/client/api.ts:48 → 连续十六进制转义 (混淆) (1 处)<br>  - src/core/summarizer/parser.ts:150 → 连续十六进制转义 (混淆) (4 处)<br>  - src/core/summarizer/requestAlias.ts:119 → 连续十六进制转义 (混淆) (2 处)<br>  - lib/index.js:10324 → 连续十六进制转义 (混淆) (6 处) |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - scripts/story-r1203-check.mjs:12 → new Function() 任意代码执行 (1 处)<br>  - scripts/story-r1130-check.mjs:12 → new Function() 任意代码执行 (1 处)<br>  - scripts/story-r1150-check.mjs:11 → new Function() 任意代码执行 (1 处)<br>  - scripts/story-r1151-check.mjs:11 → new Function() 任意代码执行 (1 处)<br>  - scripts/story-r18-check.mjs:29 → new Function() 任意代码执行 (1 处)<br>  ... 共 22 处 |
| 4.3 | npm audit 无高危漏洞 | 必查 | ✅ 通过 | npm audit: 高危 0, 严重 0, 中危 0 |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 6 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - src/client/useMapCamera.ts:45 → 定时任务 (1 处)<br>  - src/client/hooks.ts:64 → 定时任务 (3 处)<br>  - src/client/storyPreview.ts:160 → 定时任务 (2 处)<br>  - src/client/useDecisionGoal.ts:21 → 定时任务 (1 处)<br>  - src/client/useReadingDisclosure.ts:43 → 定时任务 (1 处)<br>  ... 共 46 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ✅ 通过 | 未检测到文件窃取/静默上传模式 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 总依赖数: 6. repo: 0 deps + 6 devDeps |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 51539, 注释行: 6430 (12.5%) |
| 4.9 | 具备测试覆盖 | 推荐 | ⚠️  需人工复核 | 未发现测试文件 |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ✅ 通过 | 检测到网络请求, 但 README 中有数据上传说明, 需确认 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - src/core/summarizer/textQuality.ts:194 → 硬编码敏感信息 (1 处)<br>  - lib/index.js:3226 → 硬编码敏感信息 (1 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - scripts/r113-actions-check.mjs:22 → 读取 git 历史 (5 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (26 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (9 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - src/client/components/SemanticTrialOnce.tsx:19 → 创建开机自启/系统服务 (1 处)<br>  - src/client/components/settingsStrings.ts:1148 → 创建开机自启/系统服务 (1 处) |
| 6.3 | 支持沙箱运行 | 必查 | ⚠️  需人工复核 | 未在文档/配置中检测到沙箱支持声明, 需确认 |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (7 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 1 天; 提交总数: 13 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ✅ 通过 | 文档齐全: README, CHANGELOG, 配置说明, 使用示例, 安装说明 |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 3, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-process-voyager |
| 校验 URL | https://github.com/6qimingzl/dsh-process-voyager |
| 必查项通过率 | 16/33 (48%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2027-01-01 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
