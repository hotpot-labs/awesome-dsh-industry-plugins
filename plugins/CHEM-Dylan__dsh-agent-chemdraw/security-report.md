# DSH 插件安全自动化校验报告

- **校验对象**: https://github.com/CHEM-Dylan/dsh-agent-chemdraw
- **校验时间**: 2026-12-27 04:54:21
- **校验方式**: 自动化静态分析 + GitHub API

## 检查结果统计

| 类型 | 总数 | 通过 | 需人工复核 | 不通过 |
| :--- | :---: | :---: | :---: | :---: |
| 🔴 必查 | 33 | 11 | 14 | 8 |
| 🟡 推荐 | 14 | 8 | 6 | 0 |

## 自动判定结果

> 🔴 **该插件存在必查项不通过, 自动判定为黑名单 (禁止使用)**


## 一、基础准入审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 1.1 | 源码托管于公开可追溯平台 | 必查 | ✅ 通过 | ✅ 仓库公开; 默认分支: main |
| 1.2 | 发布账号非匿名一次性账号 | 必查 | ⚠️  需人工复核 | 账号注册: 2026-12-08 (18 天前); 公开仓库数: 2; 粉丝数: 0; ⚠️ 账号注册不足 30 天 (18 天) |
| 1.3 | 开源协议与 MIT 兼容 | 必查 | ✅ 通过 | 许可证: MIT (来自 LICENSE) |
| 1.4 | 核心功能与 README 描述一致 | 必查 | ✅ 通过 | README 字数: 556; 包名: dsh-agent-chemdraw; 描述: Chemical structure and reaction drawing board for DeepSeek Harness conversations — README 包含功能/使用说明 |
| 1.5 | 不违反法律法规 | 必查 | ❌ 不通过 | 检测到潜在违规模式:<br>  - src/assets/static/js/127.79e62b30.chunk.js:2 → 盗版/侵权 (2 处)<br>  - src/rdkit/rdkit.libs/brotlicommon-bce24708cb961ca8f2c07ca62415aa66.dll:267 → 盗版/侵权 (2 处)<br>  - src/rdkit/numpy/f2py/crackfortran.py:2037 → 破解授权 (4 处)<br>  - src/rdkit/numpy/f2py/crackfortran.pyi:188 → 破解授权 (2 处) |
| 1.6 | 有明确的版本号与正式 Release | 推荐 | ✅ 通过 | Git tags (6): v1.5.0, v1.4.6, v1.4.5, v1.4.4, v1.4.3; package.json version: 1.5.0; GitHub Releases (5): v1.5.0, v1.4.6, v1.4.5, v1.4.4, v1.4.3 |


