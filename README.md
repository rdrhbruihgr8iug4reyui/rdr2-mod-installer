# RDR2 模组安装助手 v1.3.4（RDR2ModInstaller）

> **给玩家用的本地 Windows 桌面工具（不是网页，不需要联网）。**
> 这是与 GTA6 模组安装助手完全分开的独立项目：独立源码、独立界面、独立图标、独立版本号和独立发行包，不共用 GTA6 的代码、资源或状态目录。

双击 `Windows/RDR2ModInstaller.exe` 打开：左侧步骤导航 + 右侧单页内容，按 3 步操作：**选择包含 `RDR2.exe` 的游戏根目录 → 导入并勾选 MOD → 安装 / 卸载**。四个 RDR2 前置目录的内容（4 组共 23 个文件）已完整内嵌在 exe 里，断网也能离线安装；完全免费，不锁任何功能。

## v1.3.4 更新（修复切页残影 / 边缘重叠 / 侧栏悬停闪烁）

1. **修复切页后右侧/底部多层残影和重叠边框**：`main.go` `slidePageIn` 每帧移动页面后的 `RedrawWindow`，以及 `showPage` 动画结束对主窗口的整窗重绘，全部补上 `RDW_ERASE`，先擦掉页面滑走后露出的旧帧像素再重绘子控件；`buildUI` 新增 `mw.SizeChanged` 整窗 `RDW_ERASE|RDW_INVALIDATE|RDW_ALLCHILDREN|RDW_UPDATENOW` 重绘，拖动窗口边框后也保持一致。
2. **修复鼠标划过侧栏/按钮时闪屏**：`sidebar_windows.go:33` 侧栏步骤栏由 `PaintNoErase` 改为 `PaintBuffered`；`theme_windows.go`（标题横幅、提示条、按钮、条幅）与 `wraptext_windows.go` 的全部自绘控件统一改为 `PaintBuffered` 缓冲绘制，不再边擦边画。
3. **版本同步**：`core/state.go:15` `Version = "1.3.4"`、`winres/winres.json`（1.3.4.0）、README、使用说明、SHA256SUMS 更新；Windows 实机验证步骤 1→2→3→1 切换后右侧和底部无残影、无重复边框，悬停正常。

## v1.3.2 更新（中英文切换：默认中文，右上角 EN / 中文 按钮）

1. **全界面中英文切换**：默认中文；右上角新增「EN」按钮，点击后窗口标题、左侧步骤、主页面标题/说明/按钮/提示、STATUS、已安装内容面板、运行日志、文件选择器与所有确认/提示弹窗都切换为英文，按钮变为「中文」可切回。语言选择保存到 `%LOCALAPPDATA%\RDR2ModInstaller\ui-settings.json`（`lang`），重启后保持上次语言。
2. **实现位置**：
   - `i18n_windows.go:28` `tr()`（约 450 条中译英 + `步骤 ` / 动态模板替换）、`:79` `registerLabel`（登记可刷新标签源串）、`:120` `toggleLanguage`（翻转语言、保存设置、刷新标签/表格列/窗口标题并重绘）。
   - `theme_windows.go:291` `newHeaderBanner` 自绘 84×30 皮革金边语言按钮并接收点击回调；`progress_windows.go:146/153` `drawTextPx` / `measureTextPx` 统一先翻译再测量，避免英文被截断。
   - `main.go:1249` `refreshTableHeaders` 切换第 2 步表头（MOD 名称 / 识别类型 / 安装状态）；第 2 步工具栏、状态栏、窗口标题、进度条、安装/卸载结果都接 `tr()`。英文按钮加宽（Select all / Select none / Rename display name / Remove selected 完整显示）。
   - `dialogs_windows.go:296` 只装前置弹窗、`:422` 一键卸前置弹窗：标题、四组前置名称与说明、状态行、按钮、未勾选提示均翻译；复选框和底部按钮加宽，英文不截断。
