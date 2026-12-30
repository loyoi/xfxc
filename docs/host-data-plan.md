# 宿主数据计划（内置数据 / 文件夹数据 / 命令菜单）

> 控制台的数据按**来源形态**分三类。双宿主（AE / BAE）下只有「文件夹数据」需要为 BAE 加一层路径支持，
> 「命令菜单」在 BAE 本轮不提供数据，**按钮执行通道本轮不动**（保持 `AEGP_DoCommand`）。
> 本轮目标很窄：**BAE 下文件夹数据（预设/脚本）扫出来的内容，要和 BAE 自己解析的结果对得上**。

**状态（已实施）**：新增 `core::host`（宿主识别）与 `core::bae`（BAE 目录/偏好复刻）、`data::bae_scan`
（BAE 扫描规则）；`loader::load_all_data` 按宿主分流（BAE 下不扫命令菜单/CEP、不按 AE 版本号推用户目录）；
`data_preview` 在 BAE 下展示宿主目录清单（标来源）并把菜单/CEP 开关置灰 + 提示；
`core::sys` 的预设后缀分发补上 `baepreset`；`host/api.jsx` 未改（JSXBIN 需 `just jsx` 重编，本轮不动）。

## 0. 一张表看全貌

| 数据类型 | 是什么 | AE 宿主 | BAE 宿主 | 本轮 |
|---|---|---|---|---|
| **内置数据** | 宿主 API 直接返回的「清单型」数据 | ✅ 现状 | ✅ 已通（API 同构）| 收尾小改（去重过滤、补宿主标识）|
| **文件夹数据** | 扫盘得到的条目（预设 / 脚本 / 自定义 glob）| ✅ 现状 | ❌ 路径算不出来 → **新增一层路径来源** | 主体工作（P1）|
| **命令菜单** | 菜单项清单（可搜索的命令条目）| ✅ 现状（`.dat` 字典 + 运行时菜单树）| ⛔ **本轮不提供这个数据类型** | P2：BAE 上不扫、UI 明示 |
| **按钮执行** | 收藏 / 快捷宫格 / 最近使用点下去怎么跑命令 | ✅ 现状（`AEGP_DoCommand`）| 现状 | **本轮不动**（脚本通道列为后续候选）|

## 1. 三类数据

### 1.1 内置数据（宿主 API 给，双宿主一致）

| 数据 | 来源 | AE | BAE |
|---|---|---|---|
| 效果列表（matchName / displayName / category）| `app.effects` | ✅ | ✅ `bae-script/src/host.rs:2446` `effectList` 返回同形 |
| 宿主版本 | `app.version` | ✅ | ✅ |
| 宿主语言 | `app.isoLanguage` | ✅ | ✅ `prelude.js:2862` → `H("locale")` |
| 效果中文别名 / 拼音字典 | 插件内嵌 `assets/data.json` + 用户覆写 | 与宿主无关 | 同 |
| 字体 | `xfxc_font` 系统扫描（宿主不给字体文件路径）| 与宿主无关 | 同 |

**差异：无。** 只需两处收尾：
- `host/api.jsx::setup` 里已按 `category === "" || "_Obsolete"` 过滤一次，Rust 侧 `is_obsolete_effect`
  又按 `exclude_obsolete` 过滤一次 → 删掉 JSX 侧过滤，Rust 独占。
- 记录「当前宿主是 AE 还是 BAE」（`APP_STATE` 加 `host_id`），供下面两类数据分派与 UI 文案用。

### 1.2 文件夹数据（扫盘 → 唯一的真实差异是「路径从哪来」）

条目形态、执行方式、开关、分类**全部沿用现状**（`.ffx` → `applyPreset`；`.jsx`/`.jsxbin` → `evalFile`；
`%AE_PRESETS%`/`%USER_PRESETS%`/`%AE_SCRIPTS%`/`%USER_SCRIPTS%` 路径变量；
4 个开关 + 4 个 `DataSource` 分类）。**不新增数据类型，只换路径来源。**

