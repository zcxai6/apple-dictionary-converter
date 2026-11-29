# 苹果字典转换器（macOS）

一个**独立、双击即用**的 macOS 应用，把你手头的词典源文件转换成系统「词典」App 能直接打开的原生格式（`.dictionary`）。

不用再装 PyGlossary、不用再配置 Apple DDK、也不用忍受 DictUnifier 一导入压缩包就崩的毛病——
本应用已经把 **Python 运行时 + PyGlossary + Apple DDK 编译器** 全部打包在内，并修好了之前踩过的所有坑。

## 它能做什么

把一个源文件转换成 macOS 原生词典：

| 源文件 | 说明 |
| --- | --- |
| `*.bz2` | 中文维基词典全量 dump（`zhwiktionary-*-pages-articles.xml.bz2`），抽取带文言标记的义项 → 文言义项与现代汉语释义对照 |
| `*.ifo` | 标准 StarDict（`.ifo` + `.idx` + `.dict`），直接编译为 Apple 格式；也支持压缩版 `.dict.dz` / `.idx.gz`（自动解压） |
| `*.mdx` | MDict 词库：需与同名 `.mdd`（图片/发音资源，支持 `.1.mdd`/`.2.mdd`）放在同一目录，转换时一并写入词典 |
| `*.csv` | [dictkit/data-dicts](https://github.com/dictkit/data-dicts) 风格的 CSV（如《古代汉语词典》《古汉语常用字字典》） |
| `*.txt` / `*.tsv` / `*.tab` | 任意「词条\<TAB\>释义」两列文本（分隔符可用制表符或全角空格）：同一词条多行合并成多个义项。释义含 HTML 时原样保留（换行写 `<br/>`），纯文本则自动转义；空释义行会被跳过并计数 |
| AppleDict 工程目录 | 已用 PyGlossary 或手写好的 AppleDict 源（`xxx.xml` + `.plist` + `.css`），跳过转换直接交给 DDK 编译；缺 plist/css 时自动补默认值 |
| `*.tar.bz2` / `*.tar.gz` / `*.zip` | 词典**压缩包**（如 `stardict-oxford-gb-2.4.2.tar.bz2`）。自动模式会先解到临时目录，再看里面是什么 |
| 目录 | 已解压好的词典目录，自动模式会在其中查找 `.ifo` / `.mdx` / `.xml` / `.csv` / 两列文本 / 维基 dump |

转换链路：`源文件 → StarDict（中间格式）→ AppleDict 工程 → DDK 编译 .dictionary → 修正 plist`。

转换成功后，输出目录里**只保留最终产物 `名称.dictionary`**——中间的 StarDict 源和 AppleDict 编译工程都会被自动删除（`/bin/rm -rf`），不会出现两个长得差不多的目录让你分不清哪个能用。**带 `.dictionary` 后缀的那个就是要用的**，直接拖进 `~/Library/Dictionaries/` 即可。

## 使用方法（原生图形界面）

双击 `苹果字典转换器.app` 后，**一个真正的原生窗口**（macOS Aqua 外观，基于 Python 标准库 tkinter）会直接打开。
**不依赖任何浏览器、不启动 web 服务、不联网、文件不出本机**；全部转换都在应用内部子进程完成，**不会弹出终端**，应用会一直运行到你在窗口点「退出」。

界面功能：
- **选择文件 / 拖入**：点「选择文件…」打开系统原生文件对话框（**支持多选，批量顺序转换**）；也可把文件或文件夹**直接拖到窗口列表里**（拖入时列表高亮），或拖到 Dock / 程序图标上，应用会自动载入。
  支持 `.bz2`（维基）/ `.csv`（dictkit）/ `.txt`·`.tsv`（两列文本）/ `.ifo`（StarDict，含 `.dict.dz`）/ `.mdx`（MDict，同名 `.mdd` 会自动识别为资源，不单独入队）/ `xxx.xml` 所在目录（AppleDict 工程）/ 词典压缩包 / 已解压目录。
  > 窗口内拖放依赖内置 tkdnd；arm64 版完整支持，64 位原生版若运行时不匹配会自动降级（仍可用 Dock 图标拖入）。
- **文件列表（批量队列）**：每个文件一行，分「文件 / 识别为 / 状态」三列。选中即**后台预检**类型（StarDict 会顺带显示词条数），转换时逐项显示「排队中 → 转换中 → ✓ 完成 6.3s」。
- **转换模式**：默认「**自动**」——不需要你判断格式。程序会先解包压缩包、检查内容，再决定走哪条路径；也可手动指定（手动模式一次只能处理一个文件）。
- **输出名称 / 输出目录 / 是否安装到系统词典目录**：按需填写。批量转换时名称按各文件名自动推导（重名自动加序号）。
- **进度条与耗时**：批量时按任务数推进，右侧状态栏实时显示已用时间。
- **停止**：转换中可以点「停止」，会终止当前编译并跳过剩余任务。
- **日志（默认隐藏）**：进度条左上方有一个「显示日志 ▸」小按钮，点一下展开实时日志（PyGlossary → DDK 编译 → 修正 plist），再点收起。日志框**支持右键**（复制 / 全选 / 清空）。
- **完成定位**：转换结束后给出最终 `*.dictionary` 路径，默认**自动把产物在 Finder 中弹出选中**（可用「完成后在 Finder 中弹出结果」勾选框关掉），也可一键「在 Finder 中显示」或「打开词典 App」。
- **最近使用**：「文件 → 最近使用」记录最近 10 个输入文件与 10 个输出目录，点击即可在 Finder 中回访。
- **设置记忆**：输出目录、是否安装、上次模式、窗口尺寸都会记住（存于 `~/Library/Application Support/苹果字典转换器/settings.json`）。
- **菜单栏 · 高级**：
  - 显示内置 Python 版本与组件路径；
  - 「打开脚本目录」；
  - **内置「脚本编辑器」**：可直接查看/修改转换脚本（convert.py 等），保存即写回应用内（改坏可能导致转换失败，请谨慎）。

> 若双击提示「无法打开」：在 Finder 中右键 → 打开，或执行
> `xattr -dr com.apple.quarantine "苹果字典转换器.app"` 解除隔离。

> **Apple Silicon 用户**：DDK 编译器是 x86 程序，需要 **Rosetta 2**。
> 若未安装，应用会弹出提示，按提示在终端执行 `softwareupdate --install-rosetta` 即可。
> （本机若曾用 DictUnifier，说明 Rosetta 早已就绪。）

## 命令行用法

高级用户可直接调用内部脚本：

```bash
APP="苹果字典转换器.app"
PY="$APP/Contents/Resources/python3.13/bin/python3"
CONVERT="$APP/Contents/Resources/scripts/convert.py"

# 自动识别（推荐：自动解包压缩包并判断格式）
"$PY" "$CONVERT" auto 路径/词典.tar.bz2 输出目录 --name 我的词典

# 维基 BZ2
"$PY" "$CONVERT" wiktionary 路径/zhwiktionary-*.xml.bz2 输出目录 --name 维基文言文词典

# 已有 StarDict（.dict.dz/.idx.gz 会自动解压）
"$PY" "$CONVERT" stardict 路径/xxx.ifo 输出目录 --name 我的词典

# MDict（.mdx + 同名 .mdd 必须同目录）
"$PY" "$CONVERT" mdict 路径/xxx.mdx 输出目录 --name 我的词典

# dictkit 系 CSV
"$PY" "$CONVERT" csv 路径/古代汉语词典（第2版）.csv 输出目录 "古代汉语词典（第2版）" --name "古代汉语词典（第2版）" --install

# 任意「词条<TAB>释义」文本
"$PY" "$CONVERT" tabfile 路径/词表.tsv 输出目录 --name 我的词表

# 已有 AppleDict 工程（xxx.xml + plist + css）
"$PY" "$CONVERT" appledict 路径/工程目录 输出目录 --name 我的词典

# 只探测类型，输出 JSON（图形界面用的预检）
"$PY" "$CONVERT" detect 路径/任意源文件
```

常用参数：`--name 名称`（指定输出名）、`--install`（装到系统词典目录）、`--keep-src`（保留全部中间产物：StarDict 源与 AppleDict 编译工程，供调试）。

`auto` 子命令的判定顺序：**压缩包 → 先解到临时目录 → 看里面有没有 `.ifo` / AppleDict `.xml` / `.csv` / 两列文本 / 维基 dump**；
单文件则按扩展名 + 内容嗅探（解压开头找 `<mediawiki>` / `<page>` 判断是不是维基 dump；抽样 200 行判断是不是两列文本）。
若解析出 0 个词条，会在编译前就明确报错，而不是让 DDK 崩出难懂的 perl 错误。
词典名称会做合法性校验：拒绝路径字符（`/ \ : * ? " < > |`）与会被 make/shell 解释的字符（`$` 反引号 `#`），
允许中文、空格和括号。`--keep-src` 对 `appledict` 模式会保留编译工程（路径写在日志里）。

## 三个发行版（按架构）

| .app | 内置 Python | DDK | Rosetta 2 | 适用 |
| --- | --- | --- | --- | --- |
| **苹果字典转换器（64位原生版）** | x86_64 | x86_64 | **不需要转移** | Intel Mac 原生 |
| **苹果字典转换器（Arm64版）** | arm64 | x86_64 | **需要转移**（DDK 是 x86 程序） | Apple Silicon |
| **苹果字典转换器（通用版）** | arm64 + x86_64 两套 | x86_64 | Apple Silicon 上需要；Intel 上不需要 | 一个包通吃，启动时按架构自选 |

三个版本的 `Info.plist` 里都写了 `DictConverterVariant` / `DictConverterRosettaRequired`，Finder「显示简介」和脚本都能读到。
体积分别约 88MB / 97MB / 184MB。DMG 可自行打包（推荐通用版一个包，或按架构分发两个）。

自行打 DMG（把 `.app` 拖进镜像窗口后设好位置即可）：

```bash
# 通用版：一个包通吃
hdiutil create -volname "苹果字典转换器" -srcfolder "苹果字典转换器（通用版）.app" \
  -ov -format UDZO "DictConverter-1.1.1-universal.dmg"

# 按架构分发时分别打（x86_64 版在 Intel 上原生，arm64 版在 Apple Silicon 上需 Rosetta）
hdiutil create -volname "苹果字典转换器" -srcfolder "苹果字典转换器（64位原生版）.app" \
  -ov -format UDZO "DictConverter-1.1.1-x86_64.dmg"
hdiutil create -volname "苹果字典转换器" -srcfolder "苹果字典转换器（Arm64版）.app" \
  -ov -format UDZO "DictConverter-1.1.1-arm64.dmg"
```

也可以打成 **PKG 安装包**（安装到 `/Applications/苹果字典转换器.app`，安装后自动清隔离、补执行位、加 Gatekeeper 白名单）：

```bash
bash packaging/build_pkg.sh arm64     dist/DictConverter-1.1.1-arm64.pkg
bash packaging/build_pkg.sh x86_64    dist/DictConverter-1.1.1-x86_64.pkg
bash packaging/build_pkg.sh universal dist/DictConverter-1.1.1-universal.pkg
```

所有中间文件（staging 目录、`xar.*`、临时 pkg）都只在 `/tmp` 下生成，脚本退出时自动清理；
成品以 `mv` 落到目标路径，桌面和仓库里不会留下临时文件。

`packaging/postinstall.sh` 是安装器完成后自动执行的脚本（清 `com.apple.quarantine`、`chmod +x` 内置工具、`chown root:wheel`、`spctl --add`、弹通知）。package identifier 固定为无斜杠的 `cn.workbuddy.dictionaryconverter.pkg`——带层级的 identifier 会触发安装器 Code=110「BOM 不存在」。

> **macOS 28 起本应用可能失效**（DDK 依赖的私有 API / 编译链随时可能被移除）。后续如有兼容版本会再更新发布。

## 从源码重建本应用

```bash
bash build_app.sh                 # Arm64 版（默认按 uname -m）
ARCH=x86_64 bash build_app.sh     # 64 位原生版
ARCH=universal bash build_app.sh  # 通用版（需两套 Python 源都在位）
```

脚本会从本机已有的 Python + PyGlossary、Apple DDK 路径收集并复制（单架构版可用环境变量 `PYTHON_SRC` / `VENV_SP` / `VENV_SHARE` / `DDK_SRC` 覆盖来源），组装成新的 `.app`。
DDK 默认取仓库同级的 `../dictionary-dicts/ddk_bin`，缺目录或 Python 架构不匹配时会在动手前直接报错，不会静默产出残缺应用。
**打包产物完全自包含**，目标机器无需预装 Python / PyGlossary / DDK。

### App 图标

图标设计取「词典」的「**词**」字，用一个箭头把它变成「**词典**」——正是本工具做的事。
由 `src/make_icon.py`（Pillow + 宋体）生成 1024px 母图，再用 `sips` + `iconutil` 合成 `app.icns`：

```bash
pip install Pillow
python3 src/make_icon.py src   # 重新生成 src/app.icns（build_app.sh 会自动打包进 .app）
```

## 致谢与引用（第三方项目）

本应用站在以下开源/公开项目肩上，特此致谢并标注来源与许可：

| 项目 | 用途 | 许可 | 来源 |
| --- | --- | --- | --- |
| **PyGlossary** | 词典格式转换核心（StarDict ↔ AppleDict 工程） | GPL-3.0 | https://github.com/ilius/pyglossary |
| **Apple Dictionary Development Kit (DDK)** | 把 AppleDict 工程编译成 `.dictionary` | Apple 专有（随 Xcode / DictUnifier 分发） | 取自 DictUnifier.app 自带 DDK |
| **DictUnifier** | 其打包的 DDK 工具链被本应用沿用 | 见其仓库 | https://github.com/ctg/DictUnifier |
| **dictkit/data-dicts** | 提供《古代汉语词典（第2版）》《古汉语常用字字典（第5版）》等 CSV 数据 | 仓库未声明显式许可证；数据版权归原词典编者/出版机构，整理自网络，仅供个人学习 | https://github.com/dictkit/data-dicts |
| **中文维基词典 (zh.wiktionary.org)** | `*.bz2` 源数据 | CC BY-SA 4.0 | https://zh.wiktionary.org |
| **Python 3.13 + 依赖**（lxml, beautifulsoup4, html5lib, openpyxl 等） | 运行时与解析 | PSF / BSD / MIT 等各自许可 | https://www.python.org |

> ⚠️ **关于 DDK 二进制**：本应用内 `Contents/Resources/ddk/` 下的 x86 编译器来自 DictUnifier 自带的 Apple DDK。
> 这些二进制版权归 Apple，仅用于个人/教育用途；如你已自行安装 Apple 官方 Dictionary Development Kit，
> 可用环境变量 `DICT_BUILD_TOOL_BIN` 指向你自己的 DDK `bin` 目录来替换。

## 许可证

本应用自身的打包脚本与转换逻辑以 **MIT** 许可证发布（见 `LICENSE`）。
所打包的第三方组件（PyGlossary / DDK / 词典数据）遵循其各自的许可证与版权声明，详见上方表格与 `NOTICE`。

## 免责声明

所有词典数据版权归原作者/出版机构所有。本工具仅供**个人学习研究**使用，请勿用于商业分发。
