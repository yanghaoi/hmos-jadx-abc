# ohos-decompiler — 鸿蒙应用静态分析与渗透测试辅助工具

作者：yanghaoi — https://github.com/yanghaoi

基于 [jadx](https://github.com/skylot/jadx) 与 [abcde](https://github.com/Yricky/abcde) 的
鸿蒙（HarmonyOS NEXT）应用逆向分析工具。**直接拖入 `.hap` / `.app` 包**即可：
自动反编译包内全部方舟字节码（abc）、解析配置与资源、展示应用信息与安全审计。

## 核心能力

| 能力 | 说明 |
|---|---|
| 包级加载 | `.hap`（模块包）/ `.app`（多模块应用包）/ `.abc` 单文件；自动抽取所有 abc |
| 资源浏览 | Resources 树展开内嵌 hap/hsp；module.json 等配置美化显示；resources.index 解析为记录表 |
| 应用信息 | 包名/版本/MD5/应用名称（自动解析 `$string` 引用）/签名证书（PKCS7 原生解析） |
| 安全审计 | 覆盖 6 大类 30 个检查项（应用与代码安全、组件暴露、WebView 风险、传输协议、密钥硬编码等）；6 级评定（高危/中危/低危/提示/安全/N-A）；组件导出、Debug、明文传输、硬编码密钥/JWT/云 AK、弱加密/ECB、DeepLink、WebView 风险等；支持 .har（SDK 包）专项模式 |
| 报告导出 | 插件 (Plugins) 菜单一键导出 Markdown 审计报告（结构对齐通用渗透测试报告模板） |
| MCP 服务 | 32 条 HTTP 路由（5 通用 + 12 类/源码 + 4 方法 + 11 应用包分析，含 2 条代码证据快照）+ FastMCP 桥 33 工具，支持 AI 辅助批量分析；多实例端口自动分配与发现 |
| 离线 AI 导出 | CLI `jadx.bat --ai-export -d <out> <包>`（或 GUI 插件菜单 `Export AI bundle (HarmonyOS)...`）：导出 `sources/`+`resources/`+`index/{classes.tsv,methods.tsv,packages.txt,refs.tsv}`+`app/*`（含 entrychain/webbridge/resource-index）+`issues/*`+`manifest.json`+自动生成的 `AGENTS.md`；支持 `recon`（不反编译的元数据索引）与 `consolidated`（大包单文件 `sources-all.java` + 采样 `callgraph.txt`）；AI 用原生 grep/读文件/slice 分析，无需常驻 MCP 服务 |
| 字节码视图 | "指令和 IR" 标签页显示 abc 反汇编（助记符/操作数/注释） |
| 问题反馈 | 首选项→其他 可开启调试日志，一键导出诊断包（日志+系统信息+设置快照+最近异常） |

## 快速开始

```bat
:: 构建（JDK 17+；abcde 库已 vendor，无需任何外部依赖）；仓库根执行
gradlew dist

:: 启动：双击 exe，或
bin\jadx-gui.bat <文件.hap / .app / .abc>
```

离线 AI 导出：

```bat
:: 全量：源码 + 资源 + 索引 + 应用事实 + AGENTS.md（默认 full）
bin\jadx.bat --ai-export -d out-dir <文件.hap / .app / .abc>
:: recon：只出类/方法元数据索引 + 包事实，不触发反编译（大包快速侦察）
bin\jadx.bat --ai-export --ai-export-mode recon -d out-dir <包>
:: consolidated：所有源码流式写入 sources-all.java + 采样 callgraph.txt（类数 >= 5000 时 full 自动切换）
bin\jadx.bat --ai-export --ai-export-mode consolidated -d out-dir <包>
:: 调优：--ai-export-consolidated-threshold N（0=关闭自动）--ai-export-callgraph-hops N --ai-export-callgraph-max-nodes N
:: 其余开关：--ai-export-force（非空目录先清理）；--no-src 省略源码；--no-res 跳过资源阶段（大 .app 建议）
```

GUI：**插件 > Export AI bundle (HarmonyOS)...**（选目录；非空目录会确认覆盖；后台导出，完成弹窗）。

产物：`AGENTS.md`（导航与诚实 Caveats）、`manifest.json`（输入 md5/sha256、模式、计数、降级状态）、
`index/classes.tsv`、`index/methods.tsv`（1-based 起止行，meta/text 定位）、`index/packages.txt`、
`index/refs.tsv`（有界文本反查，`engine=text-search`）、`sources/`（recon 无；consolidated 为
`sources-all.java`）、`resources/`、`app/`（包级输入：app-info.json / app-security.md /
app-components.json / app-strings.txt / app-entrychain.json / app-webbridge.json /
app-resource-index.tsv）、`issues/decompile-errors.txt`、`issues/skipped.tsv`；
consolidated 另有 `index/callgraph.txt`（有界 BFS 采样类级调用图）。

发布产物名**不带版本号**：`lib/jadx-abc-all.jar`、`jadx-abc-gui.exe`、
`bin/jadx*.bat` 里的 classpath 均固定，升级只需替换 `lib/` 下的文件，启动脚本、
快捷方式、MCP 客户端配置都无需改动。实际版本见 `jadx.bat --version`、GUI「关于」
或 jar manifest 的 `jadx-version` 属性。

把包拖入窗口即可。左侧树：Sources（反编译源码）、Resources（配置/资源）、
**App info**（应用信息 + Security audit 安全审计，可展开）。

## 文档导航

| 文档 | 内容 |
|---|---|
| [mcp/README.md](mcp/README.md) | 完整功能说明、架构、HTTP API 与 MCP 配置 |
| [mcp/SKILL.md](mcp/SKILL.md) | 给 AI Agent 的操作说明（工具清单、工作流、排错） |

## 目录结构

```
jadx-abc/
  bin/              启动脚本（jadx.bat / jadx-gui.bat / start-headless.bat）
  lib/              运行库（jadx-abc-all.jar）
  mcp/              MCP 桥接脚本、说明文档与截图
  jadx-abc-gui.exe  GUI 启动器
  LICENSE           Apache License 2.0
  README.md         本文件
```

## 数据目录（与安卓 jadx 隔离）

- 配置/插件：`%APPDATA%\ohos-decompiler\jadx-abc\config\`
- 缓存/工程：`%LOCALAPPDATA%\ohos-decompiler\jadx-abc\cache\`
