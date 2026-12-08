# pcl-patch

解锁 Plain Craft Launcher 2（PCL2）中被限制的 MC 下载与整合包安装功能，覆盖 2.99 系列的两代限制机制。

当前版本 **v1.2.0**（`patch.exe` 文件版本 1.2.0.0），支持 PCL2 `2.99.0.0` / `2.99.0.1` / `2.99.1.0` / `2.99.1.1`。

## 两代机制

PCL2 限制下载的方式换过一次，两次的补丁思路完全不同。

**2.99.0.x —— 编译期裁剪。** `ModSecret` 以 `Public Const RestrictMcDownload As Boolean = True` 声明开关。VB 会把 `Const` 内联并对 `If` 分支做常量折叠，因此：

- 常量本身在全库**没有任何指令引用**（实测 0 处），单独改元数据里的 Constant 值不会改变任何运行行为；
- 受影响的功能代码在官方 exe 里**根本不存在**——入口被折叠成「弹提示 + 抛异常」，后续逻辑被裁掉。

**2.99.1.x —— 运行期判定。** 官方删除了 `RestrictMcDownload`，改用属性 `ModSecret.HasDeveloperKey`：读取配置项后解密比对，结果缓存在静态字段中。公开源码把它写成 `Public Const ... = False`，正式产物里则是完整实现的 getter（46 条指令）。此时：

- 下载、整合包安装等正常逻辑**完整保留**在程序集内；
- 受限入口一律写成 `If Not HasDeveloperKey`，被限制的只是分支走向；
- 因此不需要重建任何方法体，只要让这个 getter 恒返回 `True`。

工具按元数据特征自动判定世代，再走对应路径。

## 支持版本

| 版本 | 状态 | 机制 | 说明 |
|---|---|---|---|
| 2.99.0.0 | 支持 | 编译期常量 | 6 处补丁，第 6 处自动跳过（原版本身没有该隐藏逻辑） |
| 2.99.0.1 | 支持 | 编译期常量 | 6 处补丁全部生效 |
| 2.99.1.0 | 支持 | 运行期属性 | 1 处补丁，一次覆盖 6 个受限入口 |
| 2.99.1.1 | 支持 | 运行期属性 | 同上，已用 2.99.1.1 样本实测 |

判定依据全部取自元数据，不依赖版本号或文件哈希：

- `PCL.ModSecret` 中存在常量字段 `RestrictMcDownload` → 走 2.99.0.x 路径；
- 该字段缺失，且存在 `static Boolean get_HasDeveloperKey()` → 走 2.99.1.x 路径；
- 两者都不满足 → 中止，不产出半成品。

所谓「按 IL 结构特征定位」指的是：旧版靠 `ldstr`/`newobj` 序列、`get_*` → `set_Visibility` 的邻近关系、方法体指令数、`InitializeComponent` 调用点匹配；新版靠类型名 + 成员名 + 签名形状（静态、无参、返回 Boolean）。

## 补丁内容

### 2.99.1.x：运行期开关恒真（1 处）

| 位置 | 修改内容 |
|---|---|
| `PCL.ModSecret.get_HasDeveloperKey()` | 方法体整体改写为 `ldc.i4.1; ret` |

改写时同步清空异常处理区与局部变量表。原方法体内有 `Monitor.Enter` 包裹的静态局部初始化，若只替换指令而保留保护区间，残留的 handler 会指向已不存在的指令，JIT 直接拒绝加载。

该开关被 6 处入口引用，改一处即可全部解除，工具会在输出中逐条列出：

| 入口 | 作用 |
|---|---|
| `ModModpack.ModpackInstall()` | 整合包文件选择对话框 |
| `ModModpack.ModpackInstall(String, String, String)` | 整合包类型分发与安装流程 |
| `PageDownloadInstall.LoaderInit` | MC 版本列表加载（原版与各类加载器） |
| `PageDownloadModify.LoadInstanceFinished` | 已装实例修改页的 MC 版本卡片 |
| `PageDownloadResourceDetail.InitializeStackResourceVersions` | 资源详情页的整合包安装按钮 |
| `FormMain` 内闭包 `_Lambda$__0` | 拖拽整合包到主窗口时的异常提示分支 |

2.99.1.x 不需要额外处理侧栏入口：`PageDownloadLeft..ctor` 已恢复成解锁形态，`PageResource.set_PageType` 也回到按分类显示/隐藏按钮的条件判断。

### 2.99.0.x：6 处（基于 dnlib）