**AE 后端（现状不变）**：`core/path_var.rs::ae_install()` exe 回溯 + `%APPDATA%\Adobe\After Effects\<ver>\Scripts`
+ `Documents/Adobe/<短名>/User Presets`（mac 对应 `~/Library/Preferences/...`）。

**BAE 后端（新增一层，按 BAE 自己的算法，不套 AE 规则）**：

| 源 | 规则（BAE 源码位置）| 归类 |
|---|---|---|
| BAE 自身目录 | `bae-platform/src/dirs.rs::AppDirs`：`%APPDATA%\BAE`（config）、`%LOCALAPPDATA%\BAE`（data/state/cache）、`…\BAE\Plug-ins`、`…\BAE\Scripts`、`%CommonProgramFiles%\BAE\Plug-ins`、程序旁 `Plug-ins`；mac `~/Library/Application Support/BAE`、`/Library/Application Support/BAE/Plug-ins`；`BAE_HOME` 可整体重定向 | 自带脚本/预设 |
| 用户添加的文件夹 | 读 `%APPDATA%\BAE\preferences.json`，信封 `{kind:"bae-preferences",version:1,data:{…}}`，键 `folders.added` = 换行分隔绝对路径（本机实测存在，当前为空串）；若某目录本身是 AE 主目录，取它下面的 `Plug-ins`/`Scripts`/`Presets`（`bae-aex/src/lib.rs::inside`）| 用户脚本/预设 |
| AE 版本目录（BAE 版发现规则）| `bae-aex-host/src/scan.rs`（Apache-2.0，已用 AE 26.2.1 实测）：注册表 + 开始菜单找**所有** AE 版本、最新优先；`<AE>/Support Files/{Presets,Scripts}`；用户级 `%APPDATA%\Adobe\After Effects\<ver>\Scripts` 按版本倒序；`Documents/Adobe/After Effects 20xx/User Presets`（含 `用户预设` 别名、OneDrive 迁移前路径）；`year_of(major)`（26→2026）| 自带预设/脚本 + 用户预设/脚本 |
| 环境变量 | `BAE_AEX_PLUGIN_PATH`（`Whose::Environment`，仅插件目录）| 本轮不接入（无 `.aex` 类条目），仅登记 |

实现形态：路径解析做成双后端 `PathSource { Ae, Bae }`，`loader.rs` 只消费 `Vec<PresetDirs>`，
两个后端都返回同一种结构 → 上层的扫描/合并/搜索/预览零改动。
BAE 下「目录清单」区直接列出这四类来源（带各自标签），用户能看见我们扫了哪些目录。

**对齐口径（本轮的验收标准）**：BAE 下扫出来的东西要和 BAE 自己的解析一致——
目录集合一致（同一批目录、同样的归属：BAE 自带 / After Effects / 已添加）、
条目集合与条数一致（对照 BAE「首选项 ▸ 插件和脚本文件夹」每行「找到 N」）。
做法：目录发现按 BAE 的规则逐条复刻（上表四源），并用 BAE 首选项页的实际输出做对照验证。

#### 1.2.1 BAE 实际怎么解析（「对得上」的准确定义，已从其源码抄出）

**脚本**（`crates/bae-ui-motion/src/scripts.rs`）

