---
name: harmony-abc
description: 鸿蒙 HarmonyOS 应用反编译逆向分析。当需要分析鸿蒙 .abc/.hap/.app/.har（SDK 包）的代码结构、搜索类/方法/字段/字符串、提取反编译源码、查看组件与权限、生成安全审计报告时使用。MCP 服务来自 jadx-gui 已加载目标包，或 CLI 无头实例 `jadx.bat --mcp 目标包`（插件自动监听 8651+ 端口）。
---

# HarmonyOS ABC 反编译 MCP 技能（通用版）

本文件是给 AI Agent 的操作说明，适用于**任何支持 MCP 的客户端**（ZCode、Cursor 等），也可整体粘贴进不支持 MCP 的 Agent 的系统提示/知识库中。

工具链：`abc-decompiler`（jadx fork）内嵌 MCP HTTP 插件（默认 `127.0.0.1:8651`，多实例自动顺延端口，共 32 条静态 HTTP 路由）+ `harmony_mcp_server.py` FastMCP 桥接，共 **33 个工具**（32 路由对应工具 − `health` + 本地工具 `list_instances`/`compare_instances`）。

主程序为 `lib/jadx-abc-all.jar`，启动脚本 `bin/jadx.bat --mcp <包>` 无需随版本改路径；实际版本用 `jadx.bat --version` 查看。

## 前提（开始前必须确认）

0. **后端启动位置**：用解压目录下的 `bin\jadx.bat` 或 `jadx-gui.bat`（GUI 用同目录 `jadx-abc-gui.exe`）。
   **不要启动构建目录（如 `build\jadx`）下的实例**——构建/打包会覆盖其中的 jar，运行中的实例会类加载错乱。
   **起无头实例请优先用 `start-headless.bat`**（见下条第 0.1）——它无窗口、日志落盘，不会在桌面弹 cmd 黑框。
0.1 **无头启动（agent 首选，无窗口）**：
   ```bat
   "bin\start-headless.bat" <包路径> [端口] [空闲退出分钟]
   ```
   - 默认端口 8651、空闲 240 分钟退出；端口占用会直接报错（不会自动顺延，避免多实例混淆）
   - **日志：`<安装目录>\logs\headless-<端口>.log`**（每次启动覆盖），就绪标志是该日志里的
     `MCP server ready on port N`；也可以直接用 `list_instances()` 发现实例，不依赖 stdout
   - 为什么不用 `jadx.bat --mcp`：`jadx.bat` 用 `java.exe`（控制台程序），从无控制台的父进程
     （agent spawn / 双击 / 计划任务）启动会新建一个 cmd 黑框并一直留着；`start-headless.bat`
     改用 `javaw.exe` + `start "" /B`，任何调用方都不弹窗
   - 若确实需要看 stdout 实时输出（交互调试），再用 `jadx.bat --mcp <包>`
1. MCP 服务就绪：**GUI**（拖入 .hap/.app/.abc/.har 即可，插件日志打印 `ABC MCP Plugin HTTP Server started at http://127.0.0.1:865N/`）或 **CLI 无头模式**（日志打印 `MCP server ready on port N`）
2. MCP 服务未连接时：无 GUI 则可尝试 `start-headless.bat <包>` 起无头实例（见第 0.1 条）；仍失败再让用户启动 GUI；不要凭空编造分析结果
3. **桥接与后端是两个独立进程**：MCP 客户端只拉起 Python 桥接（纯转发层，不负责启动 jadx）；桥接启动时自检后端，未就绪会在 **stderr** 打印多行「后端未就绪」提示（含上面两种启动指引）——看到该提示按指引启动后端即可，桥接本身保持运行属预期
4. **桥接脚本位置**：随发布包放在 `<解压目录>\mcp\harmony_mcp_server.py`。依赖由客户端配置里的 `--with fastmcp... --with httpx...` 显式钉住（或在该目录内自建 venv）；不要把依赖装进程序目录，保持安装目录干净。

## 工具清单（33 个）

### 鸿蒙专有（app-*，渗透测试核心）

