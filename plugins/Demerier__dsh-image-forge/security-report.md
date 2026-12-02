# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/Demerier/dsh-image-forge
- **校验时间**: 2026-12-02 20:47:57
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 15 | 12 | 6 |
| 🟡 推荐 | 14 | 6 | 8 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2017-04-15 (3518 天前); 公开仓库数: 5; 粉丝数: 0 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 821; 包名: dsh-image-forge; 描述: DSH 本机图像生成 / 参考图编辑插件：通过 ComfyUI 支持 Qwen-Image 2.1 与 MOSS-Image，模型由 comfyModel 选择 — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - THIRD-PARTY/README.md:34 → 盗版/侵权 (1 处)<br>  - docs/license-and-limits.md:63 → 盗版/侵权 (1 处) |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (4): v0.4.0, v0.3.0, v0.2.0, v0.1.0; package.json version: 0.4.0; GitHub Releases (4): v0.4.0, v0.3.0, v0.2.0, v0.1.0 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | @deepseek-ai/cordis: ^4.0.1; @deepseek-ai/dsh-skill: ^0.2.0-rc.2; @deepseek-ai/dsh-tools: ^0.2.0-rc.2; @deepseek-ai/dsh-llm: ^0.2.0-rc.2; engines: {"node": ">=20"} |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./cordis.yml"}, "client": {"inject": ["@deepseek-ai/dsh-client-ui-settings", "; Cordis/DSH 依赖: @deepseek-ai/cordis, @deepseek-ai/dsh-skill, @deepseek-ai/dsh-tools, @deepseek-ai/dsh-llm; Cordis 配置文件: cordis.yml<br>  - lib/client.js:15966 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ✅ 通过 | try/catch: 739 处, 函数: 6001 个, 比例: 12.3% |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: test/edit-e2e.test.mjs; 发现清理逻辑: test/workbench-shell.test.mjs; 发现清理逻辑: test/live-edit-e2e.mjs |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - tsdown.client.config.ts:161 → 读取环境变量配置 (3 处)<br>  - test/workbench-shell.test.mjs:180 → 读取环境变量配置 (3 处)<br>  - test/live-edit-e2e.mjs:29 → 读取环境变量配置 (4 处)<br>  - test/environment.test.mjs:162 → 读取环境变量配置 (11 处)<br>  - test/live-generate-e2e.mjs:17 → 读取环境变量配置 (3 处)<br>  ... 共 33 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - test/blind-pe.mjs:757 → 深层目录穿越 (2 处)<br>  - test/boards.test.mjs:380 → 深层目录穿越 (6 处)<br>  - test/dev/preview/frontend.mjs:12 → 深层目录穿越 (4 处)<br>  - lib/index.js:62 → 读取用户主目录 (7 处)<br>  - src/config-defaults.ts:33 → 读取用户主目录 (4 处)<br>  ... 共 6 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ✅ 通过 | 未检测到命令执行调用 |
| 3.4 | 无命令注入风险 | 必查 | ✅ 通过 | 未检测到命令注入模式 |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - package.json:7 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - README.md:5 → 探测到 HTTP(S) 网络请求 (10 处)<br>  - design-qa.md:131 → 探测到 HTTP(S) 网络请求 (4 处)<br>  - SECURITY.md:13 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - THIRD-PARTY/README.md:10 → 探测到 HTTP(S) 网络请求 (1 处)<br>涉及的域名: 127.0.0.1, 192.168.1.5, 192.168.1.7, evil.example, fake, fake-comfy, fake-comfy-v2, genshin.hoyoverse.com, github.com, hf-mirror.com (+9 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - THIRD-PARTY/dsh-image-gen/LICENSE:149 → 挖矿相关 (1 处)<br>  - refs/MOSS-Image/LICENSE:150 → 挖矿相关 (1 处)<br>  - lib/client.js:21394 → 挖矿相关 (1 处) |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - tsdown.client.config.ts:161 → 读取环境变量 API Key/凭证 (3 处)<br>  - SECURITY.md:34 → 敏感凭证读取 (1 处)<br>  - test/comfyui-e2e.test.mjs:546 → API Key / Token 读取 (2 处)<br>  - test/surface.test.mjs:67 → API Key / Token 读取 (2 处)<br>  - test/boards.test.mjs:206 → 敏感凭证读取 (2 处)<br>  ... 共 45 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - test/environment.test.mjs:95 → 写入配置文件 (2 处)<br>  - test/dev/preview/settings-shot.mjs:257 → 写入配置文件 (1 处) — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - test/blind-pe.test.mjs:195 → new Function() 任意代码执行 (1 处)<br>  - test/blind-score-check.mjs:87 → new Function() 任意代码执行 (1 处)<br>  - test/harness.mjs:484 → new Function() 任意代码执行 (1 处) |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 12 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - test/model-profiles.test.mjs:136 → 开启监听端口 (1 处)<br>  - test/blind-turbo.mjs:98 → 定时任务 (1 处)<br>  - test/blind-turbo.mjs:35 → 进程控制 (1 处)<br>  - test/comfyui-e2e.test.mjs:181 → 开启监听端口 (2 处)<br>  - test/edit-e2e.test.mjs:175 → 开启监听端口 (1 处)<br>  ... 共 58 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - test/model-profiles.test.mjs:418 → 云存储上传 (8 处)<br>  - test/comfyui-e2e.test.mjs:88 → multipart 上传 (3 处)<br>  - test/comfyui-e2e.test.mjs:88 → 云存储上传 (13 处)<br>  - test/edit-e2e.test.mjs:6 → multipart 上传 (5 处)<br>  - test/edit-e2e.test.mjs:6 → 云存储上传 (36 处)<br>  ... 共 24 处 — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 总依赖数: 10. repo: 0 deps + 10 devDeps |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 84091, 注释行: 18853 (22.4%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 1 个, 例如: test |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - test/blind-turbo.mjs:160 → 明文写入敏感信息 (1 处)<br>  - test/studio.test.mjs:4616 → 硬编码敏感信息 (1 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - design-qa.md:101 → 读取 git 历史 (1 处)<br>  - .github/workflows/ci.yml:68 → 读取 git 历史 (1 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (36 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ⚠️  需人工复核 | 未发现一键清理功能, 需确认是否有数据清理机制 |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - refs/MOSS-Image/skills/moss-image-prompt-enhancer/scripts/compile_prompt.py:1 → 修改系统目录 (1 处)<br>  - lib/client.js:18847 → 修改系统目录 (1 处)<br>  - lib/client.js:18998 → Windows 系统配置修改 (3 处)<br>  - lib/index.js:3161 → 修改系统目录 (2 处)<br>  - src/studio-prompt.ts:488 → 修改系统目录 (1 处)<br>  ... 共 7 处 |
| 6.3 | 支持沙箱运行 | 必查 | ⚠️  需人工复核 | 未在文档/配置中检测到沙箱支持声明, 需确认 |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (6 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 7 天; 提交总数: 138 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ⚠️  需人工复核 | 有文档但缺少: CHANGELOG |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 1, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-image-forge |
| 校验 URL | https://github.com/Demerier/dsh-image-forge |
| 必查项通过率 | 15/33 (45%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-02 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
