# ohos-decompiler — 鸿蒙应用反编译与 AI 辅助分析工具链

作者：yanghaoi — https://github.com/yanghaoi

**ohos-decompiler**（abc-decompiler）是面向鸿蒙 HarmonyOS 应用的静态分析平台：把 ArkTS 字节码（.abc）反编译为可读的伪 Java 源码，一键打开 .hap/.app/.har（SDK 包）应用包，内置包信息解析、签名解析、安全审计、二进制查看器，并通过内嵌 MCP 服务把全部能力暴露给 AI Agent，实现对话式的自动化逆向分析。

> 本文所有示例均基于合成测试样例，不包含任何真实应用数据。

![反编译源码效果](screenshots/decompiled-source.png)

## 特性总览

- **abc 字节码反编译**：ArkTS 编译产物直接翻译为可读伪 Java，保留 import 关系、异步结构与注解信息
- **一键打开应用包**：直接拖入 .hap / .app / .har / .abc，自动展开模块、解析 module.json / pack.info / resources.index
- **包信息解析**：bundleName、版本、厂商、调试开关、API 版本、MD5、子 HAP 结构等 20+ 字段
- **签名解析**：自动检测签名状态，已签包展示证书链、指纹与有效期
- **安全审计**：覆盖 6 大类 30 个检查项（4.1–4.6，`.har` SDK 包有专项模式），按高危/中危/低危/提示/安全/N/A 分级，可一键导出 Markdown 报告
- **离线 AI 导出**：`jadx.bat --ai-export -d out app.hap` 把源码 + 文本索引 + 应用事实 + 自动生成的 `AGENTS.md` 落盘，AI 用原生 grep/读文件分析（无需常驻 MCP；支持 `recon` / `consolidated` 大包模式与 GUI 菜单 `插件 > Export AI bundle (HarmonyOS)...`）
- **二进制查看器**：hex + ASCII 双栏对齐视图，绝对偏移行号，ASCII 字符串搜索跳转
- **MCP / HTTP 双协议**：32 条静态 HTTP 路由（另含插件扩展路由）/ 33 个 MCP 工具，任何 AI Agent 或脚本都能接入
- **无头 CLI**：`jadx.bat -d out app.hap` 批量反编译源码 + 资源；`jadx.bat --mcp app.hap` 起无头 MCP 服务（与 GUI 同一套路由，脚本/CI/无桌面环境可用）
- **多实例**：同时打开多个应用包分析，端口自动顺延，互不干扰

## 架构

```
┌──────────────────────────┐
│  jadx-gui（abc-decompiler）│  ← 反编译引擎 + 桌面界面
│  ├─ 源代码树 / 资源树      │
│  ├─ App info / 签名 / 审计 │
│  └─ jadx-abc-mcp 插件      │──→ HTTP :8651（多实例自动顺延）
└──────────────────────────┘         │
                                     ▼
        AI Agent ──→ ① MCP 客户端 ── harmony_mcp_server.py（stdio↔HTTP 桥）
                 ──→ ② 直接 HTTP    ── curl / 任意 HTTP 库
```

## 环境与安装

| 依赖 | 版本 | 说明 |
|---|---|---|
| JDK | 11+（推荐 21） | 运行 jadx-gui |
| Python | 3.10+ | 仅 MCP 桥需要 |
| fastmcp / httpx | 见 requirements.txt | 仅 MCP 桥需要：`pip install -r requirements.txt`（fastmcp>=3.0.2,<4、httpx>=0.28.1,<1） |

运行主程序（解压目录即用，无需构建）：

```bash
jadx-gui.bat <文件.hap>
# 或直接双击 jadx-abc-gui.exe
```

**MCP 客户端启动命令**：`mcp/` 目录只有脚本 + requirements.txt、没有 pyproject，显式钉依赖最稳妥：

```json
{
  "command": "uv",
  "args": ["run", "--no-project",
           "--with", "fastmcp>=3.0.2,<4",
           "--with", "httpx>=0.28.1,<1",
           "<解压目录>\\mcp\\harmony_mcp_server.py"]
}
```

也可以按下面的 venv 方式装好依赖，配置改指该 venv 的 `python.exe`。

**推荐用独立 venv 装 MCP 桥依赖**（fastmcp 依赖 websockets>=15，避免与 frida-tools 等要求 websockets<14 的工具冲突）：

```bash
python -m venv <venv目录>                       # 例：%USERPROFILE%\.venvs\harmony-abc-mcp
<venv目录>\Scripts\pip install -r requirements.txt
<venv目录>\Scripts\python.exe -c "import fastmcp, httpx; print(fastmcp.__version__, httpx.__version__)"
```