3. **版本同步**：`core/state.go:15` `Version = "1.3.4"`、`winres/winres.json`（1.3.4.0）、README、使用说明、发行包 SHA-256 全部更新；`go test ./...` 通过；Windows 实机验证中英切换、重启持久化、步骤 1→3 与只装前置弹窗无残留中文。

## v1.3.1 更新（未勾选不再误删 + 页面滑入动画 + 文件属性公司名统一）

1. **修复「卸载选中」没勾选却删掉 MOD（核心 bug）**：
   - 原因：下方「已安装内容」框一个都没勾时，旧逻辑会回退去读第 2 步导入列表的勾选状态（导入后默认全勾），所以在已安装框没勾也会触发删除。
   - 现在 `main.go:851` `onUninstallSelected` 只认下方「已安装内容」框的 `installedCheckedIDs()`，回退逻辑和 `notInstalled` 分支已全部删除；一个都没勾时直接弹窗「还没有勾选要卸载的 MOD」（`main.go:870`）并返回，不读写任何文件、没有任何回退路径。需要全清前置+MOD 仍请用「一键卸载」（会先弹确认框并逐个移入回收站）。
   - 一并检查其他操作：「一键卸载」先弹确认框，「一键卸前置」/「只装前置」弹窗内至少勾一组才可确认，「移除选中」未勾选时直接提示，不存在类似的隐式回退。
2. **左侧步骤切换加丝滑横向滑入动画**：
   - `main.go:1028` `freezePageRedraw` / `unfreezePageRedraw`、`:1051` `slideInPage`、`:1140` `showPage`。点侧栏步骤后新页面按方向从右/左侧滑入，230ms、ease-out cubic；每 10ms 轮询新页面实际布局完成（宽>40、高>20）再滑动，最多等 700ms；结束时 `RedrawWindow(RDW_INVALIDATE|RDW_ALLCHILDREN|RDW_UPDATENOW)` 强制整页重绘，避免按钮/状态条残影。
   - 先切可见性再冻结重绘；快速连点用递增 `pageAnimSeq` 让旧动画协程立刻退出；布局超时或异常会解除冻结，页面照常显示，不会白屏。
3. **文件属性公司名统一**：
   - `winres/winres.json` 升到 `1.3.1.0` / `1.3.1`，版本信息语言表改为 `0804`（与 GTA6 工具一致），`CompanyName` = `GTA VI 查询站`、`LegalCopyright` = `© GTA VI 查询站`，并补充 `Comments`；右键 exe → 属性 → 详细信息可核对，不再是一串字母。
4. **版本同步**：`core/state.go:15` `Version = "1.3.1"`，winres、README、使用说明、发行包 SHA-256 全部更新；`go test ./...` 通过；Windows 实机验证步骤 1→2→3 切换动画、未勾选「卸载选中」弹窗且文件全部保留。

## v1.3.0 更新（MOD 真删 + 自动拆包 + 根目录已有 MOD 自动识别 + 单独一键卸前置）

1. **修复「卸载选中的 MOD」后文件还在（核心 bug）**：
   - 原因：导入的包（例如 `WesternPhotoAlbum.zip`）里的 `.asi/.ini` 在目录里已经有一份**内容完全相同**的手动旧文件时，以前安装会把它们当作“已一致跳过”，但没有写进 `state.json` 的安装记录；随后卸载只按记录删除，结果删 0 个文件，还清掉了界面上的 MOD 条目，文件永久变成“野文件”。
   - 现在 `BuildPlanWithSelection` 遇到同名、SHA-256 相同的 MOD 文件会标记 `Adopt`（`core/plan.go:154`），`ExecutePlan` 把它们登记为本工具管理的 MOD 文件（`core/install.go:74`，`InstallResult.Adopted` 计数，`core/types.go:184`），安装完成提示会写明“目录里已有同内容文件，登记为已安装 x 个”。
   - 卸载时按记录真实移入回收站；同时把该 MOD 根目录 `.asi` 旁边运行时生成的同名 `.log`（如 `WesternPhotoAlbum.log`）一并清理（`core/uninstall.go:156` 里的 `companionLogs` 逻辑），避免卸完还剩一个日志让人以为没删掉。
   - 已有不同版本的手动根目录 `.asi` / `.ini` 不再死拦：识别为外部 MOD 后先备份再覆盖，旧文件保留在 `backups` 记录中；`RDR2.exe` 等未知游戏文件仍然拦下不动（`core/plan.go:172`）。
