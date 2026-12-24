# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/Big-Dao/dsh-plugin-wsl-env
- **校验时间**: 2026-12-24 05:22:57
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 11 | 12 | 10 |
| 🟡 推荐 | 14 | 7 | 7 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2018-01-25 (3254 天前); 公开仓库数: 9; 粉丝数: 18 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 2521; 包名: dsh-plugin-wsl-env; 描述: WSL 2 native execution environment with bubblewrap sandbox for DeepSeek Harness  — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - test/agent-fs-script.test.mjs:467 → 盗版/侵权 (1 处) |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (20): v0.41.0, v0.40.1, v0.40.0, v0.39.2, v0.39.1; package.json version: 0.41.0; GitHub Releases (5): v0.41.0, v0.40.1, v0.40.0, v0.39.2, v0.39.1 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | @deepseek-ai/cordis: ^4.2.0; @deepseek-ai/dsh-bash-local: >=0.3.0-rc.4; @deepseek-ai/dsh-exec-host: >=0.3.0-rc.4; @deepseek-ai/dsh-file-reference: >=0.3.0-rc.4; @deepseek-ai/dsh-file-reference-local: >=0.3.0-rc.4 |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}, "client": {"platform": "web", "immediately": true, "inje; Cordis/DSH 依赖: @deepseek-ai/cordis, @deepseek-ai/dsh-bash-local, @deepseek-ai/dsh-exec-host, @deepseek-ai/dsh-file-reference, @deepseek-ai/dsh-file-reference-local; Cordis 配置文件: cordis.patch.yml<br>  - locale/doctor/checks.json:227 → Monkey patch / prototype pollution<br>  - agent/wsl-agent.sh:1289 → Monkey patch / prototype pollution<br>  - scripts/preset-sync.mjs:106 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ✅ 通过 | try/catch: 2066 处, 函数: 15829 个, 比例: 13.1% |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: client.js; 发现清理逻辑: scripts/check-preset-release.mjs; 发现清理逻辑: src/remote-workspace-entry-route.ts |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - README.md:30 → 读取环境变量配置 (2 处)<br>  - CHANGELOG.md:1847 → 读取环境变量配置 (1 处)<br>  - client.js:625 → 读取 npm 凭证 (3 处)<br>  - client.js:202 → 读取环境变量配置 (12 处)<br>  - client.js:625 → 读取 .netrc 凭证 (3 处)<br>  ... 共 234 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - agent/native/linux-x86_64/dsh-wsl-agent:26 → 深层目录穿越 (6 处)<br>  - agent/native/linux-aarch64/dsh-wsl-agent:206 → 深层目录穿越 (6 处)<br>  - agent/native/crate/README.md:8 → 深层目录穿越 (1 处)<br>  - agent/native/crate/test.mjs:18 → 深层目录穿越 (3 处)<br>  - scripts/doctor.mjs:480 → 读取用户主目录 (2 处)<br>  ... 共 66 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ⚠️  需人工复核 | 检测到命令执行:<br>  - docs/ENVIRONMENT-WSL-REFACTOR.md:120 → 进程执行 (1 处)<br>  - docs/ENVIRONMENT-WSL-REFACTOR.zh.md:102 → 进程执行 (1 处)<br>  - docs/UPSTREAM-SPAWN-SEAM.md:42 → 进程执行 (1 处)<br>⚠️ 检测到可能存在命令白名单机制, 需人工确认 |
| 3.4 | 无命令注入风险 | 必查 | ❌ 不通过 | 检测到命令注入风险:<br>  - cordis.patch.yml:628 → 开启 shell 模式 (注入风险) (2 处)<br>  - scripts/assert-red-before.mjs:115 → 命令字符串拼接变量 (注入风险) (1 处)<br>  - scripts/check-preset-release.mjs:225 → 命令字符串拼接变量 (注入风险) (1 处)<br>  - scripts/official-harness-smoke.ps1:178 → 开启 shell 模式 (注入风险) (1 处)<br>  - scripts/doctor/distro-checks.mjs:333 → 命令字符串拼接变量 (注入风险) (1 处)<br>  ... 共 18 处 |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - package.json:383 → 探测到 HTTP(S) 网络请求 (5 处)<br>  - SUPPORT.zh.md:25 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - CODE_OF_CONDUCT.md:41 → 探测到 HTTP(S) 网络请求 (9 处)<br>  - README.md:7 → 探测到 HTTP(S) 网络请求 (24 处)<br>  - CHANGELOG.md:4 → 探测到 HTTP(S) 网络请求 (19 处)<br>涉及的域名: 127.0.0.1, api.github.com, api.npmjs.org, astral.sh, big-dao.github.io, blog.rust-lang.org, bytecodealliance.org, bytecodealliance.zulipchat.com, circleci.com, codecov.io (+46 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - CODE_OF_CONDUCT.md:47 → 挖矿相关 (1 处) |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - SUPPORT.zh.md:40 → 敏感凭证读取 (1 处)<br>  - README.md:7 → 敏感凭证读取 (3 处)<br>  - CHANGELOG.md:90 → 敏感凭证读取 (20 处)<br>  - SECURITY.md:139 → 敏感凭证读取 (4 处)<br>  - client.js:456 → 敏感凭证读取 (7 处)<br>  ... 共 199 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - scripts/profile-preset.mjs:130 → 修改全局配置 (2 处)<br>  - src/policy-config.ts:979 → 修改全局配置 (1 处)<br>  - lib/policy-config.js:841 → 修改全局配置 (1 处)<br>  - test/hygiene-174.test.mjs:198 → 写入配置文件 (1 处)<br>  - test/composition.test.mjs:207 → 写入配置文件 (2 处)<br>  ... 共 17 处 — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ❌ 不通过 | 检测到潜在混淆代码:<br>  - test/electron-runtime-container.mjs:27 → 超长 base64 字符串 (1 处) |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - test/hygiene-174.test.mjs:35 → new Function() 任意代码执行 (1 处)<br>  - test/client.test.mjs:77 → node:vm 任意代码执行 (1 处) |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 42 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - cordis.patch.yml:638 → 临时文件操作 (3 处)<br>  - CHANGELOG.md:108 → 临时文件操作 (43 处)<br>  - CONTRIBUTING.md:263 → 临时文件操作 (1 处)<br>  - client.js:1445 → 定时任务 (3 处)<br>  - CONTRIBUTING.zh.md:126 → 临时文件操作 (1 处)<br>  ... 共 312 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - .gitignore:53 → 云存储上传 (1 处)<br>  - CHANGELOG.md:171 → 云存储上传 (8 处)<br>  - CONTRIBUTING.md:271 → 云存储上传 (3 处)<br>  - .github/workflows/pages-market.yml:42 → 云存储上传 (1 处)<br>  - .github/workflows/ci.yml:127 → 云存储上传 (7 处)<br>  ... 共 29 处 — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ⚠️  需人工复核 | 总依赖数: 42. repo: 4 deps + 38 devDeps — 依赖较多, 需人工审查 |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 188578, 注释行: 57155 (30.3%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 9 个, 例如: test |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - scripts/win11-vm/autounattend.xml:15 → 硬编码敏感信息 (6 处)<br>  - src/doctor-process.ts:93 → 从环境变量获取敏感信息 (1 处)<br>  - src/collected-exec.ts:281 → 从环境变量获取敏感信息 (1 处)<br>  - lib/collected-exec.js:121 → 从环境变量获取敏感信息 (1 处)<br>  - lib/doctor-process.js:70 → 从环境变量获取敏感信息 (1 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - CHANGELOG.md:2007 → 读取 git 历史 (1 处)<br>  - CONTRIBUTING.md:198 → 读取 git 历史 (1 处)<br>  - client.js:932 → 读取 git 历史 (1 处)<br>  - CONTRIBUTING.zh.md:70 → 读取 git 历史 (1 处)<br>  - .github/workflows/ci.yml:266 → 读取 git 历史 (1 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (120 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (56 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ❌ 不通过 |   - CHANGELOG.md:6244 → 要求 root/sudo 权限<br>  - CONTRIBUTING.md:14 → 要求 root/sudo 权限<br>  - CONTRIBUTING.zh.md:13 → 要求 root/sudo 权限<br>  - .github/workflows/ci.yml:275 → 要求 root/sudo 权限<br>  - .github/workflows/release.yml:178 → 要求 root/sudo 权限 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - cordis.patch.yml:640 → 修改系统目录 (1 处)<br>  - README.md:74 → 修改系统目录 (1 处)<br>  - CHANGELOG.md:268 → 修改系统目录 (7 处)<br>  - CHANGELOG.md:238 → 创建开机自启/系统服务 (4 处)<br>  - SECURITY.md:100 → 修改系统目录 (1 处)<br>  ... 共 207 处 |
| 6.3 | 支持沙箱运行 | 必查 | ✅ 通过 | 检测到沙箱支持声明: sandbox, isolation, workspace |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (35 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 0 天; 提交总数: 1175 |
| 7.2 | 未标记停止维护 | 必查 | ❌ 不通过 | 文档中发现弃用标记: deprecated, abandoned, archived |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ✅ 通过 | 文档齐全: README, CHANGELOG, 配置说明, 使用示例, 安装说明 |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 26, Forks: 3, Watchers: 0 — 有一定社区基础 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-plugin-wsl-env |
| 校验 URL | https://github.com/Big-Dao/dsh-plugin-wsl-env |
| 必查项通过率 | 11/33 (33%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-24 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