| 工具 | 用途 |
|---|---|
| `get_app_info(port)` | 包信息：bundleName/版本/签名/调试开关/MD5/子HAP |
| `get_app_security(item_id?, port)` | 安全审计（按严重度分级；`item_id` 按报告项号过滤，支持类别前缀如 `4.3` 匹配 4.3.x，空=全部） |
| `get_app_components(port)` | 组件清单：Ability/Service、导出标记、权限 |
| `get_app_resources(filter, port)` | 资源文件列表（可按关键字过滤） |
| `get_app_resource_content(path, port)` | 读取资源文件内容（module.json 等） |
| `get_app_strings(filter, min_length, limit, with_context?, context_limit?, port)` | 提取字符串常量（找密钥/URL/敏感信息）；`with_context=true` 给出字节偏移 + ASCII 上下文 + `suspected_sdk`/`suspected_resource_file` 归属提示（区分业务硬编码与 SDK 资源名） |
| `get_app_report(format, item_id?, port)` | 完整渗透测试报告（md 全文 / json 结构化 / csv 明细）；`item_id` 按报告项号过滤（支持类别前缀，空=全部） |
| `get_app_resource_index(locale?, ref?, limit, port)` | resources.index 字符串资源表（`ref="$string:app_name"` 单条还原）。RestoolV2 格式暂不支持（返回空表） |
| `get_string_xref(needle, port)` | **字符串→引用方法**双引擎（usage-info + 文本兜底）：定位文案/日志/错误串在哪弹出 |
| `get_app_webbridge(port)` | **H5 JS 桥双向对照**：native 注册 vs 前端调用；`calledNotRegistered=true` 是未注册调用的漏洞信号 |
| `get_app_entrychain(port)` | **入口链路摘要**（逆向起手式）：入口 UIAbility→生命周期→首屏→页面跳转→调用面分类 |

### 类与源码

| 工具 | 用途 |
|---|---|
| `get_package_tree(prefix?, port)` | 包结构树（侦察第一步） |
| `get_all_classes(offset, count, port)` | 全量类列表（分页） |
| `get_class_source(class_name, port)` | 反编译源码（大类较慢，超时 600s） |
| `get_methods_of_class(class_name)` / `get_fields_of_class(class_name)` | 方法/字段列表 |
| `get_method_by_name(class_name, method_name)` | 方法详情 |
| `get_method_source(class_name, method_name)` | **方法级源码切片**（含全部重载，无需拉整类） |
| `get_current_class()` | GUI 当前打开的类 |
| `open_class_in_gui(class_name)` | 在 GUI 中打开类（AI 驱动导航，复用已开标签） |

### 搜索与多实例

| 工具 | 用途 |
|---|---|
| `search_classes_by_keyword(search_term, package?, search_in?, regex?, offset?, count?)` | 高级搜索：search_in 可选 class/method/field/code/comment 组合；`regex=true` 走正则；结果默认带匹配行上下文（`{line, snippet±2}`，每类 ≤5 处），`no_context=true` 只回类名 |
| `search_method_by_name(method_name, offset?, count?)` | 方法名搜索（分页；count=0 自动取全，单页上限 500） |
| `list_instances()` | 列出所有已打开的 jadx 实例（端口↔包名），每项带 `packageKind`（HAP/APP/HSP/HAR）。`packageName` 取自 `/app-info` 的包名；查不到时回退为注册表原值，其中 .har SDK 包形如 `har:<包名>@<版本>`——判断是否 HAR 看 `packageKind`，不要解析前缀 |

### 深度分析与诊断

