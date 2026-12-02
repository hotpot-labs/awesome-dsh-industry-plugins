# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/CLICGGER-TYPES/dsh-piggy
- **校验时间**: 2026-12-02 20:46:40
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 13 | 13 | 7 |
| 🟡 推荐 | 14 | 8 | 6 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2026-08-22 (102 天前); 公开仓库数: 10; 粉丝数: 1 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE-noto-emoji.txt) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 483; 包名: dsh-piggy; 描述: 🐖 一只住在 DeepSeek Harness 里的猪：吃你的真实工作长大，会学习、打工、旅行、生病、需要照顾 — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - THIRD-PARTY.md:6 → 欺诈行为 (2 处)<br>  - THIRD-PARTY.md:71 → 盗版/侵权 (1 处)<br>  - AGENTS.md:121 → 欺诈行为 (1 处)<br>  - README.md:27 → 欺诈行为 (4 处)<br>  - CHANGELOG.md:17 → 欺诈行为 (57 处)<br>  ... 共 176 处 |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (20): v0.37.3-rc.7, v0.37.3-rc.6, v0.37.3-rc.5, v0.37.3-rc.4, v0.37.3-rc.3; package.json version: 0.37.3-rc.7; GitHub Releases (5): v0.37.3-rc.7, ext-roulette-0.2.3, v0.37.3-rc.6, v0.37.3-rc.5, v0.37.3-rc.4 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | engines: {"node": ">=20"} |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}, "client": {"platform": "web"}}; Cordis 配置文件: cordis.patch.yml<br>  - CHANGELOG.md:1659 → Monkey patch / prototype pollution<br>  - runtime/index.js:345 → Monkey patch / prototype pollution<br>  - runtime/owner-document-runtime.js:194 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ✅ 通过 | try/catch: 2286 处, 函数: 21496 个, 比例: 10.6% |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: adapters/dsh/default-mode.js; 发现清理逻辑: adapters/dsh/work-observer.js; 发现清理逻辑: adapters/dsh/owner-document-mode.js |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - adapters/dsh/default-mode.js:46 → 读取环境变量配置 (1 处)<br>  - adapters/dsh/external-files.js:25 → 读取环境变量配置 (1 处)<br>  - assets/fishing/scene-reef.png:3835 → 读取环境变量配置 (1 处)<br>  - assets/fishing/fish/fish_perch.png:544 → 读取环境变量配置 (1 处)<br>  - runtime/work-directory.js:37 → 读取环境变量配置 (1 处)<br>  ... 共 66 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - adapters/dsh/external-support.js:9 → 深层目录穿越 (1 处)<br>  - adapters/dsh/default-mode.js:10 → 深层目录穿越 (6 处)<br>  - adapters/dsh/external-commit.js:10 → 深层目录穿越 (1 处)<br>  - adapters/dsh/client.js:3 → 深层目录穿越 (1 处)<br>  - adapters/dsh/owner-cloud.js:5 → 深层目录穿越 (3 处)<br>  ... 共 395 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ⚠️  需人工复核 | 检测到命令执行:<br>  - tools/drag-film.py:31 → Python subprocess (2 处)<br>  - tools/check-pig-art.py:34 → Python subprocess (1 处)<br>  - tools/gnome-pointer.py:62 → Python subprocess (1 处)<br>  - tools/art-review/test_review.py:74 → Python subprocess (1 处)<br>  - tools/qaops/input_adapter.py:117 → Python subprocess (1 处)<br>  ... 共 6 处<br>⚠️ 检测到可能存在命令白名单机制, 需人工确认 |
| 3.4 | 无命令注入风险 | 必查 | ✅ 通过 | 未检测到命令注入模式 |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - THIRD-PARTY.md:17 → 探测到 HTTP(S) 网络请求 (8 处)<br>  - package.json:79 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - LICENSE-noto-emoji.txt:3 → 探测到 HTTP(S) 网络请求 (4 处)<br>  - LICENSE:28 → 探测到 HTTP(S) 网络请求 (2 处)<br>  - README.md:5 → 探测到 HTTP(S) 网络请求 (52 处)<br>涉及的域名: 0.0.0.0, 10.0.0.9, 127.0.0.1, 192.0.2.8, 192.168.1.20, 192.168.1.30, 203.0.113.8, 255.255.255.255, Git, IP (+53 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - LICENSE-noto-emoji.txt:171 → 挖矿相关 (1 处)<br>  - CHANGELOG.md:665 → 代理/隧道 (1 处)<br>  - assets/fishing/fish/fish_lantern.png:303 → DDoS 攻击 (1 处)<br>  - test/unit/host/ext-merge-official.test.js:257 → 挖矿相关 (19 处)<br>  - apps/room-server/README.md:79 → 代理/隧道 (1 处)<br>  ... 共 22 处 |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - CHANGELOG.md:46 → 敏感凭证读取 (2 处)<br>  - adapters/dsh/default-mode.js:46 → 读取环境变量 API Key/凭证 (1 处)<br>  - adapters/dsh/client.js:30 → 敏感凭证读取 (1 处)<br>  - adapters/dsh/owner-cloud.js:129 → 敏感凭证读取 (1 处)<br>  - adapters/dsh/external-files.js:25 → 读取环境变量 API Key/凭证 (1 处)<br>  ... 共 92 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - test/integration/dsh-owner-restore.test.js:135 → 写入配置文件 (1 处)<br>  - test/integration/session-context.test.js:277 → 写入配置文件 (6 处)<br>  - src/client/pet-snap.js:84 → 修改全局配置 (1 处)<br>  - src/client/effects.js:360 → 修改全局配置 (1 处)<br>  - docs/prototypes/blindbox-ui.html:221 → 修改全局配置 (1 处) — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - test/unit/client/desktop-shell.test.js:254 → new Function() 任意代码执行 (1 处)<br>  - test/unit/client/roulette-extension.test.js:100 → new Function() 任意代码执行 (1 处)<br>  - test/unit/client/desktop-pig-placement.test.js:124 → new Function() 任意代码执行 (1 处)<br>  - apps/desktop/test/stage-report-meta.test.js:38 → node:vm 任意代码执行 (1 处)<br>  - apps/desktop/test/window.test.js:153 → new Function() 任意代码执行 (1 处) |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 3 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - adapters/dsh/external-commit.js:26 → 定时任务 (1 处)<br>  - adapters/dsh/client.js:27 → 定时任务 (1 处)<br>  - adapters/dsh/external-controller.js:289 → 定时任务 (2 处)<br>  - adapters/dsh/external-delivery.js:25 → 定时任务 (1 处)<br>  - adapters/dsh/external-lifecycle.js:234 → 定时任务 (1 处)<br>  ... 共 187 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - test/unit/host/extension-release-check.test.js:42 → 云存储上传 (1 处)<br>  - test/unit/host/extensions-registry.test.js:106 → 云存储上传 (2 处)<br>  - test/integration/dsh-owner-cloud-client.test.js:115 → 云存储上传 (2 处)<br>  - test/integration/owner-cloud-save-ui.test.js:196 → 云存储上传 (9 处)<br>  - test/integration/release-channel-artifacts.test.js:86 → 云存储上传 (11 处)<br>  ... 共 25 处 — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 总依赖数: 3. repo: 0 deps + 3 devDeps |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 183343, 注释行: 19403 (10.6%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 389 个, 例如: test |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - adapters/dsh/owner-cloud-client.js:38 → 硬编码敏感信息 (1 处)<br>  - tools/qaops/tests/test_contracts.py:247 → 硬编码敏感信息 (1 处)<br>  - test/unit/client/dress-scale.test.js:194 → 明文写入敏感信息 (1 处)<br>  - test/unit/host/owner-document-file.test.js:55 → 硬编码敏感信息 (5 处)<br>  - test/unit/host/pair-server.test.js:56 → 硬编码敏感信息 (1 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - AGENTS.md:59 → 读取 git 历史 (1 处)<br>  - CHANGELOG.md:504 → 读取 git 历史 (1 处)<br>  - runtime/git-sync-commit.js:20 → 读取 git 历史 (1 处)<br>  - runtime/git-sync-process.js:87 → 读取 git 历史 (1 处)<br>  - docs/ROADMAP.md:81 → 读取 git 历史 (3 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (74 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (16 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ❌ 不通过 |   - apps/room-authority/README.md:41 → 要求 root/sudo 权限<br>  - apps/room-server-rs/README.md:32 → 要求 root/sudo 权限<br>  - apps/room-server-rs/deploy/RELEASE-NOTES.md:32 → 要求 root/sudo 权限<br>  - docs/HANDOFF.md:357 → 要求 root/sudo 权限<br>  - docs/guides/public-room-server.md:26 → 要求 root/sudo 权限 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - adapters/dsh/owner-network.js:48 → 创建开机自启/系统服务 (1 处)<br>  - runtime/index.js:36 → 创建开机自启/系统服务 (1 处)<br>  - tools/layout-lint.mjs:1 → 修改系统目录 (1 处)<br>  - tools/drag-film.py:1 → 修改系统目录 (1 处)<br>  - tools/measure-feedback-framing.py:1 → 修改系统目录 (1 处)<br>  ... 共 44 处 |
| 6.3 | 支持沙箱运行 | 必查 | ⚠️  需人工复核 | 未在文档/配置中检测到沙箱支持声明, 需确认 |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (11 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 0 天; 提交总数: 1159 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ✅ 通过 | 文档齐全: README, CHANGELOG, 配置说明, 使用示例, 安装说明 |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 36, Forks: 14, Watchers: 0 — 有一定社区基础 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-piggy |
| 校验 URL | https://github.com/CLICGGER-TYPES/dsh-piggy |
| 必查项通过率 | 13/33 (39%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-02 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
