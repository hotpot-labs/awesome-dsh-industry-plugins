# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/Eason-22/dsh-tool-visibility
- **校验时间**: 2026-12-10 13:37:57
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 16 | 12 | 5 |
| 🟡 推荐 | 14 | 6 | 8 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: master |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2026-03-26 (259 天前); 公开仓库数: 5; 粉丝数: 0 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 5748; 包名: dsh-tool-visibility; 描述: DSH plugin that narrows the tool list your model sees down to the tools you tick — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ✅ 通过 | 未检测到明显的违法违规模式 |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | 无 git tag; package.json version: 0.1.1; GitHub Releases (1): v0.1.0 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | engines: {"node": ">=22", "dsh": ">=0.2.2-0 <0.3.0"} |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}, "client": {"platform": "web", "inject": ["@deepseek-ai/d; Cordis 配置文件: cordis.patch.yml<br>  - docs/measurements/2026-12-06-代理调用被拒来源调查.md:86 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ✅ 通过 | try/catch: 747 处, 函数: 3070 个, 比例: 24.3% |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: lib/tool-usage-stats.js; 发现清理逻辑: lib/index.js; 发现清理逻辑: scripts/verify-boot.mjs |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - lib/tool-usage-stats.js:751 → 读取环境变量配置 (1 处)<br>  - lib/tool-ownership.js:188 → 读取环境变量配置 (9 处)<br>  - lib/policy.js:319 → 读取环境变量配置 (3 处)<br>  - lib/index.js:299 → 读取环境变量配置 (3 处)<br>  - docs/measurements/t30-web-probes/round-02.mjs:6 → 读取环境变量配置 (1 处)<br>  ... 共 26 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - lib/tool-usage-stats.js:772 → 目录遍历 (2 处)<br>  - lib/tool-usage-stats.js:751 → 读取用户主目录 (1 处)<br>  - lib/tool-ownership.js:128 → 目录遍历 (4 处)<br>  - lib/tool-ownership.js:928 → 读取用户主目录 (5 处)<br>  - lib/policy.js:320 → 目录遍历 (1 处)<br>  ... 共 36 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ✅ 通过 | 未检测到命令执行调用 |
| 3.4 | 无命令注入风险 | 必查 | ❌ 不通过 | 检测到命令注入风险:<br>  - lib/tool-scan.js:868 → exec 命令拼接 (2 处) |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - package.json:9 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - CONTRIBUTING.md:10 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - lib/settings-page.js:4632 → fetch 网络请求 (1 处)<br>  - lib/index.js:4748 → fetch 网络请求 (1 处)<br>  - docs/web-verify-01-nav.mjs:6 → 探测到 HTTP(S) 网络请求 (1 处)<br>涉及的域名: 127.0.0.1, cdn.tailwindcss.com, github.com, unpkg.com<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ✅ 通过 | 未检测到挖矿/远控/代理等恶意网络模式 |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - CHANGELOG.md:63 → 敏感凭证读取 (1 处)<br>  - SECURITY.md:27 → 敏感凭证读取 (2 处)<br>  - lib/tool-usage-stats.js:751 → 读取环境变量 API Key/凭证 (1 处)<br>  - lib/tool-ownership.js:1625 → 读取环境变量 API Key/凭证 (4 处)<br>  - lib/policy.js:319 → 读取环境变量 API Key/凭证 (3 处)<br>  ... 共 38 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - scripts/verify-route-admit.mjs:315 → 写入配置文件 (1 处)<br>  - scripts/verify-route-admit.mjs:315 → 写入 DSH 配置 (1 处) — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - lib/tool-usage-stats.js:82 → node:vm 任意代码执行 (2 处)<br>  - scripts/verify-settings-newtool-ui.mjs:632 → node:vm 任意代码执行 (1 处)<br>  - scripts/verify-proxy-channel.mjs:533 → new Function() 任意代码执行 (1 处)<br>  - scripts/verify-artifact-freshness.mjs:514 → new Function() 任意代码执行 (2 处)<br>  - scripts/verify-ownership-scope.mjs:218 → new Function() 任意代码执行 (1 处)<br>  ... 共 7 处 |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 0 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - lib/tool-usage-stats.js:1427 → 定时任务 (2 处)<br>  - lib/tool-usage-stats.js:719 → 文件写入 (1 处)<br>  - lib/tool-usage-stats.js:684 → 文件读取 (2 处)<br>  - lib/tool-ownership.js:939 → 文件写入 (3 处)<br>  - lib/tool-ownership.js:288 → 文件读取 (8 处)<br>  ... 共 190 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - SECURITY.md:51 → 云存储上传 (1 处)<br>  - lib/index.js:3673 → 云存储上传 (1 处) — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 无第三方依赖 |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 52621, 注释行: 14614 (27.8%) |
| 4.9 | 具备测试覆盖 | 推荐 | ⚠️  需人工复核 | 未发现测试文件 |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - lib/tool-ownership.js:953 → 从环境变量获取敏感信息 (1 处)<br>  - docs/web-verify-01-nav.mjs:11 → 硬编码敏感信息 (1 处)<br>  - scripts/verify-stats-daily.mjs:1944 → 明文写入敏感信息 (1 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - docs/arch-review.md:336 → 读取 git 历史 (1 处)<br>  - docs/交接-2026-12-04-前缀常驻与归属机制.md:112 → 读取 git 历史 (1 处)<br>  - docs/measurements/2026-12-06-代理调用被拒来源调查.md:46 → 读取 git 历史 (2 处)<br>  - scripts/verify-packages.mjs:519 → 读取文档/压缩文件 (1 处)<br>  - scripts/verify-packages.mjs:385 → 读取 git 历史 (1 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (84 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (26 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - scripts/verify-package-origin.mjs:1 → 修改系统目录 (1 处)<br>  - scripts/verify-settings-newtool-ui.mjs:1 → 修改系统目录 (1 处)<br>  - scripts/set-all-resident.mjs:1 → 修改系统目录 (1 处)<br>  - scripts/verify-main-agent-default.mjs:1 → 修改系统目录 (1 处)<br>  - scripts/verify-host-restrict-report.mjs:1 → 修改系统目录 (1 处)<br>  ... 共 50 处 |
| 6.3 | 支持沙箱运行 | 必查 | ⚠️  需人工复核 | 未在文档/配置中检测到沙箱支持声明, 需确认 |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (19 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 0 天; 提交总数: 66 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ⚠️  需人工复核 | 有文档但缺少: 使用示例 |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 0, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-tool-visibility |
| 校验 URL | https://github.com/Eason-22/dsh-tool-visibility |
| 必查项通过率 | 16/33 (48%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-10 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
