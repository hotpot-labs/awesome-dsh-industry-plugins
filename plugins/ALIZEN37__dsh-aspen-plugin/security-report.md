# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/ALIZEN37/dsh-aspen-plugin
- **校验时间**: 2026-11-29 06:17:33
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 14 | 9 | 10 |
| 🟡 推荐 | 14 | 6 | 7 | 1 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ✅ 通过 | 账号注册: 2024-12-26 (703 天前); 公开仓库数: 2; 粉丝数: 0 |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 434; 包名: dsh-aspen-plugin; 描述: Drive Aspen Plus V14 from DeepSeek Harness: open a .bkp case, run the simulation — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - deps/win32comext/mapi/emsabtags.py:342 → 盗版/侵权 (1 处)<br>  - deps/win32/win32security.pyd:577 → 盗版/侵权 (1 处)<br>  - deps/win32/lib/winerror.py:707 → 盗版/侵权 (3 处)<br>  - deps/win32/lib/win32con.py:3678 → 破解授权 (3 处)<br>  - deps/win32/lib/win32cryptcon.py:590 → 破解授权 (2 处)<br>  ... 共 6 处 |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ⚠️  需人工复核 | 无 git tag; package.json version: 0.1.0; 有版本号但无 git tag / release |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ❌ 不通过 | 未在 package.json 中发现 DSH/Cordis 依赖或 engines 字段 |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./cordis.patch.yml"}}; Cordis 配置文件: cordis.patch.yml<br>  - aspen_mcp_server.py:154 → Monkey patch / prototype pollution<br>  - aspen_engine.py:157 → Monkey patch / prototype pollution<br>  - deps/win32comext/adsi/__init__.py:47 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ⚠️  需人工复核 | try/catch: 2 处, 函数: 449 个, 比例: 0.4% — try/catch 覆盖比例较低 |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 未使用定时器, 无资源释放问题 |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - index.js:30 → 读取环境变量配置 (4 处)<br>  - deps/win32comext/shell/test/testSHFileOperation.py:8 → 读取环境变量配置 (2 处)<br>  - deps/win32comext/shell/demos/IShellLinkDataList.py:16 → 读取环境变量配置 (1 处)<br>  - deps/win32comext/axdebug/util.py:15 → 读取环境变量配置 (1 处)<br>  - deps/win32comext/axdebug/adb.py:21 → 读取环境变量配置 (1 处)<br>  ... 共 25 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - deps/win32comext/mapi/NOTICE.md:6 → 深层目录穿越 (1 处)<br>  - deps/win32comext/directsound/test/ds_test.py:307 → 深层目录穿越 (1 处)<br>  - deps/win32comext/axscript/demos/client/ie/demo_check.htm:26 → 深层目录穿越 (1 处)<br>  - deps/win32comext/axscript/demos/client/ie/mousetrack.htm:8 → 深层目录穿越 (2 处)<br>  - deps/win32com/HTML/docindex.html:22 → 深层目录穿越 (1 处)<br>  ... 共 10 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ❌ 不通过 | 检测到命令执行:<br>  - deps/win32com/test/pippo_server.py:51 → os.system 命令执行 (1 处)<br>  - deps/win32com/test/util.py:82 → os.system 命令执行 (2 处)<br>  - deps/bin/pywin32_testall.py:25 → Python subprocess (1 处)<br>  - deps/win32/test/testall.py:92 → Python subprocess (1 处)<br>  - deps/win32/Demos/EvtFormatMessage.py:74 → Python subprocess (2 处)<br>  ... 共 9 处 |
| 3.4 | 无命令注入风险 | 必查 | ❌ 不通过 | 检测到命令注入风险:<br>  - deps/win32com/test/GenTestScripts.py:42 → 命令字符串拼接变量 (注入风险) (1 处)<br>  - deps/win32com/test/GenTestScripts.py:42 → exec 命令拼接 (1 处)<br>  - deps/pythonwin/pywin/framework/intpyapp.py:397 → exec 命令拼接 (1 处)<br>  - deps/pythonwin/pywin/framework/toolmenu.py:127 → 命令字符串拼接变量 (注入风险) (1 处)<br>  - deps/pythonwin/pywin/Demos/cmdserver.py:80 → exec 命令拼接 (1 处) |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - deps/win32comext/shell/demos/IUniformResourceLocator.py:37 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - deps/win32comext/shell/demos/IActiveDesktop.py:6 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - deps/win32comext/shell/demos/servers/folder_view.py:2 → 探测到 HTTP(S) 网络请求 (2 处)<br>  - deps/win32comext/shell/demos/servers/empty_volume_cache.py:2 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - deps/win32comext/shell/demos/servers/column_provider.py:49 → 探测到 HTTP(S) 网络请求 (2 处)<br>涉及的域名: 192.168.0.1, blogs.msdn.com, cspages.ucalgary.ca, docs.python.org, download.adobe.com, github.com, learn.microsoft.com, localhost, msdn.microsoft.com, msdn2.microsoft.com (+21 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - deps/win32/lib/win32inetcon.py:163 → 代理/隧道 (2 处)<br>  - deps/pythonwin/pywin/idle/PyParse.py:246 → 挖矿相关 (1 处) |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - index.js:30 → 读取环境变量 API Key/凭证 (4 处)<br>  - deps/win32comext/mapi/emsabtags.py:130 → 敏感凭证读取 (5 处)<br>  - deps/win32comext/mapi/mapi.pyd:938 → 敏感凭证读取 (7 处)<br>  - deps/win32comext/internet/internet.pyd:312 → 敏感凭证读取 (1 处)<br>  - deps/win32comext/internet/inetcon.py:179 → 敏感凭证读取 (5 处)<br>  ... 共 53 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ✅ 通过 | 未检测到明显的全局配置修改模式 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ❌ 不通过 | 检测到潜在混淆代码:<br>  - deps/win32/test/test_win32api.py:103 → 连续十六进制转义 (混淆) (3 处)<br>  - deps/win32/lib/ntsecuritycon.py:476 → 连续十六进制转义 (混淆) (55 处)<br>  - deps/adodbapi/test/adodbapitest.py:439 → 连续十六进制转义 (混淆) (1 处)<br>  - deps/comtypes/test/test_shelllink.py:88 → 连续十六进制转义 (混淆) (2 处)<br>  - deps/comtypes/test/test_viewobject.py:80 → 连续十六进制转义 (混淆) (1 处)<br>  ... 共 6 处 |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - deps/win32comext/axdebug/expressions.py:54 → eval() 任意代码执行 (2 处)<br>  - deps/win32comext/axscript/client/framework.py:1174 → eval() 任意代码执行 (2 处)<br>  - deps/win32comext/axscript/demos/client/asp/CreateObject.asp:14 → eval() 任意代码执行 (1 处)<br>  - deps/win32com/servers/interp.py:33 → eval() 任意代码执行 (2 处)<br>  - deps/win32com/test/testGIT.py:33 → eval() 任意代码执行 (3 处)<br>  ... 共 35 处 |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 0 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ✅ 通过 | 未检测到明显的后门/隐藏逻辑模式 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - deps/win32comext/mapi/mapi.pyd:939 → 云存储上传 (1 处)<br>  - deps/win32comext/bits/bits.pyd:194 → 云存储上传 (2 处)<br>  - deps/pywin32-312.dist-info/METADATA:206 → 云存储上传 (5 处)<br>  - deps/win32/lib/winerror.py:4862 → 云存储上传 (4 处) — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 无第三方依赖 |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 147952, 注释行: 11558 (7.8%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 12 个, 例如: test |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - deps/win32/Demos/security/GetTokenInformation.py:90 → 硬编码敏感信息 (1 处)<br>  - deps/win32/lib/win32rcparser.py:264 → 硬编码敏感信息 (1 处)<br>  - deps/win32/lib/rasutil.py:13 → 硬编码敏感信息 (1 处)<br>  - deps/win32/lib/win32serviceutil.py:711 → 硬编码敏感信息 (1 处)<br>  - deps/win32/lib/win32cryptcon.py:531 → 硬编码敏感信息 (1 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ✅ 通过 | 未检测到明显的未授权读取模式 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (61 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (13 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - aspen_mcp_server.py:1 → 修改系统目录 (1 处)<br>  - deps/win32comext/shell/demos/servers/copy_hook.py:84 → 修改系统目录 (1 处)<br>  - deps/win32comext/mapi/demos/mapisend.py:1 → 修改系统目录 (1 处)<br>  - deps/bin/pywin32_testall.exe:541 → 修改系统目录 (1 处)<br>  - deps/bin/clear_comtypes_cache.exe:541 → 修改系统目录 (1 处)<br>  ... 共 14 处 |
| 6.3 | 支持沙箱运行 | 必查 | ✅ 通过 | 检测到沙箱支持声明: sandbox, workspace |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (21 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 3 天; 提交总数: 2 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ❌ 不通过 | 缺少文档: CHANGELOG, 配置说明, 使用示例 |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 0, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-aspen-plugin |
| 校验 URL | https://github.com/ALIZEN37/dsh-aspen-plugin |
| 必查项通过率 | 14/33 (42%) |
| 推荐项满足率 | 13/14 (约 93%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-11-29 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