2. **导入 zip / 7z / rar 自动拆包按内部结构放**：
   - 压缩包解压到导入缓存后，按内容自动分类：LML 结构（`install.xml` / `lml/` / `replace/` / `stream/`）→ 装到 `lml\<Mod名>\...`；含 `.asi` → 根目录（附属 `.ini/.log/...` 和同名子目录一起）；含 `.dll`（非 LML）→ `scripts\`；`bin/`、`plugins/`、`asi/` 等去掉前缀后按相对路径释放。
   - **新增通用兜底 `ModTypeLoose`（「原样释放到根目录」，`core/types.go`、`core/classify.go:35`）**：没有专用结构、也不是 `.cs` 源码包的模型/贴图/音频/杂项压缩包，会按包内相对目录结构原样释放到游戏根目录，不再直接判“无法识别”。
   - 修复单顶层目录被误剥离：`singleContentRoot`（`core/archive.go:239`）遇到 `lml/`、`scripts/`、`replace/`、`stream/`、`bin/`、`plugins/`、`asi/`、`data/`、`loose/`、`rpf/`、`mods/` 这些结构目录时保持原样，不再把有意义的顶层目录剥掉。
3. **自动扫描游戏根目录里已有的 MOD 并真实删除（不用先经本工具安装）**：
   - 新增 `core/external.go:56` `ScanDiskMods`：扫描未被本工具记录的外部 MOD 并按可勾选条目归组：
     - 根目录顶层 `.asi` 插件（排除 2 个前置钩子文件）+ 同 basename 的 `.ini/.log/.json/.xml/.cfg/.config/.dat/.txt` 以及同名子目录；
     - `scripts\` 下 `.dll` 脚本 + 同名附属文件，以及 `scripts\` 下的子文件夹；
     - `lml\` 下每个模组文件夹（排除内置 `Online Content Unlocker`）。
   - `main.go:226` `refreshModState` 把这些条目合并进「已安装内容」，显示为「MOD · 名字（外部已安装）」；`core/external.go:324` `UninstallDiskMods` 会重新扫描校验 ID 后把选中文件移入 Windows 回收站，并清理变空目录。
   - `main.go:845` `onUninstallSelected` 同时处理本工具记录 MOD 和外部扫描 MOD；`main.go:793` `onUninstallAll` 的「一键卸载」也会把外部 MOD 计入并清空。存档、`RDR2.exe`、未知文件永远不碰。
4. **新增「一键卸前置」按钮（只删前置，MOD 全保留）**：
   - 第 3 步按钮行现在是 6 个：一键安装 / 只装前置 / 只装 MOD / **一键卸前置** / 一键卸载 / 卸载选中。
   - `main.go:946` `onUninstallPrereqs` → 弹窗 `dialogs_windows.go:420` `chooseRDR2PrereqUninstall`：四组前置独立复选框，**当前目录装有文件的组默认勾选**，没装的组置灰；可全选/全不选，至少勾一组才能确认。
   - 核心 `core/external.go:303` `ScanUninstallPrereqs` 统计每组实际存在的文件；`core/external.go:423` `UninstallPrereqs` 只把选中组的已知前置文件（不管是不是本工具装的、有没有记录）和该组自己的日志/标记/LML 状态文件移入回收站，删除对应 state 记录，**MOD 文件（含外部 MOD）和存档完全不动**。
5. **「卸载选中」与「一键卸载」口径更清楚**：
   - 卸载选中：只删下方勾选的 MOD（本工具安装的只删未被改动的文件；外部 MOD 按扫描文件直接移入回收站），前置保留。
   - 一键卸载：前置 + 全部 MOD（含外部识别）+ 附属日志/标记全清，全部进回收站。
6. **版本同步**：`core.Version = "1.3.0"`（`core/state.go:15`）、`winres/winres.json`（`1.3.0.0`）、README、使用说明、发行包 SHA-256 全部更新。

## 发行包内容

```
RDR2ModInstaller-1.3.4/
├─ README.md                      本文件（功能、边界、关键源码位置与行号）
├─ 使用说明.txt                   玩家快速上手说明
├─ SHA256SUMS.txt                 发行版 exe 的 SHA-256 校验值
└─ Windows/
   └─ RDR2ModInstaller.exe        v1.3.4 主程序（Windows x64）
