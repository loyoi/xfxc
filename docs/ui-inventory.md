# 旧界面屏幕清单（迁移到 cpui 前逐屏确认）

来源：`F:/rust/XFXConsole-Copy`（egui 版，HEAD `8d7311a`），`main/src/ui` 共 10,564 行。
本文是**行为清单**，不是设计稿：每屏列出「有什么 / 怎么交互 / 对应旧文件 / cpui 能不能直接做」。
请在第七节勾选取舍。

---

## 一、窗口层（宿主，不是界面）

| # | 行为 | 旧实现 | 当前 cpui 宿主 |
|---|---|---|---|
| W1 | 跟随鼠标所在屏幕弹出、夹取到工作区 | `platform/window/windows/mod.rs` `reposition_near_cursor` | ✅ 已实现 |
| W2 | 无边框弹窗 + 不抢 AE 任务栏条目 | `WS_POPUP` / `WS_EX_TOOLWINDOW` | ✅ |
| W3 | 显示时记住并恢复 AE 原焦点 | `previous_focus` + `SetFocus` | ✅ |
| W4 | 失焦自动隐藏（设置里可关） | `suppress_focus_hide` / `modal_focus_protect` | ❌ 未接（`WM_ACTIVATE`/`WM_KILLFOCUS`） |
| W5 | 窗口锁定（点别的窗口也不关） | `window_locked` 状态 + 状态栏开关 | ❌ 未接 |
| W6 | IME 组字 + 候选窗定位 | 旧 `windows/input.rs` | ✅ 刚接上 |
| W7 | 多显示器 / DPI 变化重建 | `WM_DPICHANGED` | ✅ |
| W8 | 剪贴板（文本 Ctrl+C/V、图片导出到剪贴板） | `platform_output.commands` | ❌ 未接（`FrameOutput.clipboard`） |
| W9 | 鼠标指针形状（手型/文本 I 形/缩放） | `translate_cursor` | ❌ 未接（`FrameOutput.cursor`） |
| W10 | 拖文件进窗口（`dropped_text`） | XfxcDnd / 拖放 | ❌ 未接 |
| W11 | 全局快捷键唤起窗口（`force_shortcut` 设置项） | `platform/hotkey` + `core/sys.rs` | ⚠️ 命令通道在，菜单点击可用；快捷键待验 |

---

## 二、主面板 Dashboard（核心屏，占全部使用量的 90%）

布局：`Panel::top` 搜索栏 → `Panel::bottom` 状态栏 → 中间区（**搜索框空 = Tab 栏 + 快捷宫格；有字 = 结果列表**）
旧文件：`routers/dashboard.rs`（43 行，纯拼装）、`components/` 5 个文件

### 2.1 搜索栏（`search_bar.rs` 235 行）
- 左：Logo 图标、数据源筛选按钮（`Filter` 图标，弹出勾选菜单：显示/隐藏各类数据源，`filter_show_all` / `filter_hide_all`）
- 中：搜索输入框（placeholder「输入名称 / 拼音 / 首字母搜索」，实时过滤，字号 body 13）
- 右：清空按钮（`Close`）、设置齿轮（进 Settings 路由）、导出菜单
- 导出菜单（`searchbar.export_*`）：复制到剪贴板 / 全分辨率 / JPG / PNG / WebP / 「需会员」置灰项 —— 依赖 `aeapi::SaveImageConfig`
- 细节：`Alt` 按下时按钮显示快捷键角标；工具栏按钮用 `hover_popup` 显示气泡说明

### 2.2 结果列表（`search_results.rs` 260 行）
- 最多显示 **50 行**（`MAX_DISPLAY_ROWS = 50`），单行高 26px，虚拟滚动
- 每行：左侧类型徽章（16px，按数据源着色）、名称（收藏别名显示为「原名（别名）」）、行尾来源标签（数据源细节）
- 选中行高亮，↑/↓ 移动（循环），Enter 执行，Esc 关窗
- 行内动作：点击执行、右键菜单（收藏/取消收藏、加入快捷宫格 `results.add_to_button`）、点击星标切收藏
- 空态：`results.no_results` 文案 + 右下角 `FXConsole` 水印

### 2.3 状态栏（`status_bar.rs` 166 行）
- 左：窗口锁定开关；中间：库总量（`statusbar.library_count`）、刷新按钮（`Reload` 图标，重建索引）、WebDAV 同步状态图标（点击进设置）
- 右：结果数（`statusbar.result_count`）
- 快捷宫格拖拽排序时：状态栏内容整体替换为居中提示（`statusbar.drag_sorting`）