不想建 venv 时也可直接装到当前 Python（`python -m pip install -r requirements.txt`），但可能升级全局 websockets 影响其它工具。

发布包已内置 `mcp/` 目录（`harmony_mcp_server.py` + 本文档 + SKILL.md + 截图），解压即用；桥接脚本版本独立于 GUI（`BRIDGE_VERSION` 不随 `abcVersion` 递增）。Python 依赖仍需 `pip install`。

## 快速上手

```bash
# 1. 启动并打开应用包（拖拽进窗口亦可；用 jadx-abc-gui.exe 或 bin\jadx-gui.bat）
bin\jadx-gui.bat 目标包.hap

# 2. 验证 MCP 服务就绪（随 GUI 自动启动）
curl http://127.0.0.1:8651/health
# {"url":"http://127.0.0.1:8651/","status":"Running"}

# 3. 接入 AI（见下文"接入 AI Agent"），或直接用 HTTP 分析
```

### 无头模式（CLI，不需要 GUI）

同一个包的 CLI 有两种用法（`.hap`/`.app`/`.har`/`.abc` 均可）。以下 `jadx.bat` 指发布包的 `bin\jadx.bat`：

**无头 MCP 服务**——加载包后长驻，提供与 GUI 相同的 MCP HTTP 路由（脚本 / CI / 无桌面环境的 AI 分析）：

```bash
jadx.bat --mcp app.hap                           # 默认端口 8651，Ctrl+C 停止
jadx.bat --mcp-port 18651 --mcp-exit-after-idle 30 app.app   # 指定端口 + 空闲退出
```

- 就绪标志：stdout `MCP server ready on port N`；实例同时进入 `mcp-instances.json` 注册表，Python 桥 `list_instances` 可发现；server 在包加载完成后才启动（加载期间不会被探测到）
- 能力分级：30 条纯数据路由全可用（含 `/add-comment`、`/app-security`、`/string-xref`、`/class-snapshot`、`/finding-snapshot`）；`/current-class`、`/open-class` 需要 GUI 标签页，返回 503 降级错误
- `--mcp-exit-after-idle N` 语义：首个请求前自 server 就绪起算宽限，之后自最后请求起算；被 403 拒绝的请求不算活动
- Host 白名单 / loopback 默认绑定与 GUI 一致

**CLI 批量反编译**（不驻留）：

```bash
jadx.bat -d out app.hap                                # 源码 + 资源/配置
jadx.bat -d out --no-res app.app                       # 只要源码
jadx.bat -d out sdk.har                                # .har SDK 包
jadx.bat -j 4 -d out big.app                           # 限线程
jadx.bat --single-class "pkg/mod/Cls" -d out app.app   # 单类
jadx.bat --single-class "pkg/mod/Cls" --output-format json -d out app.app
```

产物为 `out/sources/`（伪 Java）与 `out/resources/`。`.hap` 输入的 `module.json`/`resources.index` 直接在 `out/resources/`；`.app` 输入先落内层 hap，内容在 `out/resources/<hap名>!/` 下。类名用 `/` 分隔（`--single-class` 在 MCP 模式下忽略）。成功退出码 0，参数或解析错误非 0。

**离线 AI 导出**（不驻留、不需要 MCP）：

```bash
jadx.bat --ai-export -d out-dir app.hap                                # full（默认）
jadx.bat --ai-export --ai-export-mode recon -d out-dir big.app          # 元数据索引，不反编译
jadx.bat --ai-export --ai-export-mode consolidated -d out-dir big.app   # 单文件 sources-all.java + 采样 callgraph.txt
jadx.bat --ai-export --no-res --ai-export-consolidated-threshold 5000 -d out-dir big.app
```

产物：`AGENTS.md`、`manifest.json`、`index/{classes.tsv,methods.tsv,packages.txt,refs.tsv}`、`sources/`（consolidated 为 `sources-all.java`）、`resources/`、`app/{app-info.json,app-security.md,app-components.json,app-strings.txt,app-entrychain.json,app-webbridge.json,app-resource-index.tsv}`、`issues/*`；consolidated 另有 `index/callgraph.txt`。`refs.tsv`/`callgraph.txt` 是词边界文本反查（`engine=text-search`，有界、可能误报）；`recon` 不反编译（无 `sources/`、行号为 0）；`consolidated` 在顶层类数 ≥ 5000 时由 full 自动切换。非空目录需 `--ai-export-force`。GUI 等价入口：**插件 > Export AI bundle (HarmonyOS)...**。

## 功能详解

### 源代码树与反编译效果

打开包后，左侧生成源代码树（按包组织）与资源树。点击任意类即可查看反编译结果——ArkTS 字节码被翻译为接近原始逻辑的伪 Java：