```

- 主程序 SHA-256：见 `SHA256SUMS.txt`
- 文件版本 / 产品版本：`1.3.4.0`
- 定位：完全免费、不锁功能、不自动下载任何第三方 MOD；只处理玩家显式导入并勾选的包。
- 独立状态目录：`%LOCALAPPDATA%\RDR2ModInstaller\`（`state.json` / `catalog.json` / `imports/` / `backups/`），与 GTA6 工具互不干扰。

## 三步流程

### 第 1 步：选择游戏目录

- 只认游戏根目录里的 `RDR2.exe`，不识别外置启动器，**不会自动创建 `Mods` 文件夹**。
- 「浏览选择」打开自绘全盘文件夹选择器（支持所有本机磁盘、路径输入跳转、上一级）；「自动查找」动态枚举本机固定磁盘并扫描常见 RDR2 / Steam / Rockstar / Epic / Xbox 安装路径及浅层目录。
- 目录确认后立即校验并显示核心前置三组（11 文件）与在线解锁器（12 文件）状态；手动放入的前置也按组显示已就绪 / 部分匹配。
- 启动时自动恢复上次目录并核对已安装内容，同时扫描根目录/`scripts`/`lml` 中已有的外部 MOD。

### 第 2 步：导入并勾选 MOD

- 支持 `.asi`、`.dll`、`.zip`、`.7z`、`.rar`（可多选）。导入的包复制到 `%LOCALAPPDATA%\RDR2ModInstaller\imports\` 并记入 `catalog.json`，重启后仍在。
- 自动识别规则（`core/classify.go:35`）：
  - **LML 包**：含 `install.xml`，或顶层有 `lml/`，或顶层有 `replace/` / `stream/` 资源目录 → `lml\...`（包名优先读 `install.xml` 显示名）。
  - **ASI 插件**（含 `.asi`）→ 游戏根目录；同包附属文件按相对结构一起安装，文档过滤。
  - **ScriptHookRDRDotNet 脚本**（含 `.dll` 且非 LML 包）→ `scripts\`（包内已有 `scripts/` 前缀保留）。
  - **通用压缩包（`ModTypeLoose`）**：没有专用结构且不含 `.cs` 源码 → 按包内相对路径原样释放到游戏根目录，显示「原样释放到根目录」。
  - **无法自动识别**：仅 `.cs` 源码包、只有说明文档的空包 → 标为「无法自动安装」并写原因，不能勾选。
- 工具栏：`导入 MOD 文件…`、`全选`、`全不选`、`重命名显示名`、`移除选中`。双击行或点重命名可设中文显示名（只改 `catalog.json` 的 `displayName`，真实文件名不变，弹窗有提示）。

### 第 3 步：安装 / 卸载

六个按钮从左到右：

1. **一键安装**：写入全部 4 组内置前置（23 文件）+ 所有已勾选 MOD；目录里已有同内容 MOD 文件会登记为已安装。
2. **只装前置**：弹窗自选四组前置组件（默认全不勾、不强制，可全选/全不选，至少勾一组）。
3. **只装 MOD**：只装已勾选 MOD，不碰前置。
4. **一键卸前置**：弹窗勾选要卸的前置组（当前装有的组默认勾选），只把选中组前置文件及该组日志/标记移入回收站，**MOD 和存档全部保留**。
5. **一键卸载**：扫描确认后把前置 + 附属文件 + 全部 MOD（本工具安装的 + 外部扫描到的）移入回收站，只清理变空文件夹。
6. **卸载选中**：只卸载下方「已安装内容」里勾选的 MOD（含外部已安装 MOD），前置保留。

「已安装内容」面板显示四组前置状态 + 虚线分隔 + 已安装 MOD 列表（本工具安装的显示文件摘要，外部扫描的标注「外部已安装」）；都可勾选，配合「卸载选中」真实删除；游戏目录里手动删除的 MOD 会从列表消失。

## 内置前置（不依赖外网）

四个前置目录共约 5.4 MB 原始文件已全部嵌入 exe（`assets/rdr2prereq/`，`assets/assets.go` 使用 `//go:embed rdr2prereq`）；安装时逐文件校验内嵌 SHA-256 后写入，不下载任何东西。

