# Road Rash 30th Anniversary — 简体中文汉化补丁

<div align="center">
  <img alt="Build: build installer" src="https://github.com/Faded-Yang/RoadRash-30th-Anniversary-Localization/actions/workflows/build.yml/badge.svg">
  <img alt="Tests: not configured" src="https://img.shields.io/badge/tests-not%20configured-lightgrey">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green">
  <img alt="Version: v1.3.0" src="https://img.shields.io/badge/version-v1.3.0-blue">
  <img alt="Language: zh-CN" src="https://img.shields.io/badge/language-zh--CN-blue">
  <img alt="Platform: Windows" src="https://img.shields.io/badge/platform-Windows-lightgrey">
</div>

> 非官方、非商业的《暴力摩托：30 周年纪念版》（Road Rash 30th Anniversary Edition）简体中文汉化补丁。

**暴力摩托：30 周年纪念版**（Steam，`RoadRash95.exe`）的非官方简体中文汉化。补丁使用游戏自带的语言 DLL 机制：把简体中文放进 `TEXT\ENU.DLL` 的“英语槽位”，并在 `RoadRash95.exe` 中完成字体与文本转码所需的等长字节补丁；不替换引擎、不注入运行期外挂、不写注册表，所有被修改文件都有备份并可完整还原。

> [!IMPORTANT]
> 当前版本 **v1.3.0**，**仅提供简体中文**。英语、德语、法语、意大利语、西班牙语为游戏官方自带，无需安装本补丁；其他语言的机翻版本经实测渲染不可靠，已从项目中移除。

## 目录