| 工具 | 用途 |
|---|---|
| `get_use_in(class_name, member_name?, kind?, exclude_module_init?, exclude_same_package?)` | **交叉引用**：谁在用这个类/方法/字段。双引擎：usage-info 优先（abc 管线当前为空自动回退），text-search 词边界扫描源码缓存（混淆哈希名 `#hash#name` 精确；仅扫已反编译缓存，全量覆盖先预热）。`exclude_module_init=true` 过滤 ArkTS 模块导出注册噪声（`func_main_0`/`static_initializer`/`<clinit>`/`$init`）；响应含 `grouped` 分组计数与 `total_all` |
| `get_class_call_graph(class_name)` | 类内调用图：每方法被哪些类调用（caller 视角） |
| `snapshot_class(class_name, highlight?, line_start?, max_images?, theme?, out_dir?, port)` | **代码证据截图**（headless 离屏渲染 PNG，无需 GUI/屏幕）：命中行细线红框贴合文本、多命中多框、间隔 >8 行自动拆图（默认 ≤3 张，`max_images` 1..10）、输出恒定 1500×500（约 25 行/图）适配 Word、真实行号；`highlight` 缺省不画框（浏览窗口）；`highlight` 为正则（如 `"AES_KEY\|secret"`）；组超限时 `discarded_groups` 逐个给出未渲染组 + `next_line_start` 续页（用 `line_start` 翻页）；`highlighted_lines_all` 为全部命中行、`highlighted_lines` 为已渲染子集；file 为 PNG 绝对路径可直接读取 |
| `snapshot_finding(item_id, max_images?, theme?, out_dir?, port)` | **按审计项自动出证据图**：4.3 硬编码秘密 / 4.4 加密算法 API / 4.6 网络端点按类别特征扫描定位（审计 finding 无行号，扫描上限 300 类/90s）；其余类别返回 400 引导改用 snapshot_class+highlight |
| `get_decompile_errors(class_name?, all_cached?)` | 反编译缺陷清单（JADX ERROR 注释 + 所属方法签名）；`all_cached=true` 扫缓存全包 |
| `start_preheat()` / `get_preheat_status()` | 全包反编译预热（低优先级后台）：首次代码搜索会触发全包反编译（大包分钟级），预热后即时返回 |
| `compare_instances(port_a, port_b)` | 双实例类集合 diff（版本对比） |
| `get_engine_status(port)` | 引擎诊断：ABC IR 引擎开关、按方法回退计数、预热/源码缓存覆盖度（`fallbackTotal` 高=大量方法走 IR 回退） |

### 协同标注

| 工具 | 用途 |
|---|---|
| `add_comment(class_name, comment, method_name?, port)` | 给类/方法写分析注释（会话级；注释写入反编译输出缓存，后续拉取或重新打开类时可见，已打开的 GUI 标签不会自动刷新；重载或换包后丢失）。注释经 JSON body 传输，CJK/超长不受 URL 限制，`*/` 会被中和 |

**多实例**：同时分析多个 app 时，先 `list_instances()` 查端口，再把目标端口传入各工具的 `port` 参数；单实例不用传。

## 推荐工作流

```
1 侦察    get_app_info + get_app_security + get_package_tree
          get_app_entrychain（入口→首屏→页面跳转，起手定位主链路）
2 定位    get_app_components（导出组件=攻击面）→ get_app_strings（密钥/URL）
          → get_string_xref（敏感文案/日志在哪弹出）
3 提取    search_classes_by_keyword（regex+上下文）定位关键类
          → get_method_source 取方法体（比整类源码省 token）
4 分析    识别加密算法/硬编码密钥/鉴权逻辑
          → get_use_in / get_class_call_graph 追调用链
          → get_app_webbridge 查 H5 桥未注册调用（混合包）
          → 大包先 start_preheat 预热再代码搜索
5 协同    open_class_in_gui 让用户在 GUI 里看关键位置
          add_comment 把结论写回反编译源码
6 报告    get_app_report(format="md") 生成结构化安全审计报告
          → snapshot_finding / snapshot_class 给 finding 配证据截图（PNG 存文件，粘进 Word）
          get_decompile_errors 检查反编译缺陷避免误判
```

## 无头模式（CLI，无需 GUI）

CLI 两种用法：**批量反编译产物**（脚本 / CI / 大包导出）与 **无头 MCP 服务**（与 GUI 同一套 32 条 HTTP 路由，AI Agent 可直连/桥接）。

### 无头 MCP 服务（加载包后长驻）

```bash
# 加载完成后 MCP server 在 127.0.0.1:8651 就绪（端口占用自动顺延），Ctrl+C 停止
"bin\jadx.bat" --mcp app.hap
jadx.bat --mcp-port 18651 app.app               # 指定端口
jadx.bat --mcp --mcp-exit-after-idle 30 app.app # 空闲 30 分钟自动退出（CI 收尾）
```

