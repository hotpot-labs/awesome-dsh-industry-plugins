# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/4zhmv6zvj2-afk/essay-writer
- **校验时间**: 2026-12-24 05:21:34
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 14 | 11 | 8 |
| 🟡 推荐 | 14 | 7 | 7 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2026-05-31 (206 天前); 公开仓库数: 3; 粉丝数: 0 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: Apache-2.0 (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 3776; 包名: dsh-essay-writer; 描述: Go from an assignment to a Harvard or APA Word (.docx) essay: research and downl — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - tests/test_vnext_e2e_angry_paths.py:1086 → 欺诈行为 (3 处)<br>  - tests/fixtures/runs/okavango-brief-v1/Essay-writer/PHIL5001HK/versions/1/search-results.json:38 → 盗版/侵权 (6 处)<br>  - tests/fixtures/runs/okavango-brief-v1/Essay-writer/PHIL5001HK/versions/1/.drafts/essay.search/f81f5be64273fb09c09888924bf6e6f2306050de07c30631bcacabc3d918864e.json:51 → 盗版/侵权 (6 处)<br>  - tests/fixtures/runs/okavango-brief-v1/uploads/PHIL5001HK/abstract-10-1002-wat2-1672.md:3 → 盗版/侵权 (1 处)<br>  - tests/fixtures/runs/okavango-brief-v1/uploads/PHIL5001HK/abstract-10-1038-s43247-024-01291-0.md:3 → 盗版/侵权 (2 处) |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (20): v0.20.1, v0.20.0, v0.19.4, v0.19.3, v0.19.2; package.json version: 0.20.1; GitHub Releases (5): v0.20.1, v0.20.0, v0.19.4, v0.19.3, v0.19.2 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | engines: {"node": "^22.19.0 \|\| >=24.0.0", "dsh": ">=0.3.0-rc.2"} |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}, "client": {"platform": "web", "inject": ["@deepseek-ai/d; Cordis 配置文件: publish-dsh-npm.yml<br>  - CHANGELOG.md:833 → Monkey patch / prototype pollution<br>  - tests/test_render_word.py:395 → Monkey patch / prototype pollution<br>  - tests/test_python_bootstrap.py:129 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ✅ 通过 | try/catch: 240 处, 函数: 1219 个, 比例: 19.7% |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: tests/dsh_bridge.test.mjs; 发现清理逻辑: src/essay_writer/install/dsh_plugin/assets/client.cjs |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - .gitignore:39 → 读取环境变量配置 (3 处)<br>  - .gitignore:46 → 读取 SSH 私钥 (2 处)<br>  - .env.example:1 → 读取环境变量配置 (1 处)<br>  - MANIFEST.in:34 → 读取环境变量配置 (1 处)<br>  - tools/normalize_sdist.py:69 → 读取环境变量配置 (1 处)<br>  ... 共 88 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - tools/dsh-types/dsh-bridge.d.ts:87 → 读取用户主目录 (1 处)<br>  - tests/test_windows_bootstrap_and_wheel.py:201 → 深层目录穿越 (1 处)<br>  - tests/test_tier1_two_registry_check_badge.py:335 → 深层目录穿越 (2 处)<br>  - tests/test_property_parsers_and_guards.py:203 → 深层目录穿越 (1 处)<br>  - tests/test_vnext_real_pdf_harvard_and_gates.py:137 → 深层目录穿越 (1 处)<br>  ... 共 18 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ⚠️  需人工复核 | 检测到命令执行:<br>  - tools/normalize_sdist.py:79 → Python subprocess (1 处)<br>  - tools/reproducible_build.py:52 → Python subprocess (1 处)<br>  - tools/check_repo_hygiene.py:73 → Python subprocess (2 处)<br>  - tools/release_acceptance.py:96 → Python subprocess (7 处)<br>  - tools/run_gates.py:77 → Python subprocess (1 处)<br>  ... 共 37 处<br>⚠️ 检测到可能存在命令白名单机制, 需人工确认 |
| 3.4 | 无命令注入风险 | 必查 | ✅ 通过 | 未检测到命令注入模式 |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - package.json:8 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - bootstrap.ps1:26 → 探测到 HTTP(S) 网络请求 (2 处)<br>  - README.md:4 → 探测到 HTTP(S) 网络请求 (25 处)<br>  - server.json:2 → 探测到 HTTP(S) 网络请求 (3 处)<br>  - glama.json:2 → 探测到 HTTP(S) 网络请求 (1 处)<br>涉及的域名: -rf.example, ..., 0.0.0.0, 012.0.0.1, 0177.0.0.1, 0x7f000001, 1.1.1.1, 10.0.0.1, 10.1.2.3, 127.0.0.1 (+224 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - ARCHITECTURE.md:12 → 挖矿相关 (1 处)<br>  - CHANGELOG.md:213 → 挖矿相关 (1 处)<br>  - LICENSE:150 → 挖矿相关 (1 处)<br>  - tools/doc_templates/workflow.md:31 → 挖矿相关 (1 处)<br>  - tests/test_claim_audit_cache.py:1645 → 挖矿相关 (1 处)<br>  ... 共 68 处 |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - .gitignore:38 → 敏感凭证读取 (3 处)<br>  - bootstrap.ps1:56 → API Key / Token 读取 (1 处)<br>  - .env.example:6 → API Key / Token 读取 (1 处)<br>  - .env.example:3 → 敏感凭证读取 (1 处)<br>  - README.md:182 → 敏感凭证读取 (3 处)<br>  ... 共 253 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ✅ 通过 | 未检测到明显的全局配置修改模式 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ❌ 不通过 | 检测到潜在混淆代码:<br>  - .github/workflows/publish-pypi.yml:480 → 连续十六进制转义 (混淆) (1 处)<br>  - tests/test_claim_audit_cache.py:487 → 连续十六进制转义 (混淆) (3 处)<br>  - tests/test_vnext_rollforward_popup_and_upload.py:2049 → 连续十六进制转义 (混淆) (2 处)<br>  - tests/test_claim_audit_visual_lane.py:79 → 连续十六进制转义 (混淆) (8 处)<br>  - tests/test_voice_profile.py:513 → 连续十六进制转义 (混淆) (1 处)<br>  ... 共 39 处 |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - tests/test_essay_ui_sources.py:1775 → eval() 任意代码执行 (1 处)<br>  - tests/test_pin_audit.py:187 → eval() 任意代码执行 (2 处)<br>  - tests/dsh_bridge.test.mjs:492 → node:vm 任意代码执行 (1 处) |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 0 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - bootstrap.sh:306 → 临时文件操作 (1 处)<br>  - CHANGELOG.md:298 → 临时文件操作 (2 处)<br>  - .github/workflows/publish-dsh-npm.yml:380 → 文件读取 (1 处)<br>  - .github/workflows/publish-dsh-npm.yml:135 → 进程控制 (7 处)<br>  - tests/test_decision_model.py:1009 → 定时任务 (1 处)<br>  ... 共 37 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - .gitignore:77 → 云存储上传 (1 处)<br>  - GLOSSARY.md:44 → 云存储上传 (2 处)<br>  - README.md:102 → 云存储上传 (6 处)<br>  - ARCHITECTURE.md:60 → 云存储上传 (5 处)<br>  - CHANGELOG.md:103 → 云存储上传 (21 处)<br>  ... 共 208 处 — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 无第三方依赖 |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 371917, 注释行: 7524 (2.0%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 1 个, 例如: tests |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - tests/test_claim_audit_cache.py:2270 → 硬编码敏感信息 (1 处)<br>  - tests/test_vnext_mcp_surface.py:1749 → 硬编码敏感信息 (1 处)<br>  - tests/test_mac_keys_dialog.py:1265 → 硬编码敏感信息 (4 处)<br>  - tests/test_claim_audit_visual_lane.py:2055 → 硬编码敏感信息 (1 处)<br>  - tests/test_decision_model.py:1264 → 硬编码敏感信息 (7 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ⚠️  需人工复核 | 检测到潜在未授权读取:<br>  - README.md:348 → 读取 git 历史 (1 处)<br>  - tools/normalize_sdist.py:91 → 读取 git 历史 (1 处)<br>  - tools/reproducible_build.py:5 → 读取 git 历史 (1 处)<br>  - .github/workflows/publish-dsh-npm.yml:253 → 读取 git 历史 (2 处)<br>  - .github/workflows/ci.yml:225 → 读取 git 历史 (2 处) — 需人工判断是否在授权范围内 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (29 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (8 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - SECURITY.md:67 → 修改系统目录 (1 处)<br>  - THREAT-MODEL.md:120 → 修改系统目录 (1 处)<br>  - contracts/security-vectors.json:7 → 修改系统目录 (1 处)<br>  - tests/test_python_bootstrap.py:412 → 修改系统目录 (1 处)<br>  - tests/test_mac_keys_dialog.py:83 → 修改系统目录 (2 处)<br>  ... 共 43 处 |
| 6.3 | 支持沙箱运行 | 必查 | ✅ 通过 | 检测到沙箱支持声明: isolation, workspace |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (34 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 0 天; 提交总数: 2036 |
| 7.2 | 未标记停止维护 | 必查 | ❌ 不通过 | 文档中发现弃用标记: deprecated, archived |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ⚠️  需人工复核 | 有文档但缺少: 使用示例 |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 1, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | essay-writer |
| 校验 URL | https://github.com/4zhmv6zvj2-afk/essay-writer |
| 必查项通过率 | 14/33 (42%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-24 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