- [简介](#简介)
- [效果展示](#效果展示)
- [安装与卸载](#安装与卸载)
- [使用说明](#使用说明)
- [它改了什么](#它改了什么)
  - [语言选择与文本链路](#语言选择与文本链路)
  - [EXE 补丁点](#exe-补丁点)
- [翻译与审校](#翻译与审校)
  - [统计口径](#统计口径)
- [支持的版本](#支持的版本)
- [API 与配置参考](#api-与配置参考)
  - [安装器命令行](#安装器命令行)
  - [构建环境与命令](#构建环境与命令)
  - [译文数据结构](#译文数据结构)
  - [工具脚本](#工具脚本)
  - [工作流](#工作流)
- [已知限制](#已知限制)
- [贡献指南](#贡献指南)
- [许可证与声明](#许可证与声明)
- [致谢](#致谢)

## 简介

本项目为 Steam 版《暴力摩托：30 周年纪念版》（`RoadRash95.exe`）提供简体中文界面、对白、赛事提示与制作名单标题等文本的汉化。核心思路不是重写渲染层，而是沿用游戏 1996 年就自带的 `TEXT\<语言>.DLL` 字符串资源机制：

- **文本来源**：以游戏英文原版 `TEXT\ENU.DLL` 的 1,372 条 `RT_STRING` 字符串为基准，由 `translations/lang/zh-CN.json` 提供简体中文译文；构建安装器时生成纯资源 PE32 DLL 并内嵌。
- **默认中文**：游戏读注册表 `Language` 选择语言槽；找不到或语言值无法识别时，硬编码回落 `Text\ENU.dll`。补丁占用“英语槽位”，因此在英语/默认设置下即为中文，且无需写注册表、无需改语言选择表。
- **可逆**：安装器自动备份 `TEXT\ENU.DLL` 与 `RoadRash95.exe` 为 `.rrzhbak`，卸载时还原。Steam 验证游戏文件完整性也会恢复这两个文件（之后需重新安装补丁）。

> [!WARNING]
> 补丁会修改 `RoadRash95.exe`（字体字符集/字体名与文本转码兼容层）并替换 `TEXT\ENU.DLL`。请先阅读[它改了什么](#它改了什么)与[已知限制](#已知限制)，并**关闭游戏后再安装**。

## 效果展示

| 车库 | 车辆详情 |
|---|---|
| ![车库](docs/screenshots/garage.jpg) | ![车辆详情](docs/screenshots/bike.jpg) |
| **赛道** | **厕所菜单** |
| ![赛道](docs/screenshots/track.jpg) | ![厕所菜单](docs/screenshots/menu.jpg) |

截图文件位于 [docs/screenshots/](docs/screenshots/)。

## 安装与卸载

> [!WARNING]
> 安装前请**完全关闭游戏**（安装器会检测 `RoadRash95.exe` 进程并拒绝写入）。安装器必须放在游戏目录，与 `RoadRash95.exe` 同级；放错位置会明确提示。Steam 的“验证游戏文件完整性”会还原 `RoadRash95.exe` 与 `TEXT\ENU.DLL`，之后需要重新安装补丁。

1. 从 [Releases](https://github.com/Faded-Yang/RoadRash-30th-Anniversary-Localization/releases/latest) 下载 `RoadRash-Localization-zh-CN.exe`（当前 v1.3.0 构建产物名称）。
2. **把它放进游戏目录**——与 `RoadRash95.exe` 同级，通常是 `...\Steam\steamapps\common\RoadRash\`。
3. **确认游戏已完全关闭**，双击运行，按提示操作（安装器会请求管理员权限）。
4. 看到“安装完成！启动游戏即为简体中文界面。”后，通过 Steam 或正常方式启动游戏。

### 卸载

在游戏目录中带 `uninstall` 参数再运行一次安装器即可完整还原（`-u` 等价）：

```bat
cd /d "C:\Program Files (x86)\Steam\steamapps\common\RoadRash"
RoadRash-Localization-zh-CN.exe uninstall
```

请把路径替换为实际的 Steam 库目录。安装器会从 `TEXT\ENU.DLL.rrzhbak` 与 `RoadRash95.exe.rrzhbak` 还原原始文件；如果两份备份都不存在，会提示“没有找到备份文件”并返回失败，只缺一份时则还原另一份并提示缺失项。备份文件在卸载后仍会保留，便于再次安装或排查；请勿在卸载前手动删除 `.rrzhbak`。

<details>
<summary>安装器内部流程（校验、备份、回滚）</summary>

1. **提权**：当前进程不是管理员时，通过 `ShellExecuteW("runas")` 以管理员身份重新启动自身；提权失败则报错退出。
2. **定位**：以安装器自身所在目录为游戏目录，要求该目录下存在 `RoadRash95.exe`；不会自动搜索其他路径。
3. **运行检测**：发现 `RoadRash95.exe` 进程正在运行则中止，避免写入被占用导致混合状态。
4. **备份**：若 `.rrzhbak` 不存在，先把 `TEXT\ENU.DLL` 备份为 `TEXT\ENU.DLL.rrzhbak`、`RoadRash95.exe` 备份为 `RoadRash95.exe.rrzhbak`；已存在则跳过，不覆盖旧备份。
5. **补丁 EXE**：读取 `RoadRash95.exe`，检查文件大小（至少 `0x120000`）与补丁点字节模式；应用字体与文本转码兼容层补丁。补丁点不匹配时失败退出，不写回文件。
6. **写入 DLL**：把安装器内嵌的简体中文资源 DLL 写到 `TEXT\ENU.DLL`。若写入失败，用备份还原 `RoadRash95.exe`。
7. **卸载**：从两份 `.rrzhbak` 还原 `TEXT\ENU.DLL` 与 `RoadRash95.exe`。

> [!NOTE]
> 当前 `installer.c` **不计算 SHA-256**，而是按文件大小与补丁点字节模式校验 EXE 版本；请使用与当前补丁匹配的 Steam 版 `RoadRash95.exe`。`docs/PRINCIPLE.md` 中“安装器另有 SHA-256 校验”的旧描述与当前代码不一致，本文以 `installer/installer.c` 为准。

</details>

## 使用说明

安装完成后直接启动游戏即可，无需修改语言设置，也无需手动改注册表。游戏会读取 `TEXT\ENU.DLL` 中的简体中文资源。

> [!NOTE]
> 补丁占用的是**英语槽位**。如果注册表 `HKLM\SOFTWARE\Electronic Arts\RoadRash 95` 的 `Language` 被明确设为 `French` / `German` / `Italian` / `Spanish`，游戏会加载对应的官方语言 DLL，而不是中文；此时请把游戏语言切回英语/默认（或保持该值不存在，让游戏回落到 `ENU.DLL`）。

### 安装结果自检

- `RoadRash95.exe.rrzhbak` 与 `TEXT\ENU.DLL.rrzhbak` 存在；
- `TEXT\ENU.DLL` 被替换为安装器内嵌的简体中文版本；
- 启动游戏后界面、对白与提示为简体中文。

### 常见问题排查

| 现象 / 提示 | 可能原因 | 处理建议 |
|---|---|---|
| “找不到 RoadRash95.exe。请把本安装器放进游戏目录…” | 安装器没有放在游戏目录 | 把安装器移到与 `RoadRash95.exe` 同级的目录后重试 |
| “检测到游戏正在运行，请先完全关闭 Road Rash 再运行本安装器。” | `RoadRash95.exe` 进程仍在运行 | 完全退出游戏后重试 |
| “需要管理员权限（要写入游戏目录），提权失败。” | UAC 被取消或权限受限 | 右键安装器选择“以管理员身份运行” |
| “补丁失败：EXE 版本不符，或文件正被占用。” | 游戏版本不匹配、文件被占用 | 确认是 Steam 版 `RoadRash95.exe`；关闭游戏与占用程序后重试；必要时用 Steam 校验完整性再重装 |
| 卸载时提示“没有找到备份文件” | `.rrzhbak` 被删除或被 Steam 校验还原 | 用 Steam 校验游戏完整性恢复原版文件；之后可重新安装补丁 |
| Steam 校验完整性后中文消失 | Steam 还原了 `RoadRash95.exe` 与 `TEXT\ENU.DLL` | 这是预期行为，重新运行安装器即可 |
| 个别图片/视频文字仍是英文 | 图片、视频内嵌英文，或车手短名/制作名单按规则保留英文 | 属于已知限制；详见[已知限制](#已知限制) |
| 个别曲名/人名首字母缺失（如 `Outshined` 变成 `utshined`） | `zh-CN.json` 中 7 条以 `O` 开头的名称首字母被截去 | 已知数据问题，待修复；见[已知限制](#已知限制) |

## 它改了什么

```text
RoadRash\
  RoadRash95.exe        ← 字体字符集/字体名 + 文本转码兼容层（原文件备份为 RoadRash95.exe.rrzhbak）
  TEXT\ENU.DLL          ← 换成简体中文文本资源（原文件备份为 TEXT\ENU.DLL.rrzhbak）
```

| 文件 | 改动 | 备份 |
|---|---|---|
| `TEXT\ENU.DLL` | 替换为安装器内嵌的简体中文纯资源 PE32 DLL（Win32 `RT_STRING`，UTF-16LE）；保留英文原版的字符串 ID 布局 | `TEXT\ENU.DLL.rrzhbak` |
| `RoadRash95.exe` | 2 处等长字体补丁（字符集、字体名）+ v1.2.0 起的 120 字节文本转码兼容层（6 处 `LoadStringA` 调用改走 `LoadStringW` + `WideCharToMultiByte`），并调整 PE 头/节区相关标志 | `RoadRash95.exe.rrzhbak` |

### 语言选择与文本链路

- `TEXT\<LANG>.DLL` 是纯资源 PE32 DLL（无导出、无代码），只有标准 Win32 字符串表：资源类型 `RT_STRING`（6），块 ID `#1..#86`、`#126`、`#251`（88 块 × 16 条），语言 `#1033`（0x409），每条为 `u16 字符数 + UTF-16LE 字符`。字符串 ID = `(块号 - 1) × 16 + 块内序号`。
- EXE 在 `0x43f9f0` 附近读取注册表 `HKLM\SOFTWARE\Electronic Arts\RoadRash 95` 的 `Language`，与 `English` / `French` / `German` / `Italian` / `Spanish` 比较得到语言槽；失败时在 `0x4401dc` / `0x44020a` 硬编码回落 `LoadLibraryA("Text\\ENU.dll")`。这就是“中文占英语槽、无需改注册表”的基础。
- 文本出口是 `LoadStringA`（语言 DLL 的 `HMODULE` 存在 `[0x5cd470]`），EXE 不导入 `FindResourceA` / `LoadResource` / `LockResource` / `SizeofResource`，没有第二条取文本路径。
- 详细逆向证据（PE 结构、地址、资源树、五语对照）见 [docs/PRINCIPLE.md](docs/PRINCIPLE.md)、[docs/REVIEW.md](docs/REVIEW.md) 与 [docs/LANGUAGES.md](docs/LANGUAGES.md)。

### EXE 补丁点

| 项目 | 位置（文件偏移 / RVA） | 原值 | 新值 |
|---|---|---|---|
| 字体字符集 | `0x60171` / `0x60d71` | `push 0`（`ANSI_CHARSET`） | `push 134`（`GB2312_CHARSET`） |
| 字体名 | `0x1059B4` / `0x1065b4` | `Arial Narrow` | `SimHei`（写入 13 字节槽） |
| 文本转码兼容层 | 代码洞文件偏移 `0x53D8` / VA `0x405FD8` | — | v1.2.0 起写入 120 字节桩；6 处 `LoadStringA` 调用（文件偏移 `0x3f2f5`、`0x3f3b6`、`0x3f40a`、`0x3f74e`、`0x3f7b9`、`0x3f7f2`）改为 `call` 桩 |

- 兼容层把 `LoadStringA` 的 ANSI 转码改为 `LoadStringW` + `WideCharToMultiByte(目标代码页)`（简体中文为 CP936），并配合字体字符集让 `DrawTextA` 按正确编码绘制字节。
- 按项目文档 [docs/LANGUAGES.md](docs/LANGUAGES.md)，v1.2.0 起文本渲染不再依赖系统 ANSI 代码页设置；旧版 v1.0.0 曾要求系统“非 Unicode 程序语言”为简体中文，该前置条件已被兼容层取代。
- 安装器只修改上述可识别版本的文件；`installer.c` 不会写注册表，也不会安装额外的 DLL/加载器。

> [!NOTE]
> 更准确地说：补丁**不替换引擎、不注入运行期外挂、不写注册表**，但会对 `RoadRash95.exe` 做等长字体补丁和 120 字节文本转码兼容层（v1.2.0 起）。这些改动并非“完全不碰 EXE”，但均已先行备份，卸载可还原。

## 翻译与审校

- **1,372 条全部人工审校**（英文原版 1,372 条 / 58,025 字符）；当前 `translations/lang/zh-CN.json` 与 `translations/en.json` 键集合一致（各 1,372 条，无缺漏、无多余）。
- 用游戏**官方德/法/西/意四个本地化版本逐条对照校核**，修正了一批误译，例如：`sheer`→陡峭、`ex-con`→蹲过大牢、`dopest`→骑得最烂、`pussycat`→小猫、`Fidgety`→躁动、`Stomping`→碾压。
- 保留行首颜色码、`%s/%d/%c` 占位符、换行与制表符约定；在 `id ≥ 1000` 的制作名单/结局旁白中，行首 `Y/G/O/-` 是颜色码，`id < 1000` 中以 `Y/G/O` 开头的正文词首不是颜色码。
- **车手短名保留英文**（Axle / Bose / Cydney / Jon / Pearl / Rhonda / Jim / Mike；对应 id 32、358–365），因为它们参与人物立绘路径 `Chars\<名字>-F.RRI`，翻译会导致立绘丢失；官方四语版同样保留。
- 车型号、制作名单主体（乐队名、曲名、人名、厂牌、ASCAP/BMI、版权行）保留英文；只翻译车种类名、章节小标题与职位名等。
- CP936 不包含 `©` / `®` / `™`：终稿将 `©` 规范化为 `(C)`，`®` / `™` 删除。

### 统计口径

以下为对当前仓库 JSON 的**独立实测**结果（`en.json` 与 `lang/zh-CN.json` 逐键比较）：

| 项目 | 当前数据（实测） |
|---|---:|
| 英文条目 | 1,372 |
| 中文条目 | 1,372（键集合一致，缺 0 / 多 0） |
| 含中文字符的译文 | 1,016 |
| 与英文原文完全相同（按规则保留英文） | 345 |
| 与英文不同但不含中文 | 11 |
| 相对英文发生变化 | 1,027 |
| 字符数 | 英文 58,025 → 中文 21,989 |

那 11 条不含中文的改动包括：4 条 CP936 兼容规范化（id 1002、1120、1310、1344 的 `©`→`(C)`），以及 7 条首字母 `O` 被截去的名称（见[已知限制](#已知限制)）。

> [!NOTE]
> **口径差异待维护者确认**：项目文档（`docs/REVIEW.md`、`docs/LEDGER.md`、`CHANGELOG.md`、`docs/RELEASE-v1.3.0.md`）记录的是“983 条中文化（71.6%）、389 条保留英文”，中文 22,305 字符；这与当前 JSON 的实测结果（1,016 条含中文、345 条与英文相同、21,989 字符）不一致。本 README 采用仓库内 JSON 的实测口径，旧文档数字未在本仓库中重新生成，差异原因待维护者复核。

### 规则校验

| 校验项（`en.json` vs `zh-CN.json`） | 结果 |
|---|---|
| 键集合 | 各 1,372 条；缺失 0、多余 0 |
| `%s` / `%d` / `%c` 占位符 | 0 条不一致 |
| 行首颜色码（`id ≥ 1000`） | 0 条不一致 |
| 制表符 `\t` | 215 vs 215，源 JSON 一致；**构建 DLL 时统一替换为两个空格**（见 `installer/build_installer.py`，用于中文 credits 对齐） |
| 换行符 `\n` | 英文 182 vs 中文 176；仅 6 条曲目选择提示（id 231–236）在中文版由两行合并为一行，其余一致 |
| 车手短名（id 32、358–365） | 与英文一致（保留英文） |
| 首字母 `O` 名称 | 7 条异常，见[已知限制](#已知限制) |

> [!NOTE]
> `tools/check_trans.py` 是仓库提供的译文硬规则校验脚本（检查键集合、占位符、颜色码、换行/Tab、长度提醒）；它只打印错误/提醒，不会以非零退出码表示失败，使用时应查看输出文本。

## 支持的版本

- **仅简体中文**：当前 v1.3.0 只构建并发布 `zh-CN` 安装器（`installer/build_installer.py` 中 `SHIP = ['zh-CN']`；`translations/lang/` 仅有 `zh-CN.json`）。
- 英语、德语、法语、意大利语、西班牙语为游戏官方自带，无需补丁。
- 其他语言的机翻版本经实测渲染不可靠，已从项目中移除：v1.1.0 曾扩展到 55 种语言 + 繁体，v1.2.0 修复跨代码页渲染，v1.3.0 收敛为仅简体中文。
- `.github/workflows/prune.yml` 会删除非 `zh-CN` 的语言包；当前仓库只维护 `zh-CN`，如需新增其他语言请先开 Issue 确认维护范围。

## API 与配置参考

本项目不是库项目；这里的“接口”指安装器命令行、构建流程、译文数据结构与仓库工作流。

### 安装器命令行

| 调用方式 | 作用 | 说明 |
|---|---|---|
| `RoadRash-Localization-zh-CN.exe` | 安装 | 无参数；必须与 `RoadRash95.exe` 同级；自动提权、检测游戏运行中、备份、打补丁、写入中文 DLL |
| `RoadRash-Localization-zh-CN.exe uninstall` | 卸载 | 从 `.rrzhbak` 还原 `TEXT\ENU.DLL` 与 `RoadRash95.exe` |
| `RoadRash-Localization-zh-CN.exe -u` | 卸载 | 与 `uninstall` 等价 |
| 无匹配游戏目录 / 其他目录 | 失败退出 | 安装器不会搜索其他路径，也不会修改不在同一目录的 EXE/DLL |

- **退出码**：成功为 `0`；错误、提权失败、运行检测失败、补丁失败或没有可还原备份时为 `1`。控制台会等待回车后退出。
- **安装前置**：当前目录有 `RoadRash95.exe` 与 `TEXT\ENU.DLL`；`RoadRash95.exe` 未运行；具备管理员权限（或允许 UAC 提权）。
- **备份命名**：`TEXT\ENU.DLL.rrzhbak`、`RoadRash95.exe.rrzhbak`；已存在时不会覆盖。
- **写入顺序**：先打 EXE 补丁，再写 `TEXT\ENU.DLL`；写 DLL 失败时用备份还原 EXE。

### 构建环境与命令

构建在 Windows 上进行；GitHub Actions 使用 `windows-latest` + MSYS2 UCRT64 工具链：

```powershell
# 依赖：Python 3、pefile、MSYS2 UCRT64 的 gcc 与 objcopy（加入 PATH）
python -m pip install pefile
python installer/build_installer.py
# 产物：dist/RoadRash-Localization-zh-CN.exe
```

- `installer/build_installer.py` 的输入：`installer/installer.c`、`installer/thunk.S`、`translations/en.json`、`translations/lang/zh-CN.json`、`tools/build_dll.py`、`tools/languages.py`。
- 脚本先编译文本转码桩（`gcc` + `objcopy -O binary --only-section=.text`），再把 `en.json` 与 `zh-CN.json` 合并、生成内嵌的纯资源 DLL 与消息表，最后把打包数据附加到编译出的 Win32 安装器末尾。
- 当前只构建 `zh-CN`；`dist/` 下的其他历史文件（如 `installer.exe.gz.b64`）与根目录的 `一键安装.cmd` 不参与当前 release workflow。

### 译文数据结构

`translations/*.json` 都是 `{ "<字符串ID>": "<文本>" }` 的扁平映射：

| 文件 | 条目数 | 说明 |
|---|---:|---|
| `translations/en.json` | 1,372 | 从英文原版 `ENU.DLL` 的 `RT_STRING` 提取的原文；保留作对照与回落 |
| `translations/lang/zh-CN.json` | 1,372 | 当前发布的简体中文译文 |

- 字符串 ID = `(块号 - 1) × 16 + 块内序号`；块为 `#1..#86`、`#126`、`#251`（共 88 块 × 16 条）。
- 构建时：`full = dict(en); full.update(zh)`，即 `zh-CN.json` 缺少的 ID 会回落到英文原文；随后所有字符串中的 `\t` 被替换为两个空格，再写入资源 DLL。
- 文本规则：`id ≥ 1000` 保留行首颜色码 `Y/G/O/-`；占位符 `%s/%d/%c` 必须与英文一致；车手短名（id 32、358–365）保留英文；制作名单主体保留英文；避免 CP936 不可表示字符（`©`→`(C)`，`®`/`™` 删除）。

### 工具脚本

| 脚本 | 作用 |
|---|---|
| `installer/build_installer.py` | 当前构建入口：生成内嵌 DLL、消息表与补丁数据，编译并产出 `dist/RoadRash-Localization-zh-CN.exe` |
| `installer/installer.c` | 单文件 Win32 安装器：提权、运行检测、备份/还原、EXE 补丁与内嵌 DLL 写入 |
| `installer/thunk.S` | 120 字节文本转码兼容层汇编桩（`LoadStringW` + `WideCharToMultiByte`） |
| `tools/build_dll.py` | 从英文块结构 + JSON 生成纯资源 PE32 DLL（手工布局资源树/RVA）；也可作为独立命令行工具使用 |
| `tools/verify_dll.py` | Windows 下用真实 `LoadLibraryW` + `LoadStringA` 逐条比对生成的 DLL 与 JSON（含 GBK/CP936 编码校验） |
| `tools/check_trans.py` | 译文硬规则校验：键集合、占位符、颜色码（id≥1000）、换行/Tab、长度提醒；**仅打印，不返回非零退出码** |
| `tools/audit_cp936.py` | 审计译文中的 CP936 不可表示字符（依赖 Windows `WideCharToMultiByte`） |
| `tools/patch_exe.py` | 早期命令行字体补丁/还原/检查工具（等长原地写入；只覆盖两处字体补丁，不包含 v1.2.0 的文本转码兼容层） |
| `tools/re/*.cjs`、`tools/re/objdump32.py` | 逆向小工具：PE 信息、资源树/字符串表提取、反汇编/引用扫描等 |
| `tools/mtranslate.py`、`tools/make_ref.py` 等 | 历史多语言机翻与五语对照/对齐脚本；当前 v1.3.0 不随发布提供多语言包 |
| `tools/build_pack.py` | 历史多语言打包脚本，引用 `scratch/ENU.json` 与本地 Steam 备份路径；**当前 release workflow 不使用**，维护时以 `installer/build_installer.py` 为准 |

### 工作流

| 工作流 | 触发 | 行为 |
|---|---|---|
| [build.yml](.github/workflows/build.yml) | push（`installer/**`、`translations/**`、自身）、`pull_request`、`workflow_dispatch` | Windows runner 上安装 MSYS2 UCRT64 gcc，构建安装器并上传 `dist/*.exe` 为 artifact；不做自动化测试 |
| [release.yml](.github/workflows/release.yml) | push（`installer/**`、自身）或 `workflow_dispatch` | 构建 `dist/RoadRash-Localization-zh-CN.exe`，创建或更新 GitHub Release `v1.3.0`，使用 `docs/RELEASE-v1.3.0.md` 作为发布说明 |
| [labels.yml](.github/workflows/labels.yml) | 自身路径变更或手动触发 | 创建 Issue 标签与仓库 topics |
| [prune.yml](.github/workflows/prune.yml) | 自身路径变更或手动触发 | 删除非 `zh-CN` 的语言包 |

## 已知限制

- **仅简体中文**：当前只发布 `zh-CN` 安装器；其他语言（包括繁体中文）没有可用的发布包。游戏官方英/德/法/西/意五语无需补丁。
- **7 条首字母 `O` 被截去的名称（数据问题，待修复）**：`translations/lang/zh-CN.json` 中以下条目与英文不同且丢失开头的 `O`——
  - id 248：`Outshined` → `utshined`（曲名；对比 id 1313 的 `O\tOutshined` 保留完整）
  - id 328：`Ollie` → `llie`
  - id 347：`Grubb` → `rubb`
  - id 348：`Gunther` → `unther`
  - id 350：`Ortega` → `rtega`
  - id 352：`O'Leary` → `'Leary`
  - id 353：`O'Shea` → `'Shea`

  这些问题不在 `check_trans.py` 的检查范围内，可能影响对应曲名/车手名在游戏中的显示。本文档整理未修改源数据，请维护者复核并从 `en.json` 恢复首字母。
- **Steam 校验/更新会还原文件**：`RoadRash95.exe` 与 `TEXT\ENU.DLL` 被还原后中文失效，需要重新安装补丁。
- **图片内嵌英文无法通过文本层汉化**：视频、splash 美术字、图片内嵌文字仍为英文；制作名单主体、乐队/曲名、车型号与 8 位车手短名按规则保留英文。
- **仅适配特定 `RoadRash95.exe` 字节布局**：安装器按文件大小与补丁点字节模式校验，不计算 SHA-256；其他版本/改过的 EXE 可能失败。安装前会备份，卸载会还原；请保留 `.rrzhbak`。
- **语言槽位**：补丁占用英语槽位。若注册表 `Language` 被明确设为德/法/西/意，游戏会加载对应官方语言 DLL 而非中文；请使用英语/默认语言设置。
- **系统区域设置**：按 `docs/LANGUAGES.md`，v1.2.0 的转码兼容层使中文渲染不再依赖系统 ANSI 代码页（旧版 v1.0.0 的前置条件已过时）；若在非中文系统上遇到显示异常，请附系统区域设置、游戏版本与截图反馈。
- **无自动化测试**：CI 只构建安装器，不运行游戏或自动化测试；译文规则校验依赖人工运行脚本并查看输出。
- **翻译性质**：玩家非官方汉化，保留 90 年代美式机车腔的“糙、狠、有劲”风格；不是 EA 官方译制，术语与语气偏好可反馈。

## 贡献指南

欢迎通过 [Issues](https://github.com/Faded-Yang/RoadRash-30th-Anniversary-Localization/issues) 反馈问题或提交 Pull Request。仓库在 `.github/workflows/labels.yml` 中预置了 Issue 标签：`简体中文`、`translation-error`、`installer`、`rendering`、`reverse-engineering`、`documentation`、`language-request`。

### 反馈译文问题

- 请尽量给出字符串 ID、英文原文、当前中文与建议中文；如有游戏内截图更好。
- 提交前可运行：

```powershell
python tools/check_trans.py translations/en.json translations/lang/zh-CN.json
```

- 注意：脚本会打印 `[错误]` / `[提醒]`，但当前实现**始终以 0 退出**，请人工查看输出；不要只看退出码。

### 提交 Pull Request

- 只改 `translations/lang/zh-CN.json` 时，请保持 1,372 个键与 `en.json` 对齐；保留 `id ≥ 1000` 的行首颜色码、`%s/%d/%c` 占位符、制表符/换行约定；不要翻译车手短名、车型号与制作名单主体。
- 修复首字母 `O` 数据问题时，请同步检查对应的英文原文（id 248 等）并补充验证；当前无自动化测试，请在 PR 说明中列出人工核对结果。
- 修改安装器（`installer/`）时，请本地运行 `python installer/build_installer.py` 验证构建，并在 PR 中说明测试环境；不要提交游戏原始文件或构建产物之外的无关二进制。
- 当前只支持 `zh-CN`；非 `zh-CN` 语言包会被 `prune.yml` 移除，新增其他语言前请先开 Issue 确认是否在维护范围内。
- 请勿在 Issue/PR 中上传游戏原始资源、安装器备份中的原始文件或任何凭证。

### 欢迎参与

- [ ] 复核并修复 7 条以 `O` 开头名称的首字母缺失（id 248、328、347、348、350、352、353）
- [ ] 统一文档与当前 JSON 的译文统计口径（983/389 vs 实测 1,016/345）
- [ ] 为安装器补充自动化测试（当前 CI 只构建安装器）
- [ ] 补充不同 Windows 版本与系统区域设置下的实机兼容性反馈

## 许可证与声明

- 代码采用 **MIT License**，见 [LICENSE](LICENSE)。MIT 许可适用于本仓库的脚本、工具与文档，不授予游戏、商标或原始游戏资源的任何权利。
- 本补丁**不包含**游戏的原始可执行文件、美术、音频、视频或游戏原始本地化文本表；发布的是译文资源（内嵌于安装器）与字节级安装器，需在合法拥有的游戏副本上使用。
- “Road Rash”、“Road Rash 95”与“Road Rash 30th Anniversary Edition”为 Electronic Arts Inc. 的商标。
- 本项目是非官方、非商业的玩家本地化项目，与 Electronic Arts 无关联，也未获其背书。

## 致谢

- 游戏官方的德语、法语、西班牙语、意大利语四个本地化版本：为逐条对照校核提供了语义依据（见 [docs/REVIEW.md](docs/REVIEW.md)）。
- 所有实机试用、反馈译文问题与提供安装器建议的玩家。