| 项 | BAE 规则 | 我们现在的做法 |
|---|---|---|
| 扩展名 | **`jsx` / `jsxbin` / `js`**（忽略大小写，`:208` `EXTENSIONS`）| 只有 `jsx` / `jsxbin` → 缺 `js` |
| 单层扫描 | `installed_scripts(dir)`：只接受 `is_file`，按文件名冷排序（`:217`）| 同层 |
| 递归 | `scripts_below(dir)`：可以看 10 层（`:284` `DEEPEST=10`），**只下到叶子**（每层先收本层文件，再按名排序递归子目录）| 只扫 `Scripts` 与 `ScriptUI Panels` 两层 |
| 跳过的目录 | 名字以 `.` 开头，或 `(…快)`（`name.starts_with('(') && ends_with(')')`）；**顶层**额外跳过 `ScriptUI Panels` / `Startup` / `Shutdown`（`:279` `NOT_LISTED`，面板走 Window 菜单、Startup/Shutdown 不列在菜单里）| 无此规则 |
| 计数 | `count_scripts(dir) = scripts_below(dir).len() + installed_scripts(dir/ScriptUI Panels).len()`（`:232`，面板不递归）| 我们自己的计数 |
| 菜单条数 | 菜单项标题 = **文件名（带扩展名）**，按「BAE 自带 → After Effects → 已添加/环境变量」分组排序（`:305` `menu_item`），同标题去重**先到先得**（`:349`）| 无 |

**预设**（`crates/bae-ui-motion/src/presets.rs`）

| 项 | BAE 规则 | 我们现在的做法 |
|---|---|---|
| 扩展名 | **`ffx` + `baepreset`**（BAE 旧格式，`:36-38`、`is_preset_file`:118）| 只有 `ffx` → 缺 `baepreset` |
| 递归 | `list(folder)`:141：8 层（`depth < 8`），跳过 `.` 开头与 `(…快)` 目录 | 无此规则 |
| 分类 | = 相对根目录的子目录路径（`Text/Animate In`；根下为 `""`）| 我们用一套自定义分类 |
| 名字 | 文件 stem（去扩展名）| 同 |
| 排序 | 先按分类（逐段小写）再按名字小写（`in_order`:159）| 无 |
| 用户预设目录 | **`%LOCALAPPDATA%\BAE\Presets`**（`dirs.data.join("Presets")`:126，首次使用时建）| 我们猜的是 Documents 下的 `User Presets` → 位置不同 |
| 预设总数 | `dirs.data/Presets` + `bae_aex::preset_folders(&added)`（BAE 官方自带的 Presets 目录 + 用户添加的）| 同 |
| 附加来源 | 插件自带的预设（`plugged_presets`，`startup.rs:226`）| 我们无 |

**含义**：
- 「对得上」需要把上面这几条规则（扩展名、递归深度、按名跳过 / 括号跳过、分类=相对子目录、排序）抄到我们的扫描器里；
  只换目录不改规则的话，条数与层级仍然对不上（比如 `ScriptUI Panels` 的 14 条会被我们算两遂、`.js` 少算、`baepreset` 漏扫）。
- 这些规则**只对 BAE 后端生效**（AE 后端保持现状），否则会把 AE 现有的条数改変。
- BAE 与 AE 的**预设目录不同**（BAE=`%LOCALAPPDATA%\BAE\Presets`；AE=Documents/`Adobe/After Effects 20xx/User Presets`）——
  所以「用户预设」这个分类在 BAE 下指向 BAE 自己的目录，不是 AE 的。

### 1.3 命令菜单（清单 ≠ 执行，拆开看）

**清单（可搜索的命令条目）**
- AE：现状——`Dictionaries/<locale>/after_effects_<locale>.dat` 解析 CommandID + 运行时 Win32 菜单树补层级与动态项（CEP 扩展）。保持不动。
- BAE：**本轮不提供这个数据类型**。原因：BAE 无 `.dat` 字典；内嵌 catalog 是另一套编号（AE `ae` 字段 + BAE `script_id`），
  做进来是另一个后端的工程量。所以 BAE 下：
  - `scan_menu_command` / `scan_cep_extension` 不扫描，菜单命令/CEP 类条目为 0；
  - 数据预览页把这两个开关**置灰**并显示提示（新增 i18n：「当前宿主（BAE）暂不支持菜单命令数据」），
    **不静默空**；
  - `config` 里已有的开关值保留不丢（换回 AE 即生效）；
  - 统计里的「菜单/CEP」计数照常显示 0。

