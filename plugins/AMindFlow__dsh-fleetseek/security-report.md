# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/AMindFlow/dsh-fleetseek
- **校验时间**: 2026-11-29 06:17:45
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 18 | 9 | 6 |
| 🟡 推荐 | 14 | 7 | 7 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ⚠️  需人工复核 | 账号注册: 2026-11-06 (22 天前); 公开仓库数: 5; 粉丝数: 0; ⚠️ 账号注册不足 30 天 (22 天) |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 252; 包名: dsh-fleetseek; 描述: 千帆 FleetSeek · DSH 多供应商网页搜索插件（按保存顺序逐个尝试，失败自动降级） — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ✅ 通过 | 未检测到明显的违法违规模式 |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (7): v0.3.0, v0.2.0, v0.1.4, v0.1.3, v0.1.2; package.json version: 0.3.0; GitHub Releases (2): v0.1.1, v0.1.0 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | @deepseek-ai/dsh-credentials: 0.2.2-rc.5; @deepseek-ai/dsh-launch-environment: 0.2.2-rc.5; @deepseek-ai/dsh-llm-deepseek: 0.2.2-rc.5; @deepseek-ai/dsh-web-fetch-http: 0.0.1-rc.5; @deepseek-ai/dsh-web-search-deepseek: 0.2.2-rc.5 |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./src/cordis.patch.yml"}, "client": {"platform": "web", "immediately": true, "; Cordis/DSH 依赖: @deepseek-ai/dsh-credentials, @deepseek-ai/dsh-launch-environment, @deepseek-ai/dsh-llm-deepseek, @deepseek-ai/dsh-web-fetch-http, @deepseek-ai/dsh-web-search-deepseek<br>  - test/bing-align.test.js:73 → Monkey patch / prototype pollution<br>  - test/bing-parse.test.js:93 → Monkey patch / prototype pollution<br>  - test/pac-sandbox.test.js:1086 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ✅ 通过 | try/catch: 590 处, 函数: 4987 个, 比例: 11.8% |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: test/ft-oracle-mapping.test.js; 发现清理逻辑: test/ft-oracle-provider.test.js; 发现清理逻辑: test/ft-oracle-chain.test.js |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - .gitignore:2 → 读取环境变量配置 (2 处)<br>  - test/deepseek-request.test.js:66 → 读取环境变量配置 (4 处)<br>  - test/pac-sandbox.test.js:1764 → 读取环境变量配置 (1 处)<br>  - test/exa-request.test.js:52 → 读取环境变量配置 (4 处)<br>  - test/config-contract.test.js:215 → 读取环境变量配置 (12 处)<br>  ... 共 20 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - test/helpers/settings-panel-v02.js:147 → 深层目录穿越 (1 处)<br>  - test/helpers/impl.js:11 → 深层目录穿越 (1 处)<br>  - test/helpers/pool-oracle-kit.js:10 → 深层目录穿越 (1 处)<br>  - docs/user/getting-started.md:14 → 深层目录穿越 (1 处)<br>  - docs/user/upgrade.md:5 → 深层目录穿越 (1 处)<br>  ... 共 24 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ✅ 通过 | 未检测到命令执行调用 |
| 3.4 | 无命令注入风险 | 必查 | ❌ 不通过 | 检测到命令注入风险:<br>  - src/transport.js:673 → 命令字符串拼接变量 (注入风险) (1 处)<br>  - scripts/oracle-style-50.mjs:999 → 命令字符串拼接变量 (注入风险) (21 处) |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - INSTALL.md:17 → 探测到 HTTP(S) 网络请求 (4 处)<br>  - package.json:10 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - README.md:13 → 探测到 HTTP(S) 网络请求 (4 处)<br>  - test/tavily-pending.test.js:46 → fetch 网络请求 (5 处)<br>  - test/ft-oracle-mapping.test.js:16 → 探测到 HTTP(S) 网络请求 (3 处)<br>涉及的域名: 0, 0.0.0.0, 0.255.255.255, 012.0.0.1, 0177.0.0.1, 017700000001, 0300.0250.0.1, 0x7f.0x0.0x0.0x1, 0x7f000001, 0xac100001 (+181 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - test/proxy-outbound.test.js:366 → 代理/隧道 (8 处)<br>  - src/settings/panel.js:15 → 代理/隧道 (3 处)<br>  - docs/user/evidence/proxy-retest-v0.1.log:8 → 代理/隧道 (1 处)<br>  - docs/user/evidence/proxy-retest-v0.1.mjs:14 → 代理/隧道 (4 处) |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - package.json:35 → 敏感凭证读取 (1 处)<br>  - README.md:37 → API Key / Token 读取 (1 处)<br>  - README.md:24 → 敏感凭证读取 (1 处)<br>  - .gitignore:4 → 敏感凭证读取 (1 处)<br>  - test/tavily-pending.test.js:12 → 敏感凭证读取 (6 处)<br>  ... 共 213 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ✅ 通过 | 未检测到明显的全局配置修改模式 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - test/pac-sandbox.test.js:356 → eval() 任意代码执行 (2 处)<br>  - test/pac-sandbox.test.js:352 → new Function() 任意代码执行 (1 处)<br>  - src/transport.js:232 → node:vm 任意代码执行 (1 处)<br>  - src/pac-eval-worker.js:96 → eval() 任意代码执行 (1 处)<br>  - src/pac-eval-worker.js:97 → new Function() 任意代码执行 (1 处)<br>  ... 共 7 处 |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 7 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - test/pac-sandbox.test.js:1987 → 开启监听端口 (3 处)<br>  - test/pac-sandbox.test.js:759 → 定时任务 (2 处)<br>  - test/pac-sandbox.test.js:2008 → 文件写入 (1 处)<br>  - test/pac-sandbox.test.js:1546 → 进程控制 (3 处)<br>  - test/pac-sandbox.test.js:1985 → 临时文件操作 (1 处)<br>  ... 共 56 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ✅ 通过 | 未检测到文件窃取/静默上传模式 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 总依赖数: 7. repo: 7 deps + 0 devDeps |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 48352, 注释行: 6781 (14.0%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 113 个, 例如: test |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ✅ 通过 | 检测到网络请求, 但 README 中有数据上传说明, 需确认 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - test/exa-request.test.js:53 → 硬编码敏感信息 (1 处)<br>  - test/px-writeconfig-closure.test.js:28 → 硬编码敏感信息 (13 处)<br>  - test/px-pool-combo.test.js:68 → 硬编码敏感信息 (1 处)<br>  - test/helpers-selftest.test.js:329 → 硬编码敏感信息 (1 处)<br>  - test/ft-regression-sol87.test.js:64 → 硬编码敏感信息 (2 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - docs/specs/draft/proxy-escalation-oracle.md:117 → 读取 git 历史 (1 处)<br>  - docs/specs/draft/fetch-takeover.md:85 → 读取 git 历史 (1 处)<br>  - docs/specs/draft/fetch-takeover-oracle.md:155 → 读取 git 历史 (1 处)<br>  - docs/specs/draft/naming-copy.md:9 → 读取 git 历史 (4 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (9 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (2 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - test/ft-oracle-chain.test.js:227 → 修改系统目录 (2 处)<br>  - test/pac-sandbox.test.js:1727 → 修改系统目录 (10 处)<br>  - src/transport.js:41 → 修改系统目录 (16 处)<br>  - docs/specs/draft/fetch-takeover.md:63 → 修改系统目录 (1 处)<br>  - docs/specs/draft/fetch-takeover-oracle.md:115 → 修改系统目录 (6 处)<br>  ... 共 10 处 |
| 6.3 | 支持沙箱运行 | 必查 | ✅ 通过 | 检测到沙箱支持声明: 沙箱, 隔离 |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (3 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 0 天; 提交总数: 73 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ⚠️  需人工复核 | 有文档但缺少: CHANGELOG, 使用示例 |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 0, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-fleetseek |
| 校验 URL | https://github.com/AMindFlow/dsh-fleetseek |
| 必查项通过率 | 18/33 (55%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-11-29 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
