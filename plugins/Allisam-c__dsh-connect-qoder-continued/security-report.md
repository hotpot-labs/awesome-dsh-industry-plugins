# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/Allisam-c/dsh-connect-qoder-continued
- **校验时间**: 2026-12-11 14:07:24
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 17 | 11 | 5 |
| 🟡 推荐 | 14 | 7 | 7 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2021-09-23 (1905 天前); 公开仓库数: 9; 粉丝数: 0 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 2919; 包名: dsh-connect-qoder-continued; 描述: 把 Qoder（通义灵码国内版 / 国际版）接入 DeepSeek Harness：PAT 多账号池、每日签到、积分读数与模型管理。原作者停更后的社区续维护分支 — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ✅ 通过 | 未检测到明显的违法违规模式 |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (2): v1.0.1, v1.0.0; package.json version: 1.0.1; GitHub Releases (1): v1.0.0 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | @deepseek-ai/cordis: >=4.0.1-rc.1 <5.0.0 \|\| >=4.0.2 <5.0.0; @deepseek-ai/dsh-atomic-write: >=0.1.7-rc.1 <0.2.0-0 \|\| >=0.2.0-rc.1 <0.3.0-0 \|\| >=0.2.1-rc.1 <0.3.0-0 \|\| >=0.2.2-rc.1 <0.3.0-0; @deepseek-ai/dsh-attachment: >=0.1.7-rc.1 <0.2.0-0 \|\| >=0.2.0-rc.1 <0.3.0-0 \|\| >=0.2.1-rc.1 <0.3.0-0 \|\| >=0.2.2-rc.1 <0.3.0-0; @deepseek-ai/dsh-client-locale: >=0.1.7-rc.1 <0.2.0-0 \|\| >=0.2.0-rc.1 <0.3.0-0 \|\| >=0.2.1-rc.1 <0.3.0-0 \|\| >=0.2.2-rc.1 <0.3.0-0; @deepseek-ai/dsh-client-ui-primitives: >=0.1.7-rc.1 <0.2.0-0 \|\| >=0.2.0-rc.1 <0.3.0-0 \|\| >=0.2.1-rc.1 <0.3.0-0 \|\| >=0.2.2-rc.1 <0.3.0-0 |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}, "client": {"inject": ["@deepseek-ai/dsh-client-ui-settin; Cordis/DSH 依赖: @deepseek-ai/cordis, @deepseek-ai/dsh-atomic-write, @deepseek-ai/dsh-attachment, @deepseek-ai/dsh-client-locale, @deepseek-ai/dsh-client-ui-primitives; Cordis 配置文件: cordis.patch.yml<br>  - tests/device-risk.spec.ts:67 → Monkey patch / prototype pollution<br>  - tests/index.spec.ts:41 → Monkey patch / prototype pollution<br>  - src/index.ts:2341 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ⚠️  需人工复核 | try/catch: 219 处, 函数: 3379 个, 比例: 6.5% — try/catch 覆盖比例较低 |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: tests/index.spec.ts; 发现清理逻辑: tests/issue77-fast-first-paint.spec.ts; 发现清理逻辑: tests/web-status.spec.ts |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - BLUEPRINT.md:315 → 读取环境变量配置 (2 处)<br>  - .gitignore:7 → 读取环境变量配置 (3 处)<br>  - RELEASING.md:247 → 读取 npm 凭证 (1 处)<br>  - RELEASING.md:149 → 读取环境变量配置 (1 处)<br>  - tests/setup-per-file-home.ts:17 → 读取环境变量配置 (2 处)<br>  ... 共 26 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - vitest.config.ts:18 → 读取用户主目录 (1 处)<br>  - AGENTS.md:32 → 读取用户主目录 (1 处)<br>  - CHANGELOG.md:1761 → 读取用户主目录 (1 处)<br>  - tests/privacy.spec.ts:161 → 读取用户主目录 (1 处)<br>  - tests/live-intl-session.spec.ts:20 → 读取用户主目录 (2 处)<br>  ... 共 8 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ✅ 通过 | 未检测到命令执行调用 |
| 3.4 | 无命令注入风险 | 必查 | ✅ 通过 | 未检测到命令注入模式 |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - package.json:95 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - AGENTS.md:8 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - README.md:19 → 探测到 HTTP(S) 网络请求 (25 处)<br>  - pnpm-lock.yaml:684 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - pnpm-lock.yaml:199 → WebSocket 连接 (3 处)<br>涉及的域名: 127.0.0.1, api1.qoder.sh, docs.qoder.cn, docs.qoder.com, evil.example, evil.example.com, feross.org, forum.qoder.com, gateway.qoder.com.cn, github.com (+17 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ✅ 通过 | 未检测到挖矿/远控/代理等恶意网络模式 |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - BLUEPRINT.md:437 → 读取环境变量 API Key/凭证 (1 处)<br>  - BLUEPRINT.md:148 → API Key / Token 读取 (5 处)<br>  - BLUEPRINT.md:28 → 敏感凭证读取 (22 处)<br>  - pnpm-workspace.yaml:59 → 敏感凭证读取 (1 处)<br>  - AGENTS.md:30 → API Key / Token 读取 (1 处)<br>  ... 共 121 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - CHANGELOG.md:4852 → 修改设置 (1 处)<br>  - src/web-status.ts:853 → 修改设置 (1 处) — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - CHANGELOG.md:843 → new Function() 任意代码执行 (1 处)<br>  - tests/shim.spec.ts:230 → new Function() 任意代码执行 (1 处)<br>  - tests/host-piai.ts:112 → new Function() 任意代码执行 (1 处)<br>  - tests/host-usage-parsing.spec.ts:52 → new Function() 任意代码执行 (1 处)<br>  - docs/DSH-0.2.2-RC2-FOLLOWUP.md:123 → new Function() 任意代码执行 (1 处)<br>  ... 共 6 处 |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 27 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - BLUEPRINT.md:93 → 开启监听端口 (2 处)<br>  - THIRD_PARTY_NOTICES.md:40 → 临时文件操作 (1 处)<br>  - CHANGELOG.md:4544 → 定时任务 (1 处)<br>  - RELEASING.md:256 → 临时文件操作 (1 处)<br>  - tests/card-render.spec.tsx:650 → 定时任务 (8 处)<br>  ... 共 42 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - pnpm-lock.yaml:90 → 云服务 SDK (可能用于隐蔽上传) (105 处)<br>  - README.en.md:173 → 云存储上传 (1 处)<br>  - tests/fixtures/pi-ai-modern/package-lock.json:33 → 云服务 SDK (可能用于隐蔽上传) (97 处)<br>  - docs/DSH-0.2.2-RC3-FOLLOWUP.md:153 → 云存储上传 (1 处) — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ⚠️  需人工复核 | 总依赖数: 28. repo: 1 deps + 27 devDeps — 依赖较多, 需人工审查 |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 39828, 注释行: 13128 (33.0%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 46 个, 例如: tests |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ✅ 通过 | 检测到网络请求, 但 README 中有数据上传说明, 需确认 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - tests/credentials.spec.ts:122 → 硬编码敏感信息 (2 处)<br>  - tests/upstream.spec.ts:70 → 硬编码敏感信息 (27 处)<br>  - tests/transfer.spec.ts:32 → 硬编码敏感信息 (6 处)<br>  - tests/device-risk.spec.ts:109 → 硬编码敏感信息 (6 处)<br>  - tests/index.spec.ts:346 → 硬编码敏感信息 (24 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - CHANGELOG.md:1747 → 读取 git 历史 (1 处)<br>  - RELEASING.md:38 → 读取 git 历史 (3 处)<br>  - docs/PRIVACY.md:81 → 读取 git 历史 (2 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (16 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (2 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - src/bin.ts:1 → 修改系统目录 (1 处)<br>  - scripts/dump-vault.mjs:1 → 修改系统目录 (1 处)<br>  - scripts/probe-cosy.mjs:1 → 修改系统目录 (1 处)<br>  - scripts/extract-host-classifier.mjs:1 → 修改系统目录 (1 处)<br>  - scripts/probe-campaigns.mjs:1 → 修改系统目录 (1 处)<br>  ... 共 6 处 |
| 6.3 | 支持沙箱运行 | 必查 | ✅ 通过 | 检测到沙箱支持声明: 隔离, workspace |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (1 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 1 天; 提交总数: 214 |
| 7.2 | 未标记停止维护 | 必查 | ❌ 不通过 | 文档中发现弃用标记: 停止维护, deprecated |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ✅ 通过 | 文档齐全: README, CHANGELOG, 配置说明, 使用示例, 安装说明 |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 0, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-connect-qoder-continued |
| 校验 URL | https://github.com/Allisam-c/dsh-connect-qoder-continued |
| 必查项通过率 | 17/33 (52%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-11 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