**执行（按钮）——本轮不动**
- 保持现状：`main/src/core/sys.rs::apply_menu_command` 仍走 `AEGP_DoCommand(id)`；
  `host/api.jsx::runMenuCommand(id)` 不动；按钮持久化仍按 `cmd`（数字 id）+ `ae_version`。
- 也就是说：AE 里按钮照常；BAE 里因为没有菜单命令数据，本来也不会有菜单类按钮，行为不变。
- 「按钮统一走脚本通道（`findMenuCommandId(标题)` → `executeCommand(id)`）」记为**后续候选**（§4），
  等 BAE 侧命令菜单数据要做时再一起动——两件事绑在一起改才有意义。
- CEP 扩展按钮保持现状（Win32 `WM_COMMAND`，仅 AE 有该数据），不受影响。

## 2. 改动清单（按文件）

| 文件 | 改什么 |
|---|---|
| `host/api.jsx` | 只删掉 `setup` 里的 `_Obsolete` 过滤；`runMenuCommand` **不改** |
| `main/src/data/app.rs` | `AppData` 加 `host_id`（`Ae`/`Bae`/`Unknown`）及访问器 |
| `main/src/core/path_var.rs` | 新增 BAE 路径来源（§1.2 四行）；`ae_install()` 保留为 AE 后端；对外统一暴露「按宿主分派」的目录函数 |
| `main/src/data/loader.rs` | `get_ae_preset_dirs` / `get_ae_script_dirs` / `get_ae_user_version_dirs` 改为按宿主取目录；BAE 后端按 §1.2.1 规则扫（扩展名/递归深度/跳过规则/分类/排序/用户预设目录）；菜单/CEP 扫描在 BAE 下直接返回空并记一次日志 |
| `main/src/core/sys.rs` | **不改**（`apply_menu_command` 保持 `AEGP_DoCommand`）|
| `main/src/ui_cpui/routers/data_preview.rs` | BAE 下菜单/CEP 开关置灰 + 提示；目录清单区标出宿主与 BAE 各类来源 |
| `main/locales/app.yml` | 新增「当前宿主不支持菜单命令数据」等提示；「随当前 exe 路径推断」等措辞改中性（走 `bun run ./scripts/i18n.js`）|
| 文档 | `main/src/data/README.md`、`main/src/platform/README.md`、`main/src/core/README.md` 同步 |

## 3. 分阶段

### P0 宿主识别 + 内置数据收尾
- 检测宿主 id（AE / BAE）：jsx 探针（`app.version`/`app.isoLanguage` 能取到 = 宿主可用）+ 进程特征
  （`bae-aex-runner.exe` → BAE，`AfterFX.exe` → AE）；写入 `APP_STATE.host_id`。
- `host/api.jsx::setup` 去掉 `_Obsolete` 过滤（Rust 侧 `is_obsolete_effect` 独占）。
- 验收：BAE 与 AE 下效果清单条数一致、旧版过滤行为不变；`host_id` 正确。

### P1 文件夹数据 BAE 路径层（主体）
- `path_var.rs` 新增 BAE 路径来源（自身目录 / `preferences.json` 的 `folders.added` / BAE 版 AE 目录发现 / 环境变量登记）。
- `loader.rs` 按宿主取目录；BAE 后端同时按 §1.2.1 抄了的规则扫（脚本：`js` 扩展名 + 递归 10 层 + 跳过 `.`/`(…)` + 顶层跳 `ScriptUI Panels`/`Startup`/`Shutdown` + 计数含 `ScriptUI Panels`；预设：`baepreset` + 递归 8 层 + 分类=相对子目录 + 按分类/名字小写排序）。
- 用户预设目录在 BAE 下改用 `%LOCALAPPDATA%\BAE\Presets`（不是 Documents 下的 `User Presets`）。
- 数据预览页：目录清单在 BAE 下显示四类来源（来源标签与 BAE 偏好页一致：BAE / After Effects / 已添加）。
- 缓存失效：宿主版本变化或 `preferences.json` 的 mtime 变化 → 目录重算、重扫。
- 验收：BAE Win 下能扫到 `<BAE>/Scripts`（含 `ScriptUI Panels`）、`%LOCALAPPDATA%\BAE\Scripts`、
  `%LOCALAPPDATA%\BAE\Presets`、用户添加的目录、以及各 AE 版本目录里的预设/脚本；
  每个目录的条数与 BAE「首选项 ▸ 插件和脚本文件夹」的「找到 N」逐个对得上（脚本按 `count_scripts`，
  预设按 `presets.rs::list`），条目的分类/层级/排序也与 BAE 面板一致；AE 下结果与改前完全一致。

