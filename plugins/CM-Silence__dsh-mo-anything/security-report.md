# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/CM-Silence/dsh-mo-anything
- **校验时间**: 2026-12-19 04:25:30
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 14 | 14 | 5 |
| 🟡 推荐 | 14 | 8 | 6 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: master |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2021-10-18 (1887 天前); 公开仓库数: 18; 粉丝数: 3 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 553; 包名: dsh-mo-anything; 描述: DeepSeek Harness plugin for image generation and editing, audio generation, and  — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ✅ 通过 | 未检测到明显的违法违规模式 |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (11): v0.5.2, v0.5.1, v0.5.0, v0.4.1, v0.4.0; package.json version: 0.5.2; GitHub Releases (5): v0.5.2, v0.5.1, v0.5.0, v0.4.1, v0.3.0 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | @deepseek-ai/cordis: ~4.0.5; engines: {"dsh": ">=0.2.1-rc.2"} |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}, "client": {"platform": "web", "inject": ["@deepseek-ai/d; Cordis/DSH 依赖: @deepseek-ai/cordis; Cordis 配置文件: cordis.patch.yml<br>  - lib/proxy-dispatcher.js:111 → Monkey patch / prototype pollution<br>  - lib/adapters.js:548 → Monkey patch / prototype pollution<br>  - lib/media-reference-fields.js:9 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ⚠️  需人工复核 | try/catch: 587 处, 函数: 7890 个, 比例: 7.4% — try/catch 覆盖比例较低 |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: lib/update-service.js; 发现清理逻辑: lib/index.js; 发现清理逻辑: lib/audio-inference.js |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - scripts/release-checks.mjs:86 → 读取 npm 凭证 (1 处)<br>  - scripts/release-checks.mjs:18 → 读取环境变量配置 (6 处)<br>  - scripts/release.mjs:151 → 读取环境变量配置 (7 处)<br>  - lib/local-media.js:14 → 读取环境变量配置 (6 处)<br>  - lib/net.js:48 → 读取环境变量配置 (2 处)<br>  ... 共 39 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - lib/local-media.js:14 → 读取用户主目录 (1 处)<br>  - lib/index.js:63 → 读取用户主目录 (1 处) — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ⚠️  需人工复核 | 检测到命令执行:<br>  - lib/local-media.js:108 → 进程执行 (1 处)<br>⚠️ 检测到可能存在命令白名单机制, 需人工确认 |
| 3.4 | 无命令注入风险 | 必查 | ✅ 通过 | 未检测到命令注入模式 |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - icon-full.png:4 → 探测到 HTTP(S) 网络请求 (6 处)<br>  - package.json:36 → 探测到 HTTP(S) 网络请求 (4 处)<br>  - README.md:3 → 探测到 HTTP(S) 网络请求 (9 处)<br>  - THIRD-PARTY-NOTICES.md:6 → 探测到 HTTP(S) 网络请求 (4 处)<br>  - CANVAS-CAPABILITIES.md:25 → 探测到 HTTP(S) 网络请求 (68 处)<br>涉及的域名: 10.0.0.8, 11.0.0.1, 127.0.0.1, 127.1.2.3, 169.254.1.1, 172.15.0.1, 172.16.0.9, 172.31.255.254, 172.32.0.1, 192.168.1.5 (+205 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - locale/messages.csv:300 → 挖矿相关 (1 处)<br>  - lib/net.js:5 → 代理/隧道 (2 处)<br>  - lib/video-read.js:88 → 挖矿相关 (1 处)<br>  - lib/client.js:11968 → 挖矿相关 (1 处)<br>  - test/proxy.test.mjs:7 → 代理/隧道 (1 处)<br>  ... 共 7 处 |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - locale/messages.csv:174 → API Key / Token 读取 (18 处)<br>  - locale/messages.csv:120 → 敏感凭证读取 (20 处)<br>  - scripts/release-checks.mjs:18 → 读取环境变量 API Key/凭证 (3 处)<br>  - scripts/release.mjs:171 → 读取环境变量 API Key/凭证 (4 处)<br>  - lib/proxy-dispatcher.js:23 → 敏感凭证读取 (3 处)<br>  ... 共 156 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - lib/settings-memory.js:131 → 修改设置 (1 处)<br>  - test/tool-registration.test.mjs:11 → 写入配置文件 (1 处)<br>  - test/media-plugin.test.mjs:855 → 写入配置文件 (1 处)<br>  - test/edit-flow.test.mjs:15 → 写入配置文件 (1 处)<br>  - test/strict-original.test.mjs:24 → 写入配置文件 (2 处)<br>  ... 共 24 处 — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - test/client-update.test.mjs:87 → node:vm 任意代码执行 (1 处)<br>  - test/client-nav-icon.test.mjs:56 → node:vm 任意代码执行 (1 处)<br>  - test/client-subagent-seat.test.mjs:55 → node:vm 任意代码执行 (1 处)<br>  - test/client-protocol-dropdown.test.mjs:94 → node:vm 任意代码执行 (1 处)<br>  - test/client-media-credentials.test.mjs:48 → node:vm 任意代码执行 (1 处)<br>  ... 共 15 处 |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 1 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - scripts/release.mjs:245 → 进程控制 (1 处)<br>  - scripts/release.mjs:231 → 临时文件操作 (2 处)<br>  - lib/image-worker.js:190 → 定时任务 (1 处)<br>  - lib/audio-read-worker.js:98 → 进程控制 (1 处)<br>  - lib/retry.js:59 → 定时任务 (2 处)<br>  ... 共 69 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - locale/messages.csv:300 → 云存储上传 (2 处)<br>  - lib/proxy-dispatcher.js:5 → multipart 上传 (1 处)<br>  - lib/adapters.js:1070 → FormData 上传 (4 处)<br>  - lib/adapters.js:13 → multipart 上传 (70 处)<br>  - lib/adapters.js:1069 → 云存储上传 (9 处)<br>  ... 共 53 处 — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 无第三方依赖 |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 68317, 注释行: 5287 (7.7%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 1 个, 例如: test |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - lib/media-input-fields.js:27 → 明文写入敏感信息 (1 处)<br>  - lib/media-signers.js:65 → 硬编码敏感信息 (1 处)<br>  - lib/media-providers.js:1961 → 硬编码敏感信息 (1 处)<br>  - lib/index.js:154 → 明文写入敏感信息 (1 处)<br>  - lib/adapter-kit.js:546 → 硬编码敏感信息 (1 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - scripts/release.mjs:119 → 读取 git 历史 (1 处)<br>  - test/adapter-body-regression.test.mjs:78 → 读取 git 历史 (2 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (5 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (1 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - scripts/build-locales.mjs:1 → 修改系统目录 (1 处)<br>  - scripts/release.mjs:1 → 修改系统目录 (1 处)<br>  - test/reader-setup.test.mjs:53 → 修改系统目录 (2 处)<br>  - test/model-options-config.test.mjs:243 → 修改系统目录 (1 处) |
| 6.3 | 支持沙箱运行 | 必查 | ⚠️  需人工复核 | 未在文档/配置中检测到沙箱支持声明, 需确认 |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (2 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 0 天; 提交总数: 314 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ✅ 通过 | 文档齐全: README, CHANGELOG, 配置说明, 使用示例, 安装说明 |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 5, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-mo-anything |
| 校验 URL | https://github.com/CM-Silence/dsh-mo-anything |
| 必查项通过率 | 14/33 (42%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-19 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