共 6 处（基于 [dnlib](https://github.com/0xd4d/dnlib) 实现）：

| # | 位置 | 修改内容 |
|---|------|----------|
| 1 | `PCL.ModSecret.RestrictMcDownload` | 常量 `True` → `False`（元数据 Constant blob `01` → `00`） |
| 2 | `PCL.PageDownloadInstall.LoaderInit` | 把编译期折叠出的「关闭下载」假 Loader（`LoaderTask` + 提示文案）替换回真正的 `PCL.ModDownload::DlClientListLoader`，恢复 MC 版本列表下载 |
| 3 | `PCL.PageDownloadModify.LoadInstanceFinished` | `CardMinecraft.Visibility` 由硬编码的 `Collapsed`（`ldc.i4.2`）改回 `Visible`（`ldc.i4.0`） |
| 4 | `PCL.ModModpack.ModpackInstall(String, String, String)` | 重建被编译器裁掉的整合包类型分发（CurseForge / HMCL / MMC / MCBBS / Modrinth / 带启动器压缩包 / 普通压缩包），新增 `ModpackInstallDispatch` 静态方法承载分发 |
| 5 | `PCL.ModModpack.ModpackInstall()` | 重建文件选择对话框入口，选中整合包后调用 3 参数重载安装 |
| 6 | `PCL.PageDownloadLeft..ctor` | **仅 2.99.0.1**：构造函数末尾会隐藏「安装」入口、隐藏「资源」标签并把默认子页改成「模组」。截掉 `InitializeComponent` 之后的隐藏代码，恢复成 2.99.0.0 的形态 |

第 6 处的原始形态（2.99.0.1，23 条指令）在 `InitializeComponent` 之后追加了：

```
callvirt  get_ItemInstall()  → set_Visibility(Collapsed)     隐藏「安装」入口
callvirt  get_LabResource()  → set_Visibility(Collapsed)     隐藏「资源」标签
ldarg.0; ldc.i4.2; stfld PageID                              默认子页改成「模组」
callvirt  get_ItemMod()      → set_Checked(true)
```

补丁后恢复为 8 条指令，与 2.99.0.0 一致。

## 使用

```cmd
patch.exe "Plain Craft Launcher 2.exe" patched.exe
```

- 第一个参数：官方原版 `Plain Craft Launcher 2.exe`
- 第二个参数：输出路径（允许已存在，会被覆盖）
- 也可以把 exe **拖到** `patch.exe` 上，输出为 `<原名> Fix<扩展名>`
- 输入与输出不允许是同一个文件
- 生成后可直接替换原文件运行

**本仓库不提供、也不分发任何 PCL2 的二进制文件（无论原版还是补丁版）。** 请自行从官方渠道获取后用本工具打补丁。

## 构建

需要 Windows + .NET Framework 4.x 自带的 `csc.exe`（系统自带，无需安装 SDK），以及 [dnlib](https://www.nuget.org/packages/dnlib) 的 `net45` 版 `dnlib.dll` 放在仓库根目录。

```cmd
build.cmd
```

输出 `patch.exe`。`dnlib.dll` 会作为托管资源**嵌入**到 exe 内，运行时通过 `AssemblyResolve` 从内存加载，因此发布时只需单个 exe，旁边不用放 DLL。

## 校验方式

补丁器内部按特征匹配，匹配失败会明确报错并中止，不产出半成品。打完补丁后建议这样确认：

- **2.99.1.x**：输出中应出现「1/1 开发者密钥开关 → 恒为 True（46 条指令 → 2 条）」以及 6 处受限入口清单；运行产物进入「下载」页，MC 版本列表能正常加载，双击 `.zip` / `.mrpack` 会进入安装流程
- **2.99.0.x**：进入「下载」页，左侧应能看到「安装」入口与「资源」标签（2.99.0.1 原版这两项被隐藏）；双击整合包文件应弹出安装流程，而不是提示「为遵守相关法律法规…」

两种机制对二进制的影响不同，可以用这个口径区分：

| | 2.99.0.x | 2.99.1.x |
|---|---|---|
| 改动规模 | 方法体重建 + 新增方法 + 改异常处理区 | 单个方法体重写 |
| 产物体积 | 与输入接近 | 略小于输入（Fat 方法头压成 Tiny） |
| 元数据类型/方法总数 | 增加（新增分发方法） | 不变 |

## 免责声明

- 本工具仅供学习与研究，请支持原作者。
- 对使用补丁版本产生的一切后果由使用者自行承担。
- PCL2 版本更新后结构可能变化；特征匹配失败时工具会中止而非产出半成品。

## 版本

| 版本 | 变更 |
|---|---|
| v1.2.0 | 增加 2.99.1.x 分支：运行期开关 `get_HasDeveloperKey` 恒真，一次覆盖 6 个受限入口；程序集标识由 `0.0.0.0` 补为 `1.2.0.0`，命令行与用法提示显示版本 |
| v1.1.0 | 支持 2.99.0.1，补丁增至 6 处（新增下载页侧栏入口恢复）；控制台输出改为中文标签；加入 GitHub Actions 构建流程 |
| v1.0.1 | 修复 finally 保护区结束标记缺失导致的 `InvalidProgramException`；移除临时验证工具 |
| v1.0.0 | 首个版本，仅支持 2.99.0.0，5 处补丁 |

## License

MIT