### 2.4 Tab 栏（`tab_bar.rs` 430 行，最重的一个组件）
- 快捷宫格分页条，固定 22px 高；Tab 可横向滚动
- 单击切换；中键/右键关闭？——实际是「添加/重命名/删除在统一管理页处理」，Tab 栏本身只做切换 + 溢出滚动 + hover 提示
- Tab 与宫格内容、`active_tab` 持久化绑定（`AppConfig.quick_grid_pages`）

### 2.5 快捷宫格（`quick_grid.rs` 283 行）
- **4 行 × 5 列 = 20 格固定槽位**，每 Tab 一页
- 空格子：`quick_grid.empty` 占位
- 单击：执行该项命令并关窗（`apply_data` + `should_close`）
- 长按 **500ms** 起拖（`xfxc-dnd`）：源格黄框、目标格蓝框、松手对换/搬移，持久化 `swap_grid_item`
- 右键菜单：编辑（跳 `EditButton` 路由）、删除（二次确认 `confirm_delete_named`）
- 数字键 `1`–`0` 直接触发前 10 格；`Tab` / `Shift+Tab` 翻頁

---

## 三、设置区（6 个子页 + 2 个许可流程页）

统一外壳 `page_scaffold.rs`（159 行）：顶部 Header（返回箭头 + 标题）/ 中间滚动内容 / 底部版本号（可点击查更新，有新版本时高亮）。

### 3.1 设置首页（`settings.rs` 403 行）
按「界面 / 行为 / 数据 / 许可」分组的设置行（每行 = 标题 + 说明 + 控件，右侧值）：

| 行 | 控件 | 说明 |
|---|---|---|
| 界面语言 | 下拉（5 语言） | 即时生效并持久化 |
| 界面主题 | 下拉 dark/green/orange | **会员功能**，非会员置灰 + 「会员专享」 |
| 界面缩放（DPI） | 百分比输入框 50–300，空=跟随系统 | 失焦/回车提交，非法输入回填 + toast，**下次显示窗口生效** |
| 默认输入法 | 三选一（默认/中文/英文） | `ImeDefaultState`，进设置页时应用 |
| 自动检查更新 | 开关 | 每会话首次显示检查一次 |
| 快捷键 | 开关 + 提示文案 | `force_shortcut` |
| 数据管理 | 列表 | 进收藏夹管理 / Tab 页管理 / 数据预览 / 设备管理 / WebDAV 同步 |
| 许可 | 显示当前模式 + 清除许可 | 进 Purchase |
| 退出设置 | 按钮 | 返回 Dashboard |

### 3.2 收藏夹管理（`favorites.rs` 211 行）
收藏项列表（名称 + 命令），行内改名、删除、保存；空态 `favorites.empty`。

### 3.3 Tab 页管理（`tab_manager.rs` 451 行）
Tab 列表 + 新建（名称输入，`add`/`cancel`）+ 重命名 + 删除（二次确认）+ 切换；显示每页按钮数；免费版上限 / 最大上限提示。

### 3.4 编辑宫格按钮（`edit_button.rs` 522 行）
表单：名称 / 分类 / 命令（cmd）/ Tab / 类型（命令 or 打开目录/路径），校验（空、超长、路径不存在、变量未解析如 `$(ae)`），路径变量提示；保存/取消/成功 toast；`title_add` / `title_edit` / `title_copy` 三种标题。

### 3.5 设备管理（`device_manager.rs` 760 行）
当前设备卡片 + 设备列表（名称、平台、当前标记），改名 / 删除（确认）/ 刷新 / 购买席位（超上限时 `device.max_devices` → 跳 Purchase）；需邮箱/令牌登录态。

### 3.6 WebDAV 同步配置（`webdav_config.rs` 563 行）
两个 Tab：**配置**（服务器地址 / 用户名 / 密码（可显示隐藏）/ 命名空间 / 自动同步开关 / 强制同步 / 测试连接 / 保存）与 **日志**（历史记录列表、清空）；上传 / 下载确认弹窗；状态行（idle / syncing / error）。

### 3.7 数据预览（`data_preview.rs` 557 行）
两个 Tab：**数据**（9 类扫描开关 + 各类条数统计 + 扫描按钮 + 排除过时项）与 **附加源**（glob 源列表、语法提示、预设目录/脚本目录缺失提示）；导出统计到桌面。

