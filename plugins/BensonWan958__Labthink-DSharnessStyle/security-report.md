# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/BensonWan958/Labthink-DSharnessStyle
- **校验时间**: 2026-12-12 14:02:40
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 14 | 12 | 7 |
| 🟡 推荐 | 14 | 6 | 8 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2023-02-13 (1398 天前); 公开仓库数: 15; 粉丝数: 3 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 190; 包名: labthink-dsharnessstyle; 描述: Labthink theme for DeepSeek Harness (dsh) web GUI — visual & interaction overhau — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - packages/host/src/prices.ts:5 → 非法爬取 (1 处) |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | 无 git tag; package.json version: 0.22.9; GitHub Releases (1): v0.22.9 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | @deepseek-ai/dsh-client-ui-primitives: >=0.2.2-rc.3 |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"engines": {"dsh": ">=0.2.2-rc.3"}, "bundle": {"patch": "./cordis.patch.yml"}, "client": {"inject":; Cordis/DSH 依赖: @deepseek-ai/dsh-client-ui-primitives; Cordis 配置文件: cordis.patch.yml<br>  - packages/client/src/shared/custom-brand.ts:148 → Monkey patch / prototype pollution<br>  - packages/client/src/shared/branding-presets.ts:38 → Monkey patch / prototype pollution<br>  - packages/client/src/shared/palette-scheme.ts:53 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ⚠️  需人工复核 | try/catch: 451 处, 函数: 12657 个, 比例: 3.6% — try/catch 覆盖比例较低 |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: packages/client/src/entry.ts; 发现清理逻辑: packages/client/src/external-effort-card.ts; 发现清理逻辑: packages/client/src/shared/host-tooltip.ts |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - packages/client/src/shared/identity.ts:18 → 读取浏览器 Cookie/本地存储 (1 处)<br>  - packages/client/src/shared/visual-owner.ts:12 → 读取浏览器 Cookie/本地存储 (1 处)<br>  - packages/client/src/features/date-groups/date-groups.ts:93 → 读取浏览器 Cookie/本地存储 (3 处)<br>  - packages/client/src/features/session-panel/session-panel.ts:34 → 读取环境变量配置 (1 处)<br>  - packages/contracts/src/table.ts:176 → 读取浏览器 Cookie/本地存储 (2 处)<br>  ... 共 27 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - vitest.config.mjs:23 → 目录遍历 (1 处)<br>  - packages/assets/assets.mjs:58 → 目录遍历 (4 处)<br>  - packages/client/src/shared/identity.ts:17 → 读取用户主目录 (1 处)<br>  - packages/client/src/features/composer/responsive.ts:2 → 深层目录穿越 (1 处)<br>  - packages/client/src/features/composer/composer.ts:1 → 深层目录穿越 (4 处)<br>  ... 共 508 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ✅ 通过 | 未检测到命令执行调用 |
| 3.4 | 无命令注入风险 | 必查 | ❌ 不通过 | 检测到命令注入风险:<br>  - packages/testing/dsh-web.mjs:91 → 开启 shell 模式 (注入风险) (2 处)<br>  - scripts/shared/run.mjs:10 → 开启 shell 模式 (注入风险) (1 处) |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - package-lock.json:54 → 探测到 HTTP(S) 网络请求 (214 处)<br>  - package.json:87 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - AGENTS.md:43 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - README.md:9 → 探测到 HTTP(S) 网络请求 (17 处)<br>  - README.en.md:9 → 探测到 HTTP(S) 网络请求 (22 处)<br>涉及的域名: 127.0.0.1, above.dev, aihubmix.com, api-docs.deepseek.com, api.github.com, api.star-history.com, api.zabio.ai, ark.volcengine.com, attacker.example, cdn.example.invalid (+46 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - packages/client/src/features/composer-markdown/LICENSE-dompurify:150 → 挖矿相关 (1 处)<br>  - packages/host/data/prices.json:1607 → 挖矿相关 (1 处)<br>  - docs/THIRD_PARTY_NOTICES.md:302 → 挖矿相关 (1 处) |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - packages/client/src/shared/custom-brand.ts:218 → 敏感凭证读取 (1 处)<br>  - packages/client/src/shared/model-labels.ts:3 → API Key / Token 读取 (1 处)<br>  - packages/client/src/shared/account-balance.ts:32 → 敏感凭证读取 (1 处)<br>  - packages/client/src/features/message-actions/revision-history.ts:18 → 敏感凭证读取 (1 处)<br>  - packages/client/src/features/message-actions/rewind-client.ts:14 → 敏感凭证读取 (1 处)<br>  ... 共 38 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ✅ 通过 | 未检测到明显的全局配置修改模式 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - packages/testing/lane.mjs:122 → new Function() 任意代码执行 (3 处)<br>  - packages/testing/specs/fixtures/settings-tree.mjs:28 → new Function() 任意代码执行 (1 处)<br>  - scripts/shared/ts-module.mjs:18 → node:vm 任意代码执行 (1 处)<br>  - scripts/shared/read-manifests.mjs:49 → node:vm 任意代码执行 (1 处) |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 26 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - vitest.config.mjs:26 → 文件写入 (1 处)<br>  - vitest.config.mjs:20 → 文件读取 (2 处)<br>  - packages/assets/assets.mjs:234 → 文件写入 (2 处)<br>  - packages/assets/assets.mjs:200 → 文件读取 (2 处)<br>  - packages/client/src/shared/popover.ts:334 → 定时任务 (2 处)<br>  ... 共 194 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - packages/client/src/shared/custom-brand.ts:129 → 云存储上传 (2 处)<br>  - packages/client/src/shared/settings-glyphs.ts:16 → 云存储上传 (1 处)<br>  - packages/client/src/features/settings/settings-brand-lockup.ts:7 → 云存储上传 (8 处)<br>  - packages/client/src/features/settings/brand-art.ts:60 → 云存储上传 (1 处)<br>  - packages/client/src/features/settings/settings.copy.json:40 → 云存储上传 (2 处)<br>  ... 共 23 处 — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ⚠️  需人工复核 | 总依赖数: 24. repo: 0 deps + 24 devDeps — 依赖较多, 需人工审查 |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 140847, 注释行: 28545 (20.3%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 145 个, 例如: preset-controls.spec.ts |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - vitest.config.mjs:26 → 明文写入敏感信息 (1 处)<br>  - packages/client/src/shared/identity.ts:32 → 明文写入敏感信息 (1 处)<br>  - packages/client/src/features/chat-follow/stream-slide.ts:13 → 硬编码敏感信息 (1 处)<br>  - packages/client/src/features/effort/matrix.ts:13 → 硬编码敏感信息 (2 处)<br>  - packages/client/src/features/model/rows.ts:53 → 明文写入敏感信息 (1 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - packages/testing/smoke/host-half-rewind.mjs:125 → 读取文档/压缩文件 (10 处)<br>  - packages/testing/smoke/host-half-usage.mjs:257 → 遍历用户目录 (1 处)<br>  - scripts/dev/work/store.mjs:16 → 读取文档/压缩文件 (1 处)<br>  - .github/workflows/data.yml:39 → 读取 git 历史 (1 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (55 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (20 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - packages/client/src/features/sodium/LICENSE:93 → 创建开机自启/系统服务 (1 处)<br>  - packages/host/data/peakrate-catalog.json:1999 → 创建开机自启/系统服务 (2 处)<br>  - packages/host/src/sound.ts:15 → 修改系统目录 (2 处)<br>  - packages/host/src/routes.ts:406 → 创建开机自启/系统服务 (1 处)<br>  - packages/testing/host-snapshot.mjs:1 → 修改系统目录 (1 处)<br>  ... 共 68 处 |
| 6.3 | 支持沙箱运行 | 必查 | ⚠️  需人工复核 | 未在文档/配置中检测到沙箱支持声明, 需确认 |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (4 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 0 天; 提交总数: 9 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ⚠️  需人工复核 | 有文档但缺少: CHANGELOG |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 0, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | Labthink-DSharnessStyle |
| 校验 URL | https://github.com/BensonWan958/Labthink-DSharnessStyle |
| 必查项通过率 | 14/33 (42%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-12 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