- 就绪标志：stdout 打印 `MCP server ready on port N`；实例注册表 `%APPDATA%\ohos-decompiler\jadx-abc\config\mcp-instances.json` 含条目，Python 桥的 `list_instances` 可发现（无头实例与 GUI 实例同表）；**server 在包加载完成后才启动**（加载期间注册表/端口探测不会看到半就绪实例）
- 路由能力分级：**30 条纯数据路由全可用**（all-classes/class-source/class-snapshot/finding-snapshot/method-source/use-in/string-xref/app-*/engine-status/search-*/preheat/add-comment）；**`/current-class` 与 `/open-class` 降级**（503 + `not available in headless mode`——需要 GUI 标签页）；Host 白名单校验与 GUI 相同（伪造 Host 403）
- **⚠️ 无头模式能力边界**：截图（`snapshot_class` / `snapshot_finding`）、搜索、源码、审计、use-in、app-strings **全部可用**；`get_current_class` / `open_class_in_gui` 返回 **503**（需要 GUI 标签页）——无头下要看代码用 `get_class_source` / `snapshot_class`，需要 GUI 协同另起 `jadx-gui.bat <包>`
- `class-source` / `class-snapshot` 对"类在索引里但源码未生成"返回 **503 + `retry_shortly:true`**（对齐 method-source），只有"类真不存在"才 404（404 体含 `total_classes_indexed`）；`all-classes?count=0` 与桥接层一致解释为取全量（单页上限 500，桥接受响应预算约束时 `has_more/next_offset` 续页）
- `/add-comment` 无头可用：注释进元数据并使缓存失效，后续 `class-source` 返回带注释源码（会话级，进程退出即失）
- `--mcp-exit-after-idle N` 语义：收到首个请求前自 server 就绪起算宽限，之后自最后请求起算；N 分钟内无任何请求即退出（被 403 拒绝的请求不算活动）
- mcp 模式**不导出产物**（`-d` 无效）：要产物单独跑下面的批量命令
- CLI 侧 `jadx mcp` 子命令只打印用法提示（无头 MCP 是参数不是子命令）

### CLI 批量反编译（不驻留）

```bash
# 全量：源码 + 资源/配置（.hap / .app / .har / .abc 均可）
jadx.bat -d out app.hap
jadx.bat -d out --no-res app.app                 # 只要源码
jadx.bat -j 4 -d out big.app                     # 限线程（大包 CPU 敏感）
jadx.bat --single-class "pkg/mod/Cls" -d out app.app          # 单类（最省时）
jadx.bat --single-class "pkg/mod/Cls" --output-format json -d out app.app
```

- 产物：`out/sources/`（伪 Java，按包路径分目录）、`out/resources/`。`.hap` 输入的 `module.json`/`resources.index` 直接在 `out/resources/`；`.app` 输入会先落内层 hap，内容在 `out/resources/<hap名>!/` 下（另有原 hap 文件与 pack.info）
- 类名用 `/` 分隔（与 MCP 一致）；`--single-class` 也接受 jadx 别名（MCP 模式下忽略）
- 常用开关：`-j N` 线程数、`--log-level error|quiet`、`--comments-level none|error`、`--no-src`/`--no-res`、`--use-abc-ir-engine`（默认开）/`--no-use-abc-ir-engine`
- 退出码：成功 0，参数/解析错误非 0（脚本以此判失败）；大包全量反编译为分钟级，注意 CPU/内存

### 离线 AI 导出包（无 MCP 服务）

把已加载的包导出成「源码 + 文本索引 + 应用事实 + 自动生成的 `AGENTS.md`」目录，
AI 用原生 grep / 读文件 / 行切片分析，无需常驻 MCP 服务或工具 schema：

```bash
jadx.bat --ai-export -d out-dir app.hap                      # full（默认）
jadx.bat --ai-export --ai-export-mode recon -d out-dir big.app   # 只出索引/包事实，不反编译
jadx.bat --ai-export --ai-export-mode consolidated -d out-dir big.app  # 单文件源码 + 采样 callgraph
jadx.bat --ai-export --no-res --ai-export-consolidated-threshold 5000 -d out-dir big.app
```

- 产物：`AGENTS.md`（导航/工作流/Caveats）、`manifest.json`（模式/计数/降级）、`index/{classes.tsv,
  methods.tsv,packages.txt,refs.tsv}`、`sources/`（consolidated 为 `sources-all.java`）、`resources/`、
  `app/{app-info.json,app-security.md,app-components.json,app-strings.txt,app-entrychain.json,
  app-webbridge.json,app-resource-index.tsv}`、`issues/*`；consolidated 另有 `index/callgraph.txt`
- `refs.tsv`/`callgraph.txt` 是词边界文本反查（`engine=text-search`，有界、可能误报），不是精确 xref
- `recon` 不触发反编译（无 `sources/`、行号为 0）；`consolidated` 在顶层类数 >= 5000 时由 full 自动切换
- 非空输出目录需 `--ai-export-force`；GUI 也可用 **插件 > Export AI bundle (HarmonyOS)...**
- 产物内 `AGENTS.md` 有完整使用说明