## 二、技术规范审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 2.1 | 明确标注支持的 DSH 版本范围 | 必查 | ❌ 不通过 | 未在 package.json 中发现 DSH/Cordis 依赖或 engines 字段 |
| 2.2 | 遵循 Cordis 插件开发规范 | 必查 | ⚠️  需人工复核 | dsh 配置: {"bundle": {"patch": "./src/cordis.patch.yml"}, "client": {"platform": "web", "immediately": true, "<br>  - src/assets/static/js/3Dmol-min.js:2 → Monkey patch / prototype pollution<br>  - src/assets/static/js/63.a5b94e57.chunk.js:1 → Monkey patch / prototype pollution<br>  - src/assets/static/js/622.509b9e45.chunk.js:1 → Monkey patch / prototype pollution — 发现潜在 hack 模式, 需人工确认 |
| 2.3 | 具备异常捕获机制 | 必查 | ⚠️  需人工复核 | try/catch: 425 处, 函数: 6916 个, 比例: 6.1% — try/catch 覆盖比例较低 |
| 2.4 | 卸载后完整释放资源 | 必查 | ✅ 通过 | 发现清理逻辑: src/assets/static/js/806.ffc47a2f.chunk.js; 发现清理逻辑: src/assets/static/js/3Dmol-min.js; 发现清理逻辑: src/assets/static/js/jquery.min.js |
| 2.5 | 初始化耗时 ≤ 500ms | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.6 | 空闲内存 ≤ 50MB, 无异常 CPU | 推荐 | ⚠️  需人工复核 | 静态分析无法测量, 需在运行环境中实测 |
| 2.7 | 与官方/主流插件无功能冲突 | 推荐 | ⚠️  需人工复核 | 需人工比对 DSH 官方插件及主流社区插件 |


## 三、权限安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 3.1 | 文件系统权限最小化 | 必查 | ❌ 不通过 | 检测到敏感路径访问:<br>  - .gitignore:10 → 读取环境变量配置 (3 处)<br>  - .gitignore:24 → 读取凭证文件 (1 处)<br>  - src/index.js:168 → 读取环境变量配置 (3 处)<br>  - src/assets/static/js/3Dmol-min.js:2 → 读取环境变量配置 (9 处)<br>  - src/assets/static/js/622.509b9e45.chunk.js:1 → 读取浏览器 Cookie/本地存储 (5 处)<br>  ... 共 30 处 |
| 3.2 | 无全局文件读写 | 必查 | ⚠️  需人工复核 | 检测到全局文件访问:<br>  - src/index.js:126 → 读取用户主目录 (2 处)<br>  - src/assets/static/js/806.ffc47a2f.chunk.js:1 → 深层目录穿越 (1 处)<br>  - src/rdkit/numpy/f2py/f2py2e.py:445 → 深层目录穿越 (1 处)<br>  - src/rdkit/numpy/f2py/tests/util.py:133 → 全局文件匹配 (1 处)<br>  - src/rdkit/numpy/random/_examples/numba/extending_distributions.py:15 → 深层目录穿越 (2 处)<br>  ... 共 9 处 — 需人工判断是否有业务必要性 |
| 3.3 | 无无限制系统命令执行 | 必查 | ⚠️  需人工复核 | 检测到命令执行:<br>  - src/rdkit/PIL/EpsImagePlugin.py:65 → Python subprocess (2 处)<br>  - src/rdkit/PIL/ImageGrab.py:57 → Python subprocess (5 处)<br>  - src/rdkit/PIL/JpegImagePlugin.py:492 → Python subprocess (1 处)<br>  - src/rdkit/PIL/ImageShow.py:133 → Python subprocess (7 处)<br>  - src/rdkit/PIL/ImageShow.py:125 → os.system 命令执行 (1 处)<br>  ... 共 22 处<br>⚠️ 检测到可能存在命令白名单机制, 需人工确认 |
| 3.4 | 无命令注入风险 | 必查 | ✅ 通过 | 未检测到命令注入模式 |
| 3.5 | 对外网络请求域名明确 | 必查 | ⚠️  需人工复核 | 检测到网络请求:<br>  - package.json:8 → 探测到 HTTP(S) 网络请求 (1 处)<br>  - README.md:3 → 探测到 HTTP(S) 网络请求 (22 处)<br>  - CHANGELOG.md:3 → 探测到 HTTP(S) 网络请求 (2 处)<br>  - THIRD_PARTY_LICENSES.md:25 → 探测到 HTTP(S) 网络请求 (28 处)<br>  - src/client.js:124 → fetch 网络请求 (7 处)<br>涉及的域名: academic.oup.com, archive.org, bit.ly, bitbucket.org, bugs.ghostscript.com, bugs.python.org, cens.ioc.ee, chemrxiv.org, chromium.googlesource.com, code.activestate.com (+120 更多)<br>需人工确认每个网络请求的用途是否明确 |
| 3.6 | 无恶意网络逻辑 | 必查 | ❌ 不通过 | 检测到恶意网络模式:<br>  - THIRD_PARTY_LICENSES.md:233 → 挖矿相关 (1 处)<br>  - src/rdkit/rdkit-stubs/Chem/rdchem.pyi:2606 → 挖矿相关 (1 处)<br>  - src/rdkit/rdkit-stubs/Chem/Recap.pyi:79 → 挖矿相关 (1 处)<br>  - src/rdkit/rdkit-stubs/ML/SLT/Risk.pyi:14 → 挖矿相关 (1 处)<br>  - src/rdkit/rdkit.libs/brotlicommon-bce24708cb961ca8f2c07ca62415aa66.dll:150 → 挖矿相关 (2 处)<br>  ... 共 24 处 |
| 3.7 | 不读取敏感配置 | 必查 | ⚠️  需人工复核 | 检测到敏感配置读取:<br>  - .gitignore:18 → 敏感凭证读取 (5 处)<br>  - THIRD_PARTY_LICENSES.md:406 → 敏感凭证读取 (4 处)<br>  - .github/workflows/check.yml:29 → 敏感凭证读取 (2 处)<br>  - src/index.js:168 → 读取环境变量 API Key/凭证 (3 处)<br>  - src/index.js:32 → 敏感凭证读取 (3 处)<br>  ... 共 104 处 — 需人工判断是否读取的是当前会话上下文 |
| 3.8 | 不篡改全局配置 | 必查 | ⚠️  需人工复核 | 检测到配置修改:<br>  - src/assets/static/js/127.79e62b30.chunk.js:2 → 修改设置 (1 处) — 需人工判断是否涉及全局配置篡改 |


## 四、代码与依赖安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 4.1 | 无混淆代码 | 必查 | ❌ 不通过 | 检测到潜在混淆代码:<br>  - src/rdkit/PIL/WebPImagePlugin.py:47 → 连续十六进制转义 (混淆) (1 处)<br>  - src/rdkit/PIL/MpegImagePlugin.py:58 → 连续十六进制转义 (混淆) (1 处)<br>  - src/rdkit/PIL/TiffImagePlugin.py:595 → 连续十六进制转义 (混淆) (2 处)<br>  - src/rdkit/PIL/BmpImagePlugin.py:463 → 连续十六进制转义 (混淆) (1 处)<br>  - src/rdkit/PIL/McIdasImagePlugin.py:28 → 连续十六进制转义 (混淆) (2 处)<br>  ... 共 33 处 |
| 4.2 | 无 eval/vm/new Function | 必查 | ❌ 不通过 | 检测到危险 API:<br>  - src/assets/static/js/3Dmol-min.js:2 → eval() 任意代码执行 (1 处)<br>  - src/assets/static/js/127.79e62b30.chunk.js:2 → new Function() 任意代码执行 (3 处)<br>  - src/rdkit/PIL/Image.py:3791 → eval() 任意代码执行 (1 处)<br>  - src/rdkit/PIL/ImageMath.py:269 → eval() 任意代码执行 (2 处)<br>  - src/rdkit/numpy/f2py/crackfortran.py:1325 → eval() 任意代码执行 (9 处)<br>  ... 共 22 处 |
| 4.3 | npm audit 无高危漏洞 | 必查 | ⚠️  需人工复核 | npm 不可用, 无法执行 npm audit. 建议在具备 npm 的环境中运行 `npm audit` |
| 4.4 | 不使用废弃依赖 | 必查 | ✅ 通过 | 共检查 0 个依赖, 未发现已知废弃包 |
| 4.5 | 无隐藏后门 | 必查 | ⚠️  需人工复核 | 检测到潜在后门/隐藏逻辑:<br>  - src/popup.ps1:219 → 定时任务 (3 处)<br>  - src/client.js:1101 → 定时任务 (1 处)<br>  - src/index.js:364 → 定时任务 (2 处)<br>  - src/assets/3d.html:124 → 定时任务 (2 处)<br>  - src/assets/agent-popup.html:187 → 定时任务 (4 处)<br>  ... 共 38 处 — 需人工判断是否有恶意意图 |
| 4.6 | 无文件窃取/静默上传 | 必查 | ⚠️  需人工复核 | 检测到潜在文件窃取/上传模式:<br>  - src/assets/static/css/closable.dbef78a8.css:1 → 云存储上传 (1 处)<br>  - src/assets/static/css/popup.dbef78a8.css:1 → 云存储上传 (1 处)<br>  - src/assets/static/css/main.dbef78a8.css:1 → 云存储上传 (1 处)<br>  - src/assets/static/css/duo.e5bedf38.css:1 → 云存储上传 (1 处)<br>  - src/assets/static/js/622.509b9e45.chunk.js:917 → 云存储上传 (1 处)<br>  ... 共 7 处 — 需人工判断是否有恶意意图 |
| 4.7 | 依赖数量可控 | 推荐 | ✅ 通过 | 无第三方依赖 |
| 4.8 | 代码结构清晰 | 推荐 | ✅ 通过 | 总行数: 344374, 注释行: 25702 (7.5%) |
| 4.9 | 具备测试覆盖 | 推荐 | ✅ 通过 | 发现测试文件/目录: 18 个, 例如: tests |


## 五、数据安全与隐私审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 5.1 | 数据本地处理 | 必查 | ⚠️  需人工复核 | 检测到网络请求, 但未在 README 中发现数据上传说明 |
| 5.2 | 数据上报透明 | 必查 | ❌ 不通过 | 检测到网络请求但 README 中未说明数据上报内容、接收方、用途 |
| 5.3 | 敏感信息加密存储 | 必查 | ⚠️  需人工复核 | 检测到敏感信息存储:<br>  - src/client.js:108 → 明文写入敏感信息 (1 处)<br>  - src/assets/static/js/127.79e62b30.chunk.js:2 → 硬编码敏感信息 (2 处)<br>  - src/rdkit/rdkit-stubs/ML/Descriptors/CompoundDescriptors.pyi:277 → 硬编码敏感信息 (2 处)<br>  - src/rdkit/rdkit-stubs/ML/Data/DataUtils.pyi:117 → 硬编码敏感信息 (1 处)<br>  - src/rdkit/rdkit-stubs/Dbase/DbUtils.pyi:15 → 硬编码敏感信息 (5 处) — 需确认是否加密存储 |
| 5.4 | 无未授权读取 | 必查 | ✅ 通过 | 未检测到明显的未授权读取模式 |
| 5.5 | 关键操作有日志 | 推荐 | ✅ 通过 | 发现日志记录模式 (153 处) |
| 5.6 | 支持一键清理数据 | 推荐 | ✅ 通过 | 发现数据清理相关代码 (21 处) |


## 六、运行时安全审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 6.1 | 无需 root 权限 | 必查 | ✅ 通过 | 未检测到需要 root/sudo 的代码 |
| 6.2 | 不修改系统配置 | 必查 | ❌ 不通过 | 检测到系统配置修改:<br>  - src/bridge.py:1 → 修改系统目录 (1 处)<br>  - src/rdkit/rdkit-stubs/Chem/SimpleEnum/Enumerator.pyi:114 → 修改系统目录 (3 处)<br>  - src/rdkit/PIL/ImageFont.py:842 → 修改系统目录 (6 处)<br>  - src/rdkit/rdkit.libs/fontconfig-1-f08da6d5618afc518291a84c2c81548c.dll:1335 → 修改系统目录 (3 处)<br>  - src/rdkit/numpy/f2py/diagnose.py:1 → 修改系统目录 (1 处)<br>  ... 共 21 处 |
| 6.3 | 支持沙箱运行 | 必查 | ⚠️  需人工复核 | 未在文档/配置中检测到沙箱支持声明, 需确认 |
| 6.4 | 无内存泄漏 | 推荐 | ⚠️  需人工复核 | 需在运行环境中长时间测试 |
| 6.5 | 临时文件自动清理 | 推荐 | ✅ 通过 | 发现临时文件清理逻辑 (60 处) |


## 七、维护与社区审计

| 序号 | 检查项 | 类型 | 结果 | 详情 |
| :--- | :--- | :---: | :---: | :--- |
| 7.1 | 近 3 个月内有更新 | 必查 | ✅ 通过 | 最近提交距今: 0 天; 提交总数: 12 |
| 7.2 | 未标记停止维护 | 必查 | ✅ 通过 | 未发现停止维护/弃用声明 |
| 7.3 | 无大量未解决安全反馈 | 必查 | ✅ 通过 | 未发现公开安全问题 |
| 7.4 | 安全问题响应 ≤ 7 天 | 推荐 | ⚠️  需人工复核 | 需通过 GitHub Issues/PR 历史人工评估 |
| 7.5 | 完整文档 | 推荐 | ✅ 通过 | 文档齐全: README, CHANGELOG, 配置说明, 使用示例, 安装说明 |
| 7.6 | 有社区背书 | 推荐 | ⚠️  需人工复核 | Stars: 1, Forks: 0, Watchers: 0 — 社区背书不足, 需人工判断 |


## 审计结论

| 项目 | 内容 |
| :--- | :--- |
| 插件名称 | dsh-agent-chemdraw |
| 校验 URL | https://github.com/CHEM-Dylan/dsh-agent-chemdraw |
| 必查项通过率 | 11/33 (33%) |
| 推荐项满足率 | 14/14 (约 100%) |
| 最终分级 | 🔴 黑名单 |
| 主要风险说明 | 详见各检查项结果 |
| 审计方式 | 自动化静态分析 (需人工复核标记项) |
| 审计日期 | 2026-12-27 |

> ⚠️ **注意**: 本报告由自动化脚本生成, 标注为 "需人工复核" 的检查项必须由安全审计人员人工确认后方可最终定级。
