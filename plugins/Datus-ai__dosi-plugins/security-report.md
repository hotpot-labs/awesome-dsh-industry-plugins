# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/Datus-ai/dosi-plugins
- **校验时间**: 2026-12-27 04:57:11
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 19 | 9 | 5 |
| 🟡 推荐 | 14 | 7 | 7 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2025-03-21 (645 天前); 公开仓库数: 17; 粉丝数: 53 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: Apache-2.0 (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 2974; 包名: dsh-plugin-dosi; 描述: Dosi semantic layer for DeepSeek Harness: connect a warehouse, build an Apache O — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - skills/datus-semantichub/references/explore-metrics.md:63 → 绕过权限限制 (1 处) |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (1): v0.2.0; package.json version: 0.2.0; GitHub Releases (1): v0.2.0 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | engines: {"dsh": ">=0.2.1-rc.2 <0.5.0"} |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./dsh/cordis.patch.yml"}, "client": {"platform": "web", "inject": ["@deepseek-<br>  - tests/dsh_model_loading.mjs:67 → Monkey patch / prototype pollution<br>  - tests/test_semantic_hub_files.py:43 → Monkey patch / prototype pollution<br>  - tests/test_hub_doctor.py:28 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ✅ 通过 | try/catch: 45 处, 函数: 449 个, 比例: 10.0% |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: tests/dsh_page.mjs |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - agent-install.md:33 → 读取环境变量配置 (1 处)<br>  - README.md:140 → 读取环境变量配置 (5 处)<br>  - README.zh-CN.md:128 → 读取环境变量配置 (5 处)<br>  - agents/dosi-ontologist.md:19 → 读取环境变量配置 (2 处)<br>  - agents/dosi-modeler.md:21 → 读取环境变量配置 (2 处)<br>  ... 共 34 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - skills/datus-semantichub/references/preflight.md:34 → 深层目录穿越 (1 处)<br>  - skills/dosi-model/references/metric-lifecycle.md:20 → 深层目录穿越 (1 处)<br>  - dsh/index.mjs:94 → 读取用户主目录 (1 处)<br>  - dsh/page.mjs:67 → 读取用户主目录 (1 处)<br>  - dsh/studio.mjs:16 → 读取用户主目录 (1 处) — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ❌ 不通过 | 检测到命令执行:<br>  - hooks/model-upgrade.py:41 → Python subprocess (2 处)<br>  - hooks/model-state.py:166 → Python subprocess (2 处)<br>  - tests/fill_derived.py:87 → Python subprocess (1 处)<br>  - tests/test_semantic_hub_files.py:142 → Python subprocess (1 处)<br>  - tests/model_loading.py:45 → Python subprocess (3 处)<br>  ... 共 11 处 |
| 3.4 | 无命令注入风险 | 必查 | ✅ 通过 | 未检测到命令注入模式 |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - agent-install.md:6 → 探测到 HTTP(S) 网络请求 (8 处)<br>  - package.json:5 → 探测到 HTTP(S) 网络请求 (2 处)<br>  - README.md:5 → 探测到 HTTP(S) 网络请求 (14 处)<br>  - README.zh-CN.md:5 → 探测到 HTTP(S) 网络请求 (14 处)<br>  - LICENSE:3 → 探测到 HTTP(S) 网络请求 (2 处)<br>涉及的域名: 127.0.0.1, EXAMPLE.ORG, a..b, chatgpt.com, claude.ai, datus.example.com, dosi.datus.ai, example.org, foreign.invalid, github.com (+9 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - LICENSE:149 → 挖矿相关 (1 处) |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - agent-install.md:32 → 敏感凭证读取 (1 处)<br>  - README.md:278 → 敏感凭证读取 (9 处)<br>  - README.zh-CN.md:240 → 敏感凭证读取 (2 处)<br>  - agents/dosi-ontologist.md:19 → 敏感凭证读取 (1 处)<br>  - agents/dosi-modeler.md:21 → 敏感凭证读取 (1 处)<br>  ... 共 41 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - tests/dsh_lab.mjs:51 → 写入配置文件 (1 处) — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ✅ 通过 | 未检测到危险 API 调用 |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 0 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - hooks/register.tsx:144 → 临时文件操作 (1 处)<br>  - hooks/allow-dosi.sh:50 → 临时文件操作 (1 处)<br>  - hooks/validate-on-edit.sh:50 → 临时文件操作 (1 处)<br>  - tests/dsh_page.mjs:167 → 定时任务 (2 处)<br>  - tests/dsh_page.mjs:175 → 进程控制 (2 处)<br>  ... 共 13 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - README.md:349 → 云存储上传 (1 处)<br>  - tests/test_semantic_hub_files.py:192 → 云存储上传 (5 处)<br>  - skills/datus-semantichub/SKILL.md:25 → 云存储上传 (4 处)<br>  - skills/datus-semantichub/scripts/transfer.py:202 → 云存储上传 (3 处)<br>  - skills/datus-semantichub/scripts/push.py:1 → 云存储上传 (4 处)<br>  ... 共 9 处 — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 无第三方依赖 |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 5316, 注释行: 301 (5.7%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 1 个, 例如: tests |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ✅ 通过 | 检测到网络请求, 但 README 中有数据上传说明, 需确认 |
| 5.2 | 数据上报透明 | 必查 | ✅ 通过 | README 中包含数据上报说明: telemetry |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - tests/model_loading.py:35 → 从环境变量获取敏感信息 (1 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ✅ 通过 | 未检测到明显的未授权读取模式 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (2 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (5 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - hooks/model-upgrade.py:1 → 修改系统目录 (1 处)<br>  - hooks/lib.sh:114 → 修改系统目录 (2 处)<br>  - hooks/model-state.py:1 → 修改系统目录 (1 处)<br>  - tests/dsh_lab.mjs:33 → 修改系统目录 (1 处)<br>  - tests/test_hub_doctor.py:27 → 修改系统目录 (2 处)<br>  ... 共 12 处 |
| 6.3 | 支持沙箱运行 | 必查 | ✅ 通过 | 检测到沙箱支持声明: sandbox, workspace |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (4 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 0 天; 提交总数: 59 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ⚠️  需人工复核 | 有文档但缺少: CHANGELOG |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 4, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dosi-plugins |
| 校验 URL | https://github.com/Datus-ai/dosi-plugins |
| 必查项通过率 | 19/33 (58%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-27 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