### 3.8 许可页（`purchase.rs` 833 行，最重）
三个 Tab：**在线许可**（邮箱 → 发验证码 → 验证码 → 注册/激活，多步骤状态机 + 错误码文案 + 联系 QQ/Bilibili/文档）、**离线许可**（粘贴码验证）、**免费许可**（说明 + 开始使用）。
配套 `verifying.rs`（32 行）：在线校验未返回时的纯等待页（spinner + 文案），结果回来自动跳转。

---

## 四、弹层与全局反馈

| # | 弹层 | 旧文件 | 内容 |
|---|---|---|---|
| P1 | 更新弹窗 | `components/update_dialog.rs` 220 行 | 新版本号/更新说明/立即更新/忽略此版本/最新版提示 |
| P2 | 同步冲突弹窗 | `app.rs` `render_conflict_popup` | 逐条选本地/云端，批量解决 |
| P3 | 同步初始化弹窗 | `app.rs` `render_sync_init_popup` | 首次同步三选一 |
| P4 | 刷新报告 | `app.rs` `render_refresh_report_popup` | 各类扫描条数汇总 |
| P5 | Toast | `egui-toast` | 保存成功/失败/DIP 非法等轻提示 |
| P6 | 通用确认弹窗 | `utils/popup.rs` 255 行 | 标题+正文+确定/取消，Esc 关闭 |
| P7 | 加载遮罩 | `utils/loading.rs` 221 行 | 转圈 + 文案，阻止交互 |

---

## 五、全局输入约定

- `1`–`0`：快捷宫格前 10 格
- `Tab` / `Shift+Tab`：宫格翻页（仅搜索框为空时）
- `↑` / `↓`：结果列表选择（循环）；`Enter`：执行；`Esc`：关窗
- 各子页 `Esc`：返回上一级路由
- `Alt`：显示工具栏按钮的快捷键角标
- 数字键在输入框内**不**触发宫格（旧实现靠 `consume_key` + 剔除文本事件，这点 cpui 侧要等价处理）

---

## 六、cpui 落地映射

| 旧件 | cpui 现成能力 | 结论 |
|---|---|---|
| 搜索框 | `text_input` + `placeholder`（T1 实测过组字/下划线） | 直接可用 |
| 结果列表 | `Table` / 虚拟 `List` + `Badge` | 直接可用（50 行无需虚拟，但保留虚拟更稳） |
| Tab 栏 | `Tabs` / `Segmented` | 需要自定义：可滚动 + 溢出处理 |
| 快捷宫格 20 格 | `Reorderable`（拖拽排序，含长按阈值？需查） | 需实测长按 500ms 语义 |
| 右键菜单 | `ContextMenu` | 直接可用 |
| 各处下拉 | `Select` / `Combobox` | 直接可用 |
| 确认弹窗 | `Dialog` | 直接可用 |
| 设置子页外壳 | 自绘 `column` + `Resizable`/滚动 | 简单 |
| Toast | `Toast` | 直接可用 |
| 加载遮罩 | `Spinner` / `Skeleton` | 直接可用 |
| 图标（9 种 SVG：close/cloud/cloud-sync/download/filter/logo/reload/search/setting） | `cpui-icons` 内置几何或 `Painter`/`Path` 自绘 | **要重做**：cpui 不解析任意 SVG |
| 主题 dark/green/orange | `Theme`（纯 pub 字段结构体） | 需重写配色映射（旧 `theme.rs` 588 行） |
| i18n（5 语言、`t!` 宏、`scripts/i18n.js`） | 与 UI 库无关 | 保留，渲染点重绑 |
| 拖拽排序引擎 `xfxc-dnd`（已删） | `Reorderable` | 行为差异需对齐（500ms 长按、黄/蓝高亮） |

---

## 七、需要你拍板

1. **哪些屏幕保留？**（尤其 Settings 里的 device_manager / webdav / data_preview / purchase —— 都是重页面，占 routers 的 70%）
2. **主题**：还做 dark/green/orange 三套 + 会员限制吗？还是先只做 dark？
3. **快捷宫格**：长按 500ms 起拖这个交互保留吗？（cpui `Reorderable` 默认是按住即拖）
4. **图标**：9 个 SVG 是你重新给一套，还是我用 cpui 的 `Path` 按原样描一遍？
5. **许可/购买页**：这次迁移要不要一起搬（涉及在线校验、设备、WebDAV 网络栈）？
6. **窗口层待补的 W4/W5/W8/W9**（失焦隐藏、窗口锁定、剪贴板、光标形状）放在第一批做吗？