- 模块导入呈现为 `import { default as hilog } from "@ohos:hilog"` 形式
- 装饰器/模块元信息保留为字段（`pkgName@entry`、`isCommonjs` 等）
- 异步逻辑保留 `asyncfunctionenter / await` 结构，便于追踪业务流

### 包信息与安全审计

树中的 **App info** 节点展示完整的包信息（来源、MD5、bundleName、版本、厂商、调试开关、API 版本、明文流量策略、设备类型、子 HAP、H5 资产等），并列出 **Security audit**（安全审计）与组件清单子节点。

![App info 包信息](screenshots/app-info.png)

安全审计覆盖 6 大类 30 个检查项（4.1–4.6；`.har` SDK 包走专项模式，剔除应用运行时项），覆盖**应用与代码安全、组件暴露、Webview 风险、传输协议、密钥硬编码**等维度，按「高危 / 中危 / 低危 / 提示 / 安全 / 不适用」分级标注，并给出修复建议（如检测到 ECB 模式标识时提示改用 CBC/GCM）。审计结构对齐业内通用渗透测试报告模板，支持通过 MCP 一键导出 Markdown 报告。

### 签名解析

**Harmony signature** 节点解析 ZIP Signing Block 中的签名者证书：主题（CN=OpenHarmony Application Release）、签发者（CN=OpenHarmony Application CA）、有效期、签名算法与 SHA-256 证书指纹一应俱全，`Signed` 标志与 `Currently valid` 状态可直接核验分发包身份、是否被重签名或签名是否过期；未签名包会明确提示并建议发布前完成签名与运行期证书指纹自检。

![签名解析](screenshots/signature.png)

### 二进制查看器（hex + ASCII）

点击任意二进制资源（.abc / .so / 图片外的任意文件）进入 hex 查看器：

- hex 与 ASCII **双栏对齐**：每个 ASCII 字符位于对应字节的正下方
- 左侧行号为**绝对偏移**（十六进制），滚动时始终能定位当前位置
- 字节跨度按窗口宽度自适应拉伸，宽屏下内容铺满无大片空白
- 顶部 **Search ASCII** 搜索框：全量扫描二进制中的字符串（支持忽略大小写），上一处/下一处导航，命中即跳转并双向高亮

![hex 查看器](screenshots/hex-view.png)

![ASCII 搜索跳转](screenshots/ascii-search.png)

### GUI 操作技巧

| 操作 | 入口 | 说明 |
|---|---|---|
| 打开包 | 拖拽 .hap/.app/.har/.abc，或 `jadx-gui.bat 包` | 多开实例时 MCP 端口 8651→8652 顺延 |
| 文本搜索 | 导航 > 文本搜索（Ctrl+Shift+F） | 支持正则/按包；首次代码搜索触发全包反编译 |
| 类名搜索 / 注释搜索 | Ctrl+N / Ctrl+Shift+; | 注释搜索检索项目内持久化注释（`add_comment` 为会话级警告注释，不在此列） |
| 全量反编译（预热） | 工具 > 反编译所有类 | 大包建议先预热；进度在日志查看器（Ctrl+Shift+L） |
| 重置代码缓存 | 工具 > 重置代码缓存 | 换包后清旧结果；GUI 缓存在 `%LOCALAPPDATA%` |
| 导出审计报告 | 插件 > Export security report (HarmonyOS) | 等价 MCP `get_app_report(format="md")` |
| AI 导航 | MCP `open_class_in_gui` / `add_comment` | 在 GUI 打开类、把分析结论写回源码（会话级） |
| MCP 控制 | 插件 > ABC MCP Server > Server Status / Configure Port / Restart Server | 端口冲突、多实例时查看/调整 |
| 插件管理 | 首选项（Ctrl+Shift+P）> 插件 | 审计插件缺失/停用会降级（0.0/INFO），不能当「安全」 |

## 接入 AI Agent

### 方式一：标准 MCP（任意支持 MCP 的客户端）

在客户端的 mcpServers 配置中注册（以下 JSON 通用，按客户端要求放进对应配置文件）：

```json
{
  "mcpServers": {
    "harmony-abc": {
      "command": "<venv目录>\\Scripts\\python.exe",
      "args": ["<解压目录>\\mcp\\harmony_mcp_server.py"]
    }
  }
}
```

`command` 用 venv 的 python 可避免污染全局环境；若依赖装在当前 Python，也可写 `python`。

任意 MCP 客户端（ZCode、Cursor 等）以相同方式注册（stdio）：