| 组 | 文件数 | 文件 |
|---|---:|---|
| 脚本钩子 | 2 | `dinput8.dll`、`ScriptHookRDR2.dll` |
| 脚本插件 | 4 | `ScriptHookRDRDotNet.asi`、`ScriptHookRDRDotNet.ini`、`ScriptHookRDRNetAPI.dll`、`ScriptHookRDRNetAPI.xml` |
| Mod 加载器 | 5 | `vfs.asi`、`ModManager.Core.dll`、`ModManager.NativeInterop.dll`、`NLog.dll`、`lml.ini` |
| 在线解锁器 | 12 | `lml/Online Content Unlocker/` 下 12 个文件 |

合计 23 个内置前置文件；「一键卸载」额外清理 7 个已知附属文件（`_PLACE ALL THIS IN THE GAME ROOT`、`ScriptHookRDR2.log`、`ScriptHookRDRDotNet.log`、`ScriptHookRDRDotNet.asi.disabled`、`ModManager.log`、`lml/mods.xml`、`lml/patterns.dat`）。

## 安全设计与卸载口径

- **绝不碰存档**：不会扫描、改写、移动或删除 `saves\` 等存档目录，也不动 `RDR2.exe` 和未知文件。
- **删除全部进回收站**：`recycle_windows.go` 用 `SHFileOperationW`（`FO_DELETE` + `FOF_ALLOWUNDO`），失败则保留并提示，不改成永久删除。
- **外部 MOD 识别边界**：根目录 `.asi`（排除内置钩子）+ 同名附属文件/目录、`scripts\` 的 dll/子目录、`lml\` 子目录（排除内置解锁器）；只识别这些常见位置，不认识的根目录文件不动。
- **同内容才登记（Adopt）**：只有 SHA-256 完全一致的已有 MOD 文件会被登记为已安装；不同内容的外部文件在覆盖前会备份并提醒。
- **预检先于写入**：校验游戏目录、目标冲突、跨 MOD 同路径不同内容、路径占用等；预检失败不写文件。
- **事务式写入与回滚**：写入失败按 journal 恢复本次写入/备份的文件。
- **只清理空目录**：`os.Remove` 只删空目录，非空即停。

## 诚实边界

- 覆盖 RDR2 常见前置体系下的 ASI、ScriptHookRDRDotNet `.dll`、LML 包以及通用压缩包原样释放；**不宣称 100% 全量兼容**。
- 仅 `.cs` 源码包不会自动编译安装；带密码压缩包不支持；7z/rar 支持未加密包。
- 外部 MOD 仅自动识别根目录 `.asi`、`scripts\`、`lml\` 这三类常见位置，其他位置请手动处理。
- 重命名只改工具内显示名，真实文件名永远不变。

## 关键源码文件与行号（v1.3.4）

- 入口与 UI（`main.go`）：
  - `:1475` `buildUI`、`:1522` `main`；`:1249` 第 1 步、`:1311` 第 2 步、`:1382` 第 3 步（6 按钮行 + 进度条 + 已安装内容）。
  - `:232` `refreshModState`（state MOD + 外部扫描 MOD 合并）、`:278` `refreshGameStatus`、`:631` `modDisplayName`。
  - `:702` `onInstall`（安装完成显示 Adopt 计数）、`:799` `onUninstallAll`（含外部 MOD 计数）、`:851` `onUninstallSelected`（只认已安装框勾选；`:870` 未勾选弹窗）、`:933` `onUninstallPrereqs`（一键卸前置）、`:976` `finishUninstall`。
  - `:1028` `freezePageRedraw` / `unfreezePageRedraw`、`:1051` `slideInPage`（230ms 滑入 + 轮询布局 + 结束整页重绘）、`:1140` `showPage`（页面切换与动画序号）、`:1202` `updateSidebar`。
- 外部 MOD 与前置卸载（`core/external.go`）：
  - `:56` `ScanDiskMods`、`:81` `scanDiskModsWithCovered`、`:303` `ScanUninstallPrereqs`、`:324` `UninstallDiskMods`、`:423` `UninstallPrereqs`、`:578` `isModAdoptableRel`。
- 安装计划 / 执行 / 卸载（`core/`）：
  - `plan.go:41` `BuildPlanWithSelection`（`:154` 同内容 Adopt、`:172` 外部文件备份覆盖许可、`:198` `HasWork` 把 Adopt 算作工作）。
  - `install.go:19` `ExecutePlan`（`:74` 登记 Adopt 文件并计入 `Adopted`）。
  - `uninstall.go:30` `ScanUninstallAll`（`:129` 纳入外部 MOD）、`:156` `Uninstall`（`:241` 一键卸载清理外部 MOD、同名 `.log` 伴随清理、回收站）。
  - `types.go`：`ModTypeLoose`、`Action.Adopt`、`InstallResult.Adopted`。
- 拆包与分类（`core/`）：
  - `archive.go:239` `singleContentRoot`（保留结构目录）、`:65` `ExtractArchive`（zip/7z/rar）。
  - `classify.go:35` `classifyPackage`（LML/ASI/DotNet/`ModTypeLoose` 兜底/仅 `.cs` 不支持）、`:330` `ImportMod`。
- 界面面板与弹窗：
  - `installed_windows.go:485` `refreshInstalledPanel`（外部 MOD 行）、`:422` `updateInstalledSummary`。
  - `dialogs_windows.go:294` `chooseRDR2PrereqSelection`（只装前置四组自选）、`:420` `chooseRDR2PrereqUninstall`（一键卸前置四组自选）。
  - 版本与文件属性：`core/state.go:15`（`Version`）、`winres/winres.json`（`CompanyName` / `LegalCopyright` = `GTA VI 查询站`、版本 1.3.4.0、语言 0804）。
  - `ui_icon_windows.go:12/27` 官方图标加载与应用；`sidebar_windows.go:94` 侧栏官方图标。
- 中英文切换：`i18n_windows.go:28` `tr()`、`:79` `registerLabel`、`:120` `toggleLanguage`（保存 `ui-settings.json`）；`theme_windows.go:291` 右上角语言按钮；`progress_windows.go:146/153` 绘制与测量统一翻译；`main.go:1249` 表头刷新；`dialogs_windows.go:296/422` 只装前置/一键卸前置英文弹窗。
- 测试：`core/core_test.go`、`core/reconcile_test.go`、`core/selection_test.go`、`core/external_test.go`（新增：已有同内容 MOD 登记后卸载真删、外部 MOD 扫描与选中删除、只卸前置保留 MOD、通用包与结构目录保留）。

## 构建命令（维护用）

```bash
cd RDR2ModInstaller/winres
/tmp/bin/go-winres make --in winres.json --arch amd64 --out ../rsrc
cd ..
GOPROXY=https://goproxy.cn,direct GOFLAGS=-mod=mod GOOS=windows GOARCH=amd64 \
  /opt/go/bin/go build -trimpath -buildvcs=false -ldflags '-H windowsgui -s -w' \
  -o dist/RDR2ModInstaller.exe .
```

版本号按三段式递增并同步 `core.Version`、`winres/winres.json`、README、使用说明与发行包 SHA-256。`go-winres` 生成 `rsrc_windows_amd64.syso` 后需一起提交/构建。