## GUI 场景操作技巧（人机协同）

启动：`jadx-gui.bat 目标.hap`（或把 .hap/.app/.abc 拖进窗口）；同一台机可开多个实例，MCP 端口 8651→8652 顺延。

- **AI 导航**：`open_class_in_gui` 在 GUI 打开类并复用已有标签，适合「AI 分析到这里，请人工看一眼」；`add_comment` 把结论写回反编译源码（会话级）
- **大包预热**：首次代码搜索会触发全包反编译；先 `start_preheat` 或 **工具 > 反编译所有类**，在日志查看器（Ctrl+Shift+L）看进度；缓存生成后二次加载/搜索变快
- **搜索入口**：**导航** 菜单 — 文本搜索（Ctrl+Shift+F，支持正则/按包）、类名搜索（Ctrl+N）、注释搜索（Ctrl+Shift+;）；MCP 的 `search_classes_by_keyword` 是同一引擎的脚本化入口
- **树节点**：App info（包信息/签名/组件/Security audit）、Resources（resources.index 可视化）、源代码树；点击二进制资源进 hex 查看器（ASCII 搜索、上一处/下一处；大文件会先弹确认）
- **审计报告**：**插件 > Export security report (HarmonyOS)**（报告模板随 harmony-security-plugin 走；等价 MCP `get_app_report(format="md")`）
- **离线 AI 导出**：**插件 > Export AI bundle (HarmonyOS)...**（选输出目录；非空目录会确认覆盖；后台导出当前已加载包到 `AGENTS.md`+索引+源码+应用事实目录，等价 CLI `jadx.bat --ai-export -d <out> <包>`；详见上文「离线 AI 导出包」）
- **插件管理**：首选项（Ctrl+Shift+P）> 插件 可启停/升级/卸载；审计插件缺失或停用时审计能力降级（0.0/INFO），不能当作「安全」
- **缓存/换包**：**工具 > 重置代码缓存** 清理换包后的旧结果；GUI 代码缓存在 `%LOCALAPPDATA%` 下
- **MCP 控制**：**插件 > ABC MCP Server > Server Status / Configure Port / Bind Address / Restart Server**；端口冲突或多实例时在这里查

## 关键约定（容易踩坑）

- **类名格式**：用 `/` 分隔的完整路径，如 `com.example.app/entry/ets/pages/Index`，不要用点号
- **反编译风格**：ArkTS 字节码转出的伪 Java 混合 JS 语法——`import { x } from "@ohos:hilog"`、`asyncfunctionenter()`、`isfalse(x)` 等都是正常形态，不是错误
- **搜索**：`search_in="code"` 可搜代码体（找算法常数、URL）；大小写不敏感
- **不支持**：smali 输出（abc 无此概念）、重命名（数据链未通）；注释用 `add_comment`（会话级，重载/换包后丢失）。交叉引用 xrefs 支持双引擎（usage-info + text-search；属性链调用如 `CryptoJS.MD5` 不落名、需用导出名搜）

## 排错速查

| 症状 | 处理 |
|---|---|
| 连接失败 | jadx-gui 没开或没加载包 → 让用户先打开；或按桥接 stderr「后端未就绪」提示用 `"bin\jadx.bat" --mcp <包>` 起无头实例（勿用构建目录）；或实例端口非 8651 → `list_instances()` 查 |
| 结果疑似来自别的 app | 多实例串了 → `list_instances()` 确认端口后显式传 `port` |
| 搜索为空 | 换 `search_in` 组合（如 `"code,class"`）；代码搜索首跑慢 = 触发全包反编译 → `start_preheat` + `get_preheat_status` 等完成后再搜 |
| use_in 结果为 0 | 引擎是 text-search 时只扫已反编译缓存 → 先预热；或改用导出名搜索（属性链调用不落名） |
| resource-index 返回空表 | 新版 RestoolV2 格式暂不支持 → 从 module.json / 反编译代码取文案，或改用 get_app_strings |

## 不走 MCP 的替代方案

MCP 插件本身就是纯 HTTP 服务，任何能发 HTTP 请求的 Agent 可以直接调用（无需注册 MCP）：

```
GET http://127.0.0.1:8651/app-info
GET http://127.0.0.1:8651/class-source?class_name=<类名>
```

完整路由清单见同目录 README.md。