```json
{
  "harmony-abc": {
    "type": "stdio",
    "command": "<venv目录>\\Scripts\\python.exe",
    "args": ["<解压目录>\\mcp\\harmony_mcp_server.py"]
  }
}
```

### 方式二：HTTP 直连（不需要 MCP）

MCP 插件本身是纯 HTTP 服务，脚本类 Agent 直接调用即可：

| 端点 | 说明 |
|---|---|
| `GET /health` | 存活探测 |
| `GET /app-info` | 包信息 |
| `GET /app-security?itemId=` | 安全审计结果（`itemId` 按报告项号过滤，支持类别前缀；注意 MCP 工具参数是 `item_id`） |
| `GET /app-components` / `/app-resources` | 组件 / 资源 |
| `GET /app-resource-index?locale=&ref=` | resources.index 字符串资源表（ref 单条引用还原） |
| `GET /string-xref?str=X` | 字符串→引用方法（usage-info + 文本双引擎） |
| `GET /app-webbridge` | H5 JS 桥双向对照（注册 vs 调用，未注册调用=漏洞信号） |
| `GET /app-entrychain` | 入口链路摘要：UIAbility→生命周期→首屏→页面跳转→调用面分类 |
| `GET /all-classes` | 类列表 |
| `GET /search-classes-by-keyword?search_term=X` | 关键字搜索（regex + 匹配行上下文） |
| `GET /class-source?class_name=X` | 反编译源码 |
| `GET /method-source` | 方法级源码切片 |
| `GET /use-in` | 交叉引用（双引擎） |
| `GET /class-call-graph` | 类内调用图 |
| `GET /class-snapshot`、`GET /finding-snapshot` | 代码证据截图（headless 离屏渲染 PNG：恒定 1500×500、红框贴合命中文本、聚类拆图≤3 张、组超限置 `groups_total`/`images_truncated`、真实行号） |
| `GET /decompile-errors` | 反编译缺陷清单 |
| `GET /open-class` | GUI 打开类 |
| `GET /engine-status` | 反编译引擎状态与回退统计 |
| `POST /add-comment` | 会话级注释（JSON body：`class_name`/`comment`/`method_name?`） |
| `POST /preheat`、`GET /preheat` | 全包反编译预热与进度 |

完整 32 条静态路由内置于 `lib/jadx-abc-all.jar`，桥接工具见 `harmony_mcp_server.py`。

## MCP 工具清单（33 个）

**鸿蒙专有**：`get_app_info`、`get_app_security`、`get_app_components`、`get_app_resources`、`get_app_resource_content`、`get_app_strings`、`get_app_report`、`get_app_resource_index`、`get_string_xref`、`get_app_webbridge`、`get_app_entrychain`

**类与源码**：`get_package_tree`、`get_all_classes`、`get_class_source`、`get_methods_of_class`、`get_fields_of_class`、`get_method_by_name`、`get_method_source`、`get_current_class`、`open_class_in_gui`

**搜索与多实例**：`search_classes_by_keyword`、`search_method_by_name`、`list_instances`、`compare_instances`

**协同标注**：`add_comment`（会话级注释）

**深度分析**：`get_use_in`、`get_class_call_graph`、`get_decompile_errors`、`start_preheat`、`get_preheat_status`、`snapshot_class`、`snapshot_finding`（代码证据截图）

**引擎诊断**：`get_engine_status`（IR 引擎开关 / 回退计数 / 缓存覆盖度）

参数与调用约定见 [SKILL.md](SKILL.md)（可直接作为任意 Agent 的技能说明文件使用：放入客户端技能目录或将其内容放入系统提示/知识库即可）。

## 多实例

同时打开多个 jadx-gui 分析不同包时，MCP 端口自动顺延（8651 → 8652 → …）。AI 侧调用 `list_instances()` 获取「端口 ↔ 包名」映射，再把目标端口传入各工具的 `port` 参数即可精确操作对应实例。

## 排错

| 症状 | 处理 |
|---|---|
| 连接失败 | jadx-gui 未启动或未加载包——桥接是纯转发层，不拉起 jadx；按桥接 stderr「后端未就绪」提示启动后端（GUI 打开包或 `jadx.bat --mcp <包>`）；实例可能落在非 8651 端口 → `list_instances()` |
| AI 工具报 Missing parameter | 检查参数名（如 `search_term`、`class_name`），与工具清单一致 |
| 类名找不到 | 使用 `/` 分隔的完整路径格式 |
| 搜索为空 | 换 `search_in` 组合，如 `"code,class"` |
| hex 打开报错 | 如再遇异常请附日志反馈 |

## 相关文档

- 技能说明（AI 用）：[SKILL.md](SKILL.md)
- MCP 插件内置于 `lib/jadx-abc-all.jar`