### P2 命令菜单：BAE 不提供数据（执行通道不动）
- BAE 下不扫菜单命令/CEP；UI 开关置灰 + 提示（不静默空）；config 值保留。
- `apply_menu_command` / `runMenuCommand` / 按钮持久化**一行不改**。
- 验收：AE 下菜单命令与按钮行为与改前完全一致；BAE 下菜单命令类为 0 且 UI 有明确提示，其余数据类型正常。

### P3 文案/命名清理 + 验证矩阵
- 「AE」措辞改「宿主」（i18n）；`ae_version`/`ae_language` 语义去 AE 化（改名可缓做，序列化要兼容）。
- 矩阵：AE Win / AE mac / BAE Win / BAE mac × 各开关 × 目录缺失/权限不足。
- 约束：本仓库 AI 只允许 `cargo check`；mac 分支需在 mac 上 `just build-mac` 验证。

## 4. 本轮不做（后续候选）

- **BAE 侧命令菜单数据**：`.dat` 字典在 BAE 不存在；可选来源是 `bae.exe` 内嵌的 `catalog.bin`（可脱机解压，含 ae 原生 id / 中英标题 / 快捷键 / 效果表 / `BAE_ONLY` 标记）
  与运行时原生菜单树（Windows `GetMenu`，含 CEP 扩展等动态项；mac 需 AX 授权）。
- **按钮执行统一脚本通道**：`app.findMenuCommandId(标题)` → `app.executeCommand(id)`，两宿主都支持；
  与上一条绑定，做 BAE 命令菜单时一起改（改动点：`core/sys.rs::apply_menu_command`、`host/api.jsx::runMenuCommand`、按钮持久化键）。
- **CEP 扩展**：现阶段只从 AE 的 Win32 菜单树拿，BAE 下无数据；BAE 日志显示它确实支持 CEP 目录。
- **BAE 内嵌 catalog 的 `BAE_ONLY` / `@keys` / 原生效果 `org.bae.*`** 等「宿主额外」内容。

## 5. 风险与未决

- **（后续做脚本通道时）标题匹配的语言差**：BAE 的 `findMenuCommandId` 只按 `i.title`（英文）或 `bae_ui::tr(title)`（BAE 当前语言）匹配；
  AE `.dat` 给的是 AE 当前语言的标题 → 两边语言不一致时可能匹配不到。缓解：按钮数据记「标题 + 语言」，
  必要时用 `.dat` 的英文标题作副键。本轮不做，但记在案。
- **BAE 目录规则是复刻不是接口**：`preferences.json` 格式、`AppDirs` 路径、`BAE_AEX_PLUGIN_PATH` 都是 BAE 内部实现，
  升版可能变 → 读不到就降级（跳过并记日志），不 panic、不写死路径；长期可向 BAE 上游（Apache-2.0）提只读目录接口。
- **BAE 用户添加的目录可能是网络盘**：BAE 自己给每个目录 10s 超时（`bae-aex/src/lib.rs::ANSWERS`），
  我们也要限时、别卡住主线程。
- **未实测**：BAE 的 `Folder.*` 探针返回值、BAE 用户预设实际位置（本机 `%LOCALAPPDATA%\BAE` 下 `Plug-ins`、`Scripts` 目前为空）、
  mac 的 `~/Library/Application Support/BAE` 布局与 `.app` 上溯。
