# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/Doya16/dsh-aemeath
- **校验时间**: 2026-12-04 00:24:22
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 19 | 10 | 4 |
| 🟡 推荐 | 14 | 6 | 8 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2022-10-03 (1523 天前); 公开仓库数: 21; 粉丝数: 1 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 838; 包名: dsh-aemeath; 描述: 《鸣潮》爱弥斯陪你使用 DeepSeek Harness：任务进行时换表情（鸭牌、雾雪、Stephen 三套表情预设），完成后用她的声音和字幕回应；可以摸摸头、 — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - desktop/resources/emoji-index.json:1 → 欺诈行为 (1 处)<br>  - desktop/assets/originals/st-paused.gif:3551 → 盗版/侵权 (1 处) |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (2): v1.0.1, v1.0.0; package.json version: 1.0.1; GitHub Releases (2): v1.0.1, v1.0.0 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ✅ 通过 | engines: {"node": ">=22", "dsh": ">=0.2.1-rc.5 <0.3.0"} |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}, "client": {"platform": "web", "inject": ["@deepseek-ai/d; Cordis 配置文件: cordis.patch.yml<br>  - desktop/tests/test_program_cleanup.py:120 → Monkey patch / prototype pollution<br>  - desktop/tests/test_float_style.py:86 → Monkey patch / prototype pollution<br>  - desktop/tests/test_settings_controls.py:50 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ✅ 通过 | try/catch: 42 处, 函数: 225 个, 比例: 18.7% |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: test/desktop.test.js; 发现清理逻辑: lib/desktop.js; 发现清理逻辑: lib/index.js |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - tools/verify-npm-source.mjs:63 → 读取环境变量配置 (1 处)<br>  - test/desktop.test.js:56 → 读取环境变量配置 (2 处)<br>  - desktop/assets/originals/st-idle.gif:1153 → 读取环境变量配置 (1 处)<br>  - desktop/tools/verify_portable.py:10 → 读取环境变量配置 (1 处)<br>  - desktop/tools/build_portable.py:25 → 读取环境变量配置 (1 处)<br>  ... 共 16 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - test/desktop.test.js:61 → 深层目录穿越 (1 处)<br>  - desktop/tests/test_lifecycle_sources.py:74 → 深层目录穿越 (1 处)<br>  - lib/index.js:48 → 读取用户主目录 (1 处)<br>  - docs/authorization/README.md:13 → 深层目录穿越 (1 处) — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ⚠️  需人工复核 | 检测到命令执行:<br>  - tools/verify-npm-release.py:50 → Python subprocess (1 处)<br>  - desktop/tools/make_voice_repair.py:23 → Python subprocess (2 处)<br>  - desktop/tools/verify_portable.py:17 → Python subprocess (1 处)<br>  - desktop/tools/build_portable.py:18 → Python subprocess (6 处)<br>  - desktop/tools/import_aemeath_assets.py:97 → Python subprocess (2 处)<br>  ... 共 13 处<br>⚠️ 检测到可能存在命令白名单机制, 需人工确认 |
| 3.4 | 无命令注入风险 | 必查 | ✅ 通过 | 未检测到命令注入模式 |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - CREDITS.txt:3 → 探测到 HTTP(S) 网络请求 (73 处)<br>  - package.json:6 → 探测到 HTTP(S) 网络请求 (4 处)<br>  - runtime-manifest.json:5 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - README.md:8 → 探测到 HTTP(S) 网络请求 (79 处)<br>  - README.en.md:8 → 探测到 HTTP(S) 网络请求 (79 处)<br>涉及的域名: 127.0.0.1, api-docs.deepseek.com, api.github.com, elsewhere.example, emoji.wuwa.games, example.org, gh-proxy.org, github.com, img.shields.io, jingxuan.douyin.com (+11 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - desktop/assets/originals/yp-drop.gif:6864 → DDoS 攻击 (1 处)<br>  - desktop/assets/originals/st-paused.gif:19587 → DDoS 攻击 (1 处)<br>  - desktop/licenses/FFmpeg-GPL-3.0.txt:300 → 挖矿相关 (1 处)<br>  - desktop/defaults/audio/爱弥斯语音/090-状态未更新1.ogg:119 → DDoS 攻击 (1 处) |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - tools/verify-npm-source.mjs:63 → 读取环境变量 API Key/凭证 (1 处)<br>  - tools/package-runtime.py:27 → 敏感凭证读取 (1 处)<br>  - test/state.test.js:10 → 敏感凭证读取 (8 处)<br>  - test/desktop.test.js:61 → 敏感凭证读取 (1 处)<br>  - desktop/licenses/FFmpeg-GPL-3.0.txt:340 → 敏感凭证读取 (1 处)<br>  ... 共 13 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ✅ 通过 | 未检测到明显的全局配置修改模式 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ✅ 通过 | 未检测到混淆代码模式 |
| 4.2 | 无 eval/vm/new Function | 必查 | ✅ 通过 | 未检测到危险 API 调用 |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 0 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - test/entry-preferences.test.js:74 → 开启监听端口 (1 处)<br>  - test/desktop.test.js:69 → 开启监听端口 (1 处)<br>  - desktop/fonts/ZCOOLKuaiLe-Regular.ttf:3103 → 临时文件操作 (1 处)<br>  - desktop/aemeath_pet/previews.py:25 → 定时任务 (1 处)<br>  - desktop/aemeath_pet/pcm_player.py:46 → 定时任务 (1 处)<br>  ... 共 13 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ✅ 通过 | 未检测到文件窃取/静默上传模式 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 无第三方依赖 |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 12227, 注释行: 189 (1.5%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 8 个, 例如: test |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - test/state.test.js:67 → 硬编码敏感信息 (1 处)<br>  - test/client-entry.test.js:33 → 硬编码敏感信息 (1 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ✅ 通过 | 未检测到明显的未授权读取模式 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (1 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ⚠️  需人工复核 | 未发现一键清理功能, 需确认是否有数据清理机制 |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ✅ 通过 | 未检测到系统配置修改/开机自启逻辑 |
| 6.3 | 支持沙箱运行 | 必查 | ⚠️  需人工复核 | 未在文档/配置中检测到沙箱支持声明, 需确认 |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (7 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 0 天; 提交总数: 13 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ⚠️  需人工复核 | 有文档但缺少: CHANGELOG |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 2, Forks: 2, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-aemeath |
| 校验 URL | https://github.com/Doya16/dsh-aemeath |
| 必查项通过率 | 19/33 (58%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-04 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
