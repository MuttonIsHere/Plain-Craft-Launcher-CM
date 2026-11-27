# Plain Craft Launcher CM

基于 [OpenPCL](https://github.com/CortexaX/OpenPCL)（PCL2 的开源整理版）二次开发的定制启动器，代号 **PCL-CM**。

在上游功能的基础上重做了联机、界面特效、下载体验等部分，同时修掉了上游和定制过程中积累的一批崩溃与卡顿问题。仓库里的内容是**完整源码**，可直接编译。

> 本仓库不是官方 PCL2 项目，与原作者、官方社区无隶属关系。`Plain Craft Launcher`、`PCL`、`PCL2` 等名称及相关权益归原作者与对应权利人所有。

---

## 定制功能

### 联机（陶瓦 / EasyTier）

| 功能 | 说明 |
| --- | --- |
| 内置联机核心 | 直接调用 EasyTier，不再外挂 `terracotta.exe`，开房/进房全在启动器内完成 |
| 联机房间页 | 独立的房间面板：房主状态、成员列表、房间号与直连地址一目了然 |
| 房间预设 | 可以把「模式 / 作弊开关 / 名称」存成预设，下次一键开房 |
| 自动发现 | 自动扫描 Minecraft 的「对局域网开放」端口并建立转发，不用手填端口 |
| 崩溃隔离 | 联机核心进程异常时给出明确提示，不会把整个启动器带崩 |

### 界面与视觉

| 功能 | 说明 |
| --- | --- |
| 液态玻璃 | 卡片/面板的玻璃质感背景，带高光跟随 |
| 玻璃折射 | 用 Perlin 噪声生成折射扰动图，模拟真实玻璃的屈光 |
| 视频背景 | 支持自定义 mp4 作为启动器背景（设置里可选文件） |
| 视觉样式 | 多套配色/圆角/模糊强度，可单独开关各特效 |
| 动画效果 | 「极速 / 轻盈 / 标准」三档，低配机器可直接降到极速 |

### 下载与资源

| 功能 | 说明 |
| --- | --- |
| 下载速度设置 | 内置限速开关，改动立即对正在进行的下载生效 |
| 下载源选择 | 可切换下载源/镜像，失败自动回退 |
| 实例资源页 | 在实例详情里直接管理资源包、光影、模组，支持从文件安装 |
| 皮肤库 | 本地皮肤收藏夹，支持导入、切换、预览 |
| 前置依赖检测 | 装模组时自动读 `fabric.mod.json` / `mods.toml` 的依赖，缺前置直接提示 |

### 其他

- 实例锁：同一实例不会被重复启动，避免存档被两个进程同时写坏
- 启动计时：记录从点击启动到游戏窗口出现的耗时，方便定位卡在哪一步
- 反馈页：内置作者信息与反馈入口

---

## 已修复的问题

| 问题 | 原因 | 处理 |
| --- | --- | --- |
| 打开「下载 / 资源」页必崩：`System.MissingFieldException: 找不到字段 PCL.MyVirtualizingElement`1.Initializer` | 发布时对主程序做了私有字段混淆，把泛型类的字段引用改坏了（源码本身没问题） | 停止对主程序做字段混淆；发布产物改为未混淆编译结果 |
| 鼠标移动/切页时明显掉帧 | 窗体光斑和卡片高光都挂在 `MouseMove` 上，每次事件都新建动画对象，一秒上千个 | 按 40~45ms 节流，动画对象创建量降 5~8 倍，观感几乎无差 |
| 卡片玻璃贴图生成时 CPU 打满 | 每张卡片都按像素重算两遍 Perlin 噪声，同尺寸卡片结果完全重复 | 按输出尺寸缓存噪声场，命中后只做采样，耗时降到约 1/10 |
| 开房后一直停在「正在扫描」 | `WaitForMinecraftLanPort` 没有超时，不点「对局域网开放」就无限等 | 加 5 分钟上限并给出提示 |
| 加入房间经常失败 | 界面只等 50 秒就重置，而核心层握手最长要 255 秒 | 统一改为 300 秒 |
| 开房失败后 `easytier-core.exe` 残留 | 4 条失败分支只 `Return` 没有 `Dispose` | 所有分支补齐资源释放 |
| Forge 环境误报缺少前置 | Fabric 分支过滤了 `minecraft/forge/java`，Forge 分支没过滤 | 补上过滤与去重 |
| 个别位置空值崩溃 | `GetHostPlayersJson`、`PresetDisplay` 未判空 | 补 `NullReferenceException` 防护 |

---

## 目录结构

```
Plain Craft Launcher 2.sln          解决方案（VS2022 打开即可）
Plain Craft Launcher 2/             启动器主工程（VB.NET / WPF）
├─ Modules/                         启动器逻辑
│  ├─ ModTaowa*.vb                  联机：房间、核心、EasyTier 封装
│  ├─ Minecraft/                    实例、启动、模组、前置检测、联机预设
│  └─ Visual/                       玻璃、折射、视频背景、视觉样式
├─ Controls/                        自绘控件（虚拟化列表、卡片、页面容器）
├─ Pages/                           各功能页面（下载、实例、联机、设置…）
├─ Images/                          图标、头图等资源
└─ Resources/                       运行时依赖与联机组件
PCLCS/                              下载/网络/加密等底层库（C#）
MeloongCore/                        WPF 基础库（源码已内置，上游为子模块）
ThirdParty/Terracotta/              原 Terracotta 联机源码（AGPL-3.0）
docs/                               项目网页（GitHub Pages）
patches/                            历史版本的差分补丁
```

---

## 构建

### 环境

- Windows 10 / 11
- Visual Studio 2022（含 .NET 桌面开发工作负载）或 MSBuild
- .NET Framework 4.7.1 开发包
- .NET SDK 9.x（仅用于 `MeloongCore` 的 restore）

### 命令行

```powershell
git clone https://github.com/MuttonIsHere/Plain-Craft-Launcher-CM.git
cd Plain-Craft-Launcher-CM

msbuild "Plain Craft Launcher 2.sln" /t:Restore /p:Configuration=Release /p:Platform="Any CPU"
msbuild "Plain Craft Launcher 2.sln" /m /p:Configuration=Release /p:Platform="Any CPU"
```

产物在 `Plain Craft Launcher 2\bin\`，直接双击 `Plain Craft Launcher 2.exe` 即可运行（免安装）。

### 也可以用 VS

用 VS2022 打开 `Plain Craft Launcher 2.sln`，切到 `Release / Any CPU`，F5 或 Ctrl+Shift+B。

---

## 安装包

`PCL-CM-Setup.exe` 是配套的图形安装向导（单文件，无需 Python / .NET 之外的任何环境）：

| 能力 | 说明 |
| --- | --- |
| 安装位置 | 默认 `%LOCALAPPDATA%\PCL-CM\app`，免管理员权限、不弹 UAC；也可自选目录 |
| 快捷方式 | 桌面 / 开始菜单可选 |
| 卸载 | 控制面板「应用」可见，安装目录内附 `Uninstall.exe`，双击即卸载 |
| 数据保留 | 卸载默认保留 `PCL` 数据目录（存档、配置、背景视频），取消勾选才彻底删除 |
| 静默部署 | `PCL-CM-Setup.exe /quiet /dir "D:\PCL-CM" /no-shortcut` |

> 安装包没有代码签名，首次运行 SmartScreen 可能提示「已保护你的电脑」，点「更多信息 → 仍要运行」即可。

---

## 注意

1. **不要对主程序做字段混淆**。历史上那次 `MissingFieldException` 崩溃就是混淆器把 `MyVirtualizingElement(Of T)` 的私有字段引用改坏导致的，发布前务必实测「下载页」与「资源页」。
2. `MeloongCore` 在本仓库以源码形式内置（上游是 git submodule），因此仓库里没有 `.gitmodules`，直接 clone 即可编译。
3. `最新正式版.zip` 属于历史发布产物，未纳入版本管理。

---

## 许可证

启动器源码遵循 [MIT](LICENCE)。`ThirdParty/Terracotta` 遵循 AGPL-3.0，其余第三方组件以各自许可证为准。

## 致谢

- 尹海航（龙腾猫跃 / LTCat）—— Plain Craft Launcher 2 原作者，界面、启动流程与整个工程基础都来自他的长期工作
- [CortexaX/OpenPCL](https://github.com/CortexaX/OpenPCL) —— 本项目的直接上游，提供了可编译、可审计的 PCL2 源码整理
- [Meloong-Git/MeloongCore](https://github.com/Meloong-Git/MeloongCore) —— WPF 基础库
- Terracotta / EasyTier —— 联机参考实现与底层联机能力
- Newtonsoft.Json、NAudio、Ookii.Dialogs.Wpf、Imazen.WebP、SkiaSharp 等第三方库

维护者：MuttonIsHere、chennan01746
