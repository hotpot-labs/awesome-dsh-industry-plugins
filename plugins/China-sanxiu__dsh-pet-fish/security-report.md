# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/China-sanxiu/dsh-pet-fish
- **校验时间**: 2026-12-27 04:56:33
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 14 | 13 | 6 |
| 🟡 推荐 | 14 | 6 | 8 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ⚠️  需人工复核 | 账号注册: 2026-12-12 (14 天前); 公开仓库数: 2; 粉丝数: 0; ⚠️ 账号注册不足 30 天 (14 天) |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 373; 包名: dsh-pet-fish; 描述: 大肥鱼桌宠（本地维护版，fork 自 dsh-pet 0.4.9）：吃白饭的蓝色大肥鱼，赖在 DeepSeek Harness 里不走了。本 fork 把原先手 — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - lib/chat-panel.js:3997 → 破解授权 (1 处)<br>  - lib/chat-panel.js:1774 → 盗版/侵权 (22 处) |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ⚠️  需人工复核 | 无 git tag; package.json version: 0.5.1; 有版本号但无 git tag / release |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | @deepseek-ai/cordis: ^4.0.4; @deepseek-ai/dsh-agent-default-model: ^0.3.0-rc.4; @deepseek-ai/dsh-client-connection: ^0.3.0-rc.4; @deepseek-ai/dsh-client-ui-primitives: ^0.3.0-rc.4; @deepseek-ai/dsh-client-ui-slots: ^0.3.0-rc.4 |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}, "compatibility": {"dshReleases": {"0.2.2-alpha.2": "comp; Cordis/DSH 依赖: @deepseek-ai/cordis, @deepseek-ai/dsh-agent-default-model, @deepseek-ai/dsh-client-connection, @deepseek-ai/dsh-client-ui-primitives, @deepseek-ai/dsh-client-ui-slots; Cordis 配置文件: cordis.patch.yml<br>  - src/app/router.ts:150 → Monkey patch / prototype pollution<br>  - src/standalone/server/listener.ts:149 → Monkey patch / prototype pollution<br>  - src/client/chat/effects.ts:55 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ✅ 通过 | try/catch: 1313 处, 函数: 11926 个, 比例: 11.0% |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: src/shared/hear.ts; 发现清理逻辑: src/shared/todo/due-picker.ts; 发现清理逻辑: src/shared/todo/panel.ts |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - .gitignore:26 → 读取 npm 凭证 (1 处)<br>  - tools/verify-vs-production.mjs:24 → 读取环境变量配置 (1 处)<br>  - assets/webm/放风筝.webm:2832 → 读取环境变量配置 (1 处)<br>  - scripts/ensure-electron.mjs:18 → 读取环境变量配置 (5 处)<br>  - scripts/dist.mjs:37 → 读取环境变量配置 (8 处)<br>  ... 共 80 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - scripts/check-import-cycles.mjs:22 → 目录遍历 (1 处)<br>  - scripts/dist.mjs:37 → 读取用户主目录 (1 处)<br>  - scripts/start-app.mjs:28 → 读取用户主目录 (1 处)<br>  - src/shared/balance.test.ts:223 → 深层目录穿越 (4 处)<br>  - src/shared/pickers.test.ts:209 → 深层目录穿越 (3 处)<br>  ... 共 160 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ✅ 通过 | 未检测到命令执行调用 |
| 3.4 | 无命令注入风险 | 必查 | ❌ 不通过 | 检测到命令注入风险:<br>  - scripts/prepare.js:23 → 开启 shell 模式 (注入风险) (3 处) |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - NOTICE.md:11 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - package.json:5 → 探测到 HTTP(S) 网络请求 (4 处)<br>  - README.md:3 → 探测到 HTTP(S) 网络请求 (4 处)<br>  - ASSETS-NOTICE.md:6 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - scripts/ensure-electron.mjs:20 → 探测到 HTTP(S) 网络请求 (1 处)<br>涉及的域名: 127.0.0.1, 192.0.2.10, 192.168.1.100, api.anthropic.com, api.commandcode.ai, api.deepseek.com, api.example.com, api.example.test, api.open-meteo.com, cdn.example (+26 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - assets/webm/睡觉-循环.webm:996 → DDoS 攻击 (1 处) |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - package.json:131 → 敏感凭证读取 (1 处)<br>  - pnpm-workspace.yaml:18 → 敏感凭证读取 (1 处)<br>  - tsdown.config.mjs:74 → 敏感凭证读取 (8 处)<br>  - pnpm-lock.yaml:38 → 敏感凭证读取 (6 处)<br>  - tools/verify-vs-production.mjs:24 → 读取环境变量 API Key/凭证 (1 处)<br>  ... 共 140 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - src/standalone/ai-storage.ts:118 → 写入配置文件 (1 处)<br>  - src/host/chat-memory.test.ts:65 → 写入配置文件 (1 处)<br>  - src/host/desktop-invisible.test.ts:42 → 写入配置文件 (2 处)<br>  - src/host/desktop-pets.test.ts:45 → 写入配置文件 (2 处)<br>  - src/host/config.test.ts:203 → 写入配置文件 (2 处)<br>  ... 共 9 处 — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ✅ 通过 | 未检测到危险 API 调用 |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 22 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - tools/verify-vs-production.mjs:72 → 进程控制 (2 处)<br>  - assets/webm/吃早餐.webm:1893 → 临时文件操作 (1 处)<br>  - assets/memes/就一碗.png:472 → 临时文件操作 (1 处)<br>  - scripts/ensure-electron.mjs:58 → 进程控制 (1 处)<br>  - scripts/check-import-cycles.mjs:36 → 文件读取 (1 处)<br>  ... 共 116 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - pnpm-lock.yaml:854 → 云服务 SDK (可能用于隐蔽上传) (2 处)<br>  - src/standalone/settings-page.ts:34 → 云存储上传 (1 处)<br>  - src/standalone/settings-page/script/avatar.test.ts:11 → 云存储上传 (10 处)<br>  - src/standalone/settings-page/script/avatar.ts:13 → 云存储上传 (6 处)<br>  - src/client/settings.ts:35 → 云存储上传 (6 处)<br>  ... 共 27 处 — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 总依赖数: 12. repo: 6 deps + 6 devDeps |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 126073, 注释行: 21588 (17.1%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 227 个, 例如: avatar.test.ts |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - src/standalone/context-ai.test.ts:28 → 硬编码敏感信息 (1 处)<br>  - src/standalone/runtime-state.test.ts:14 → 硬编码敏感信息 (2 处)<br>  - src/standalone/request-security.test.ts:110 → 硬编码敏感信息 (2 处)<br>  - src/standalone/ai-storage.test.ts:42 → 明文写入敏感信息 (1 处)<br>  - src/standalone/ai-storage.test.ts:64 → 硬编码敏感信息 (1 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - src/host/tool-detail.test.ts:118 → 读取 git 历史 (1 处)<br>  - src/host/tool-detail/detail.ts:44 → 读取 git 历史 (1 处)<br>  - src/host/tool-detail/copy.ts:138 → 读取 git 历史 (2 处)<br>  - lib/standalone.js:7632 → 读取 git 历史 (3 处)<br>  - lib/index.js:7624 → 读取 git 历史 (3 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (104 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (16 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - tools/verify-vs-production.mjs:1 → 修改系统目录 (1 处)<br>  - scripts/ensure-electron.mjs:1 → 修改系统目录 (1 处)<br>  - scripts/dist.mjs:1 → 修改系统目录 (1 处)<br>  - scripts/prepare.js:1 → 修改系统目录 (1 处)<br>  - scripts/start-app.mjs:1 → 修改系统目录 (1 处)<br>  ... 共 18 处 |
| 6.3 | 支持沙箱运行 | 必查 | ⚠️  需人工复核 | 未在文档/配置中检测到沙箱支持声明, 需确认 |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (5 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 2 天; 提交总数: 12 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ⚠️  需人工复核 | 有文档但缺少: CHANGELOG |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 0, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-pet-fish |
| 校验 URL | https://github.com/China-sanxiu/dsh-pet-fish |
| 必查项通过率 | 14/33 (42%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-27 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
