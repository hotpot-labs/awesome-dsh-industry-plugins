# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/DeadInternetStudios/100x-engineer-skill
- **校验时间**: 2026-12-28 05:19:10
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 14 | 11 | 8 |
| 🟡 推荐 | 14 | 8 | 6 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2023-05-02 (1335 天前); 公开仓库数: 13; 粉丝数: 832 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 4082; 包名: 100x-engineer-skill; 描述: One sentence in, finished product out. 100x makes your coding agent finish the j — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - scripts/trust-badges.mjs:56 → 盗版/侵权 (1 处) |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (12): v0.2.0, v0.1.10, v0.1.9, v0.1.8, v0.1.7; package.json version: 0.2.0; GitHub Releases (5): v0.2.0, v0.1.10, v0.1.9, v0.1.8, v0.1.7 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | engines: {"node": ">=22", "dsh": ">=0.3.0-rc.4 <0.4.0"} |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./dsh/cordis.patch.yml"}}<br>  - verify/ledger.tsv:72 → Monkey patch / prototype pollution<br>  - verify/history.tsv:820 → Monkey patch / prototype pollution<br>  - verify/red/skill-frontmatter-keys-own.txt:1 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ⚠️  需人工复核 | try/catch: 428 处, 函数: 7360 个, 比例: 5.8% — try/catch 覆盖比例较低 |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: lib/mutate.mjs; 发现清理逻辑: lib/morning-server.mjs; 发现清理逻辑: lib/commands/eval.mjs |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - verify/watchdog-gate.check.mjs:31 → 读取环境变量配置 (1 处)<br>  - verify/final-message.check.mjs:18 → 读取环境变量配置 (2 处)<br>  - verify/lifecycle.mjs:103 → 读取环境变量配置 (2 处)<br>  - verify/mutation/checker-model-errors.txt:14 → 读取环境变量配置 (4 处)<br>  - skills/100x/assets/property-checker.mjs:48 → 读取环境变量配置 (5 处)<br>  ... 共 114 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - verify/watchdog-gate.check.mjs:147 → 目录遍历 (1 处)<br>  - verify/lifecycle.mjs:71 → 目录遍历 (1 处)<br>  - verify/svg-root.check.mjs:148 → 目录遍历 (1 处)<br>  - skills/100x/assets/asset-check.mjs:116 → 目录遍历 (1 处)<br>  - scripts/skill-lint.mjs:74 → 目录遍历 (1 处)<br>  ... 共 126 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ✅ 通过 | 未检测到命令执行调用 |
| 3.4 | 无命令注入风险 | 必查 | ❌ 不通过 | 检测到命令注入风险:<br>  - skills/100x/assets/asset-check.mjs:92 → exec 命令拼接 (1 处)<br>  - lib/mutate.mjs:448 → 开启 shell 模式 (注入风险) (1 处)<br>  - lib/verify.mjs:201 → 开启 shell 模式 (注入风险) (1 处)<br>  - plugins/100x/skills/100x/assets/asset-check.mjs.md:97 → exec 命令拼接 (1 处) |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - NOTICE.md:7 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - package.json:34 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - CODE_OF_CONDUCT.md:49 → 探测到 HTTP(S) 网络请求 (13 处)<br>  - README.md:17 → 探测到 HTTP(S) 网络请求 (42 处)<br>  - package-lock.json:24 → 探测到 HTTP(S) 网络请求 (94 处)<br>涉及的域名: ..., 10.0.0.7, 11.0.0.1, 127, 127.0.0.1, 172.15.0.1, 172.20.3.4, 172.31.255.1, 172.32.0.1, 192.168.1.20 (+61 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - docs/img/readme/needed.svg:1 → DDoS 攻击 (1 处) |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - README.md:56 → 敏感凭证读取 (1 处)<br>  - SECURITY.md:84 → API Key / Token 读取 (3 处)<br>  - SECURITY.md:58 → 敏感凭证读取 (7 处)<br>  - verify/recipe.check.mjs:29 → 敏感凭证读取 (9 处)<br>  - verify/watchdog-gate.check.mjs:31 → 读取环境变量 API Key/凭证 (1 处)<br>  ... 共 134 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - scripts/eval-mutations.mjs:40 → 写入配置文件 (1 处)<br>  - scripts/eval-mutations.mjs:40 → 写入 DSH 配置 (1 处)<br>  - test/helper.test.mjs:191 → 写入配置文件 (2 处)<br>  - test/helper.test.mjs:191 → 写入 DSH 配置 (2 处)<br>  - test/config.test.mjs:233 → 写入配置文件 (6 处)<br>  ... 共 6 处 — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ❌ 不通过 | 检测到潜在混淆代码:<br>  - scripts/readme-locales.mjs:45 → 连续十六进制转义 (混淆) (1 处) |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - test/morning.test.mjs:470 → eval() 任意代码执行 (9 处) |
| 4.3 | npm audit 无高危漏洞 | 必查 | ✅ 通过 | npm audit: 高危 0, 严重 0, 中危 0 |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 2 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - verify/recipe.check.mjs:162 → 进程控制 (1 处)<br>  - verify/watchdog-gate.check.mjs:50 → 文件写入 (9 处)<br>  - verify/watchdog-gate.check.mjs:138 → 文件读取 (6 处)<br>  - verify/watchdog-gate.check.mjs:241 → 进程控制 (1 处)<br>  - verify/watchdog-gate.check.mjs:30 → 临时文件操作 (1 处)<br>  ... 共 410 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - SECURITY.md:234 → 云存储上传 (2 处)<br>  - verify/history.tsv:817 → 云存储上传 (5 处)<br>  - .github/workflows/scorecard.yml:36 → 云存储上传 (2 处)<br>  - .github/workflows/release.yml:56 → 云存储上传 (2 处)<br>  - scripts/social-card.mjs:4 → 云存储上传 (2 处)<br>  ... 共 11 处 — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 总依赖数: 2. repo: 0 deps + 2 devDeps |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 55177, 注释行: 2991 (5.4%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 1 个, 例如: test |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ✅ 通过 | README 中包含数据上报说明: analytics |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - verify/recipe.check.mjs:29 → 硬编码敏感信息 (1 处)<br>  - verify/lifecycle.mjs:384 → 明文写入敏感信息 (1 处)<br>  - verify/gates.check.mjs:208 → 硬编码敏感信息 (1 处)<br>  - skills/100x/assets/seed-localstorage.js:16 → 明文写入敏感信息 (1 处)<br>  - lib/seal.mjs:22 → 明文写入敏感信息 (1 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - SECURITY.md:216 → 读取 git 历史 (1 处)<br>  - verify/history.tsv:351 → 读取 git 历史 (18 处)<br>  - .github/workflows/ci.yml:51 → 读取 git 历史 (1 处)<br>  - skills/100x-adhd/SKILL.md:32 → 读取 git 历史 (1 处)<br>  - skills/100x-status/SKILL.md:20 → 读取 git 历史 (1 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (97 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (81 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ❌ 不通过 |   - verify/gates.check.mjs:320 → 要求 root/sudo 权限<br>  - test/trust-skill-lint.test.mjs:24 → 要求 root/sudo 权限 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - verify/recipe.check.mjs:1 → 修改系统目录 (1 处)<br>  - verify/watchdog-gate.check.mjs:1 → 修改系统目录 (1 处)<br>  - verify/final-message.check.mjs:1 → 修改系统目录 (1 处)<br>  - verify/lifecycle.mjs:1 → 修改系统目录 (1 处)<br>  - verify/svg-root.check.mjs:1 → 修改系统目录 (1 处)<br>  ... 共 29 处 |
| 6.3 | 支持沙箱运行 | 必查 | ✅ 通过 | 检测到沙箱支持声明: sandbox |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (6 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 1 天; 提交总数: 430 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ⚠️  需人工复核 | 有文档但缺少: CHANGELOG |
| 7.6 | 有社区背书 | 推荐 | ✅ 通过 | Stars: 10943, Forks: 690, Watchers: 25 — 高 Star 量 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | 100x-engineer-skill |
| 校验 URL | https://github.com/DeadInternetStudios/100x-engineer-skill |
| 必查项通过率 | 14/33 (42%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-28 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
