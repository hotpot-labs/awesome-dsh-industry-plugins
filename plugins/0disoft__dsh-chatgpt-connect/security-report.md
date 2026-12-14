# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/0disoft/dsh-chatgpt-connect
- **校验时间**: 2026-12-14 13:02:00
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 17 | 10 | 6 |
| 🟡 推荐 | 14 | 8 | 6 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2022-02-23 (1754 天前); 公开仓库数: 53; 粉丝数: 389 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 5862; 包名: @0disoft/dsh-chatgpt-connect; 描述: Connect a ChatGPT account to DeepSeek Harness with browser sign-in, model discov — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - test/probe.test.ts:63 → 盗版/侵权 (1 处)<br>  - test/maintenance.test.ts:819 → 盗版/侵权 (1 处)<br>  - src/plugin/locale-fr.ts:40 → 盗版/侵权 (1 处) |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (7): v0.32.1, v0.32.0, v0.25.0, v0.24.2, v0.24.1; package.json version: 0.32.1; GitHub Releases (4): v0.32.1, v0.25.0, v0.24.2, v0.7.0-alpha.1 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | @deepseek-ai/dsh-llm: 0.2.2-rc.5 \|\| 0.3.0-alpha.1 \|\| 0.3.0-rc.1; engines: {"node": ">=22.18", "dsh": "0.2.2-rc.5 \|\| 0.3.0-alpha.1 \|\| 0.3.0-rc.1"} |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}, "client": {"platform": "web", "inject": ["@deepseek-ai/d; Cordis/DSH 依赖: @deepseek-ai/dsh-llm; Cordis 配置文件: cordis.patch.yml<br>  - test/harness.test.ts:24 → Monkey patch / prototype pollution<br>  - src/client/usePanelActions.ts:72 → Monkey patch / prototype pollution<br>  - src/client/useConnection.ts:39 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ✅ 通过 | try/catch: 166 处, 函数: 1656 个, 比例: 10.0% |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: test/phase3.test.ts; 发现清理逻辑: test/panel.test.ts; 发现清理逻辑: test/performance.test.ts |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - .gitignore:2 → 读取环境变量配置 (1 处)<br>  - test/platform.test.ts:103 → 读取环境变量配置 (3 处)<br>  - test/account.test.ts:199 → 读取环境变量配置 (1 处)<br>  - test/locale.test.ts:42 → 读取环境变量配置 (1 处)<br>  - test/registry.test.ts:183 → 读取环境变量配置 (1 处)<br>  ... 共 24 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - src/client/Diagnostics.tsx:6 → 深层目录穿越 (1 处)<br>  - src/client/index.tsx:11 → 深层目录穿越 (1 处)<br>  - src/plugin/vault.ts:34 → 读取用户主目录 (1 处)<br>  - src/plugin/auth.ts:25 → 读取用户主目录 (1 处)<br>  - scripts/verify.mjs:97 → 读取用户主目录 (2 处)<br>  ... 共 6 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ✅ 通过 | 未检测到命令执行调用 |
| 3.4 | 无命令注入风险 | 必查 | ❌ 不通过 | 检测到命令注入风险:<br>  - test/settings.test.ts:35 → 命令字符串拼接变量 (注入风险) (1 处)<br>  - src/plugin/database.ts:36 → 命令字符串拼接变量 (注入风险) (5 处)<br>  - src/plugin/database.ts:87 → exec 命令拼接 (5 处)<br>  - scripts/usage-benchmark.mjs:10 → exec 命令拼接 (1 处) |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - PHASE0.md:23 → 探测到 HTTP(S) 网络请求 (5 处)<br>  - package-lock.json:45 → 探测到 HTTP(S) 网络请求 (88 处)<br>  - package.json:94 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - icon.svg:1 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - README.md:18 → 探测到 HTTP(S) 网络请求 (9 处)<br>涉及的域名: 127.0.0.1, admin.openai.com, api.github.com, api.openai.com, auth.openai.com, developers.openai.com, docs.github.com, docs.npmjs.com, example.com, example.invalid (+6 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ✅ 通过 | 未检测到挖矿/远控/代理等恶意网络模式 |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - PHASE0.md:7 → API Key / Token 读取 (1 处)<br>  - PHASE0.md:7 → 敏感凭证读取 (2 处)<br>  - package-lock.json:21 → 敏感凭证读取 (5 处)<br>  - package.json:34 → 敏感凭证读取 (1 处)<br>  - README.md:32 → 敏感凭证读取 (14 处)<br>  ... 共 65 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - scripts/smoke.mjs:85 → 写入配置文件 (1 处) — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ✅ 通过 | 未检测到危险 API 调用 |
| 4.3 | npm audit 无高危漏洞 | 必查 | ✅ 通过 | npm audit: 高危 0, 严重 0, 中危 0 |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 12 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - test/http.test.ts:62 → 开启监听端口 (1 处)<br>  - test/settings.test.ts:138 → 定时任务 (1 处)<br>  - src/client/Usage.tsx:60 → 定时任务 (1 处)<br>  - src/client/usePanelSync.ts:39 → 定时任务 (2 处)<br>  - src/client/Statistics.tsx:164 → 定时任务 (1 处)<br>  ... 共 18 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - README.md:174 → 云存储上传 (1 处)<br>  - src/client/ModelRows.tsx:84 → FormData 上传 (1 处)<br>  - src/client/Statistics.tsx:78 → FormData 上传 (1 处)<br>  - src/client/Presets.tsx:123 → FormData 上传 (1 处)<br>  - scripts/browser.mjs:460 → 云存储上传 (4 处)<br>  ... 共 6 处 — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 总依赖数: 12. repo: 3 deps + 9 devDeps |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 22181, 注释行: 150 (0.7%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 28 个, 例如: test |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - test/account.test.ts:72 → 硬编码敏感信息 (8 处)<br>  - test/registry.test.ts:157 → 硬编码敏感信息 (4 处)<br>  - test/maintenance.test.ts:87 → 硬编码敏感信息 (3 处)<br>  - src/inspect.ts:114 → 硬编码敏感信息 (1 处)<br>  - src/client/useLanguage.ts:35 → 明文写入敏感信息 (1 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - docs/release.md:20 → 读取 git 历史 (2 处)<br>  - .github/workflows/compatibility.yml:106 → 读取 git 历史 (1 处)<br>  - .github/workflows/release.yml:36 → 读取 git 历史 (7 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (19 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (2 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ❌ 不通过 |   - .github/workflows/watch.yml:50 → 要求 root/sudo 权限<br>  - .github/workflows/compatibility.yml:86 → 要求 root/sudo 权限 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - src/plugin/browser.ts:28 → 修改系统目录 (3 处)<br>  - src/plugin/cli.ts:1 → 修改系统目录 (1 处)<br>  - docs/phase6.md:22 → 创建开机自启/系统服务 (1 处)<br>  - docs/performance-0.9.md:3 → 创建开机自启/系统服务 (1 处)<br>  - scripts/ci-linux.sh:1 → 修改系统目录 (1 处)<br>  ... 共 6 处 |
| 6.3 | 支持沙箱运行 | 必查 | ✅ 通过 | 检测到沙箱支持声明: workspace |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (1 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 0 天; 提交总数: 111 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ✅ 通过 | 文档齐全: README, CHANGELOG, 配置说明, 使用示例, 安装说明 |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 1, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-chatgpt-connect |
| 校验 URL | https://github.com/0disoft/dsh-chatgpt-connect |
| 必查项通过率 | 17/33 (52%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-14 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
