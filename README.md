# 批量重命名 Windows 文件：F2、PowerRename、PowerShell 和付费工具全面对比

你的下载文件夹里堆满了几百个文件，名字长得像 `IMG_0417.JPG`、`Screenshot 2026-04-11 143207.png` 或者 `Document (7).docx`。Windows 自带的重命名功能只能帮到你一部分——微软真正针对这个问题的解决方案是一个叫做 PowerRename 的免费附加工具，而在对话框无法实现的地方，PowerShell 还能处理剩下的部分。本指南将涵盖所有这些内容：先介绍内置的 F2 技巧，然后是 PowerRename 及其正则表达式、计数器和日期变量，接着是 PowerShell 命令（可复制粘贴），最后介绍付费的第三方工具在哪些方面表现更好。你最后还会得到一个对比表和一份“避坑”清单。

顺便说一句：本文比较的绝大多数工具都是免费的，你不需要从本页购买任何东西。

## 30 秒内选择你的方法

| 方法 | 最适合 | 查找和替换 | 撤销 | 费用 |
| --- | --- | --- | --- | --- |
| 文件资源管理器 (F2) | 快速带编号的序列 | 否 | Ctrl+Z | 内置 |
| PowerRename (PowerToys) | 模式、正则表达式、带预览的计数器 | 是 | Ctrl+Z | 免费 |
| PowerShell | 数千个文件、自定义逻辑 | 是 | 仅有 `-WhatIf` | 内置 |
| 命令提示符 (`ren`) | 仅扩展名替换 | 有限 | 否 | 内置 |
| 专用重命名器 | EXIF/ID3 元数据、堆叠规则 | 是 | 因工具而异 | 免费（个人使用） |

最后，还有一种情况是这些方法都无法处理的，稍后也会讲到：文件名本身没有任何可利用信息的情况。

## 首先：显示文件扩展名

文件资源管理器默认隐藏 `.jpg` 或 `.pdf` 等扩展名。在进行任何批量重命名之前，请将其打开：在 Windows 11 中，点击 **查看 (View) → 显示 (Show) → 文件名扩展名 (File name extensions)**；在 Windows 10 中，在“查看”选项卡中勾选 **文件名扩展名 (File name extensions)**。如果你看不到扩展名，就无法判断某个工具即将删除、修改还是保留它。

## 方法 1：在文件资源管理器中使用 F2 进行自动编号

这是 Windows 自带的技巧，大多数人都没发现：

1. 打开文件夹并按照你希望编号运行的顺序进行排序——按名称、按日期，随便什么。
2. 选择文件：**Ctrl+A** 选择所有文件，**Ctrl+click** 添加单个文件，**Shift+click** 选择一个范围。
3. 按下 **F2**。其中一个名字变为可编辑状态。
4. 输入新的基础名称，例如 `Lisbon 2026`，然后按下 **Enter**。

每个选中的文件都会获得该名称加上括号中的数字：`Lisbon 2026 (1).jpg`、`Lisbon 2026 (2).jpg`，依此类推。扩展名保持不变。改变主意了？按下 **Ctrl+Z** 即可立即撤销。在重命名新的一批文件时，编号会从上次中断的地方继续，因此你不会遇到重名冲突。

一个额外小贴士：不按 Enter，按下 **Tab**——资源管理器会保存名称并打开下一个文件进行编辑，这对于重命名少量文件非常方便。

F2 方法真正的局限性在于编号格式。你无法控制它，所以你只能得到 `(1)` 和 `(10)`，而不是 `001` 和 `010`。在资源管理器中，`(1)`、`(2)`、`(10)` 的排序是正确的，但许多其他程序会按字典顺序对它们进行排序，从而打乱顺序。如果你需要前导零，请使用 PowerRename 或 PowerShell。

## 方法 2：PowerRename，微软真正的答案

PowerRename 不是需要单独下载的程序——它是 PowerToys 的一部分，这是微软针对高级用户的免费开源实用工具集（最新版本为 0.102，发布于 2026 年 11 月 6 日）。它需要 Windows 11，或带有 x64 或 ARM64 处理器的 Windows 10 2004 (Build 19041) 或更高版本。可以通过三种方式获取：

- 从 Microsoft Store 搜索 Microsoft PowerToys
- 从 GitHub 的 [PowerToys releases](https://github.com/microsoft/PowerToys/releases) 页面获取
- 在终端中运行 `winget install --id Microsoft.PowerToys --source winget`

安装后，打开 PowerToys Settings，选择 **PowerRename**，并确保已启用。这也是你配置上下文菜单位置的地方：**Show PowerRename in** 下拉菜单决定了该条目是显示在 Windows 11 的默认右键菜单中，还是仅显示在扩展的 **显示更多选项 (Show more options)** 菜单中。我还建议保持 **Enable auto-complete for the search and replace fields** 处于开启状态——它在你输入时建议之前的搜索词，默认提供 10 个建议。

现在，日常工作看起来是这样的：在文件资源管理器中选择你的文件，右键单击，选择 **Rename with PowerRename**。你将获得一个包含 **Search for** 字段、**Replace with** 字段、选项列表和 **Preview** 面板的窗口，显示新旧名称并列对比。在你点击 **Apply** 之前什么都不会发生，因此你可以随意尝试。

### 简单查找和替换

所有文件名中的 `IMG_` → `Berlin-2026_`？只需在两个字段中输入内容并查看预览即可。关键选项：

- **Match all occurrences** 替换每个匹配项，而不仅仅是第一个
- **Apply to**：仅文件名、仅扩展名或两者——对于日常任务，请保持在“仅文件名”，除非你真的想更改扩展名
- **Text formatting**：小写、大写、首字母大写或每个单词首字母大写
- **Enumerate items**：在 **Replace with** 字段中启用计数器

### 不需要前导零的计数器

这就是解决 F2 编号问题的方法。启用 **Use regular expressions** 和 **Enumerate items**，将 **Apply to** 设置为仅文件名，搜索 `.*` 并替换为：


Lisbon_${start=1;padding=3}


你会得到 `Lisbon_001.jpg`、`Lisbon_002.jpg`、`Lisbon_010.jpg`——这些名字在任何应用程序中都能正确排序，而不仅仅是资源管理器。计数器模式可以组合使用：微软自己的示例搜索 "a" 并替换为 `Image_${padding=4;increment=2;start=10}`，将 `a.jpg`、`ab.jpg`、`abc.jpg` 转换为 `Image_0010.jpg`、`Image_0012_b.jpg`、`Image_0014_bc.jpg`。

### 文件创建日期

**Replace with** 字段接受用于文件创建日期和时间的变量模式：`$YYYY`、`$YY`、`$MM`、`$DD`、`$MMM`（缩写月份）、`$hh`、`$mm`、`$ss`，以及更多变体——点击该字段中的 tooltip 即可查看并选择它们。微软的示例：搜索 `powertoys` 并替换为 `$MMM-$DD-$YY-powertoys`，将 2020 年 11 月 2 日和 3 日创建的文件转换为 `Nov-02-20-powertoys.png` 和 `Nov-03-20-powertoys-menu.png`。对于你打算按日期排序的文件名，请使用年-月-日顺序（`$YYYY-$MM-$DD`）而不是日-月-年——这是唯一在任何地方都能按时间顺序排序的格式。

还有一个额外的好处，特别适合摄影师：PowerRename 可以从照片中提取 EXIF 元数据——`$CAMERA_MAKE`、`$CAMERA_MODEL`、`$LENS`、`$ISO`、`$APERTURE`、`$SHUTTER`、`$FOCAL`，以及带有 `$DATE_TAKEN_YYYY` / `$DATE_TAKEN_MM` / `$DATE_TAKEN_DD` 等模式的拍摄日期，加上 `$WIDTH` 和 `$HEIGHT`。除非你在 PowerToys 设置中单独启用，否则这些功能默认是关闭的。

### 真正需要用到正则表达式的时候

对于复杂的工作——重新排序文件名的一部分、删除固定数量的字符、仅在文件名缺少扩展名时才添加扩展名——请勾选 **Use regular expressions**。PowerRename 默认使用 ECMAScript 语法；如果你需要反向查找（lookbehind），可以在 PowerToys 设置中启用 **Use Boost library**。最常用的模式如下：

| 搜索 | 替换为 | 结果 |
| --- | --- | --- |
| `(.*).png` | `foo_$1.png` | 在 PNG 名称前添加 `foo_` |
| `(.*).png` | `$1_foo.png` | 在末尾追加 `_foo` |
| `(.*)` | `$1.txt` | 为每个文件添加 `.txt` 扩展名 |
| `(^\w+\.$)\|(^\w+$)` | `$2.txt` | 仅为没有扩展名的文件添加 `.txt` |
| `(\d{2})-(\d{2})-(\d{4})` | `$3-$2-$1` | 将 `29-03-2020` 变为 `2020-03-29` |
| `^.{n}` 或 `.{n}$` | (空) | 从开头或结尾删去 n 个字符 |
| `^(.{n})(.*)` | `$1foo$2` | 在距开头 n 个字符处插入 `foo` |

如果不需要正则表达式，请不要使用——普通的查找和替换已经足够了，而且出错的空间更小。

### 预览窗格和撤销

预览是你的安全保障。第一列 **Original** 中的复选框允许你将任何文件排除在重命名之外，即使它匹配你的搜索条件。点击 **Renamed** 列标题会切换视图，仅显示即将被重命名的文件。对自己满意后，点击 **Apply**——如果结果错了，文件资源管理器的 **Undo Rename**（**Ctrl+Z**）可以撤销最后一次批量更改。话虽如此，在运行涉及数千个文件的复杂模式之前，先在几个文件的副本上进行测试。

需要注意的一个默认设置：**Include subfolders**（包含子文件夹）选项是开启的，因此重命名操作可能会触及比你预期更深层的文件。如果不起作用，请关闭它。

## 方法 3：用于不受限规则的 PowerShell

PowerShell 是 Windows 自带的。在文件夹中，右键单击空白区域并选择 **Open in Terminal**，或者打开 PowerShell 并使用 `cd` 导航。核心模式始终相同：`Get-ChildItem` 列出文件，管道将其发送到 `Rename-Item`，脚本块计算每个新名称。

首先，了解安全机制：在以下任何命令中添加 `-WhatIf`，PowerShell 就会列出它*将要*进行的一切操作，而不会更改任何内容。在删除它以执行实际运行之前，请务必务必先检查该列表。

**在每个名称中替换文本：**

powershell
Get-ChildItem -File -Filter '*draft*' |
  Rename-Item -NewName { $_.Name -replace 'draft', 'final' } -WhatIf


`-replace` 使用正则表达式且不区分大小写；`-Filter '*draft*'` 确保仅将实际包含该词的文件通过管道传输，因为将文件重命名为其当前名称会产生错误。

**更改扩展名：**

powershell
Get-ChildItem -File -Filter '*.jpeg' |
  Rename-Item -NewName { $_.BaseName + '.jpg' }


**将空格替换为下划线：**

powershell
Get-ChildItem -File | Where-Object Name -like '* *' |
  Rename-Item -NewName { $_.Name -replace ' ', '_' }


**带前导零的编号文件，按修改日期排序：**

powershell
$i = 1
Get-ChildItem -File -Filter '*.jpg' | Sort-Object LastWriteTime | ForEach-Object {
  Rename-Item -LiteralPath $_.FullName -NewName ('Lisbon_{0:D3}{1}' -f $i, $_.Extension)
  $i++
}


`{0:D3}` 将计数器填充为三位数字，`$_.Extension` 保留原始扩展名，`Sort-Object LastWriteTime` 使编号遵循时间顺序——若要按字母顺序排序，请切换为 `Sort-Object Name`。

**包含子文件夹** —— 括号很重要，因为它们会强制 PowerShell 在任何重命名开始之前收集完整列表，这样刚刚重命名的文件就不会被再次捕获：

powershell
(Get-ChildItem -File -Recurse -Filter '*.jpeg') |
  Rename-Item -NewName { $_.BaseName + '.jpg' }


PowerShell 的诚实缺点：应用后没有撤销功能。`-WhatIf` 预览就是你的安全保障，所以请切实使用它。

## 方法 4：付费工具真正胜出的地方

对于高级用户，独立的重命名工具仍然值得安装。

**Bulk Rename Utility** 是资深人士的首选：一个包含大约十四个选项面板的窗口，所有选项都可以通过实时预览同时应用。它能处理几乎所有基于规则的操作——包括 EXIF 和 ID3 元数据——并且可以轻松应对包含 100,000 个条目的文件夹，同时保持极小的内存占用。个人使用免费，商业使用需要付费许可（目前为 92.95 美元）。真正的成本是学习曲线；这是一个需要你去学习的工具，而不是拿来即用的。

**Advanced Renamer** 采用了一种更友好的基于规则的方法，适用于文件、文件夹和媒体，个人使用免费，商业使用需付费。

**File Renamer** 处理成百上千个带有自定义名称模式和编号掩码的文件，如果不够完美，有一个预览步骤——但其 Undo 功能被锁定在付费的 Deluxe 版本中，而且似乎已经不再积极开发，因此请从信誉良好的下载镜像获取。

除非你确实需要堆叠规则或标记元数据，否则老实说：PowerRename 加上 PowerShell 已经覆盖了 Windows 上绝大多数基于规则的批量重命名，而且完全免费。

## 没有工具能做到的事：名称在文件内部

注意你实际面临的是哪一类任务。如果旧名称中已经包含了你想要的任何内容（日期、相机型号、连续数字），上述所有方法都适用。但如果你的文件夹中包含 `scan_0042.pdf`、`Document (7).docx` 和 `WhatsApp Image 2026-04-02.jpeg`，那么任何规则都无济于事——因为信息根本不在文件名中。传统的重命名工具（包括 PowerRename）不会打开 PDF 来查找发票号码，也不会查看屏幕截图来了解其内容。基于内容的重命名——即由 AI 读取文件并生成类似 `2026-03-19_brightline_invoice-4471.pdf` 的名称——是一个独立的、新兴的工具类别（FilesDesk 和 NameQuick 都属于这一类，而 File Arbor 则通过基于规则的读取内部文档内容来实现这一点）。如果这听起来像是你的实际问题，这是另一条路径，我建议明确从这里开始。

## 导致重命名出错的 Windows 陷阱

- **260 字符的路径限制。** Windows 默认限制*完整路径*（文件夹加上文件名）为 260 个字符。嵌套较深的描述性名称会不知不觉撞到这个限制，导致重命名失败，且报错信息晦涩难懂。解决方法通常是缩短文件夹结构，而不是缩短名称。
- **保留字符和名称。** 在 Windows 文件名中，`\ / : * ? " < > |` 是非法的；`CON`、`PRN`、`AUX`、`NUL`、`COM1`–`COM9` 和 `LPT1`–`LPT9` 是完全保留的。尾部的空格和句点会被静默清除。千万不要在游戏文件夹、驱动程序包或应用程序安装目录中运行批量重命名工具——这些程序通常依赖其文件名。
- **只要有可能，请优先使用以日期开头、零填充的命名。** 一个以 `2026-11-17` 开头，后跟简短描述的名称（例如 `2026-11-17 Acme invoice.pdf`）可以在任何系统上的每个文件管理器中正确排序，并且比 `scan0042.pdf` 更有用。

## 最后一个想法，针对*构建*这类工具的人

本指南的大部分读者只是在整理他们的照片。但其中一小部分人——读到这篇文章的独立开发者——正在计划构建下一个重命名器、整理器或实用程序，而这一小部分人有一个大多数指南从未提及的问题：你需要处理支付、订阅、税务和联属合作伙伴关系，而你并不想构建这些基础设施。

[👉 Creem](https://www.creem.io/affiliate?code=AFFPITIGS8RX) 是一个专为独立软件卖家设计的商户记录 (merchant-of-record) 平台：它负责结账、订阅、合规和支付，其联属营销中心允许商家设置佣金率（每个产品 0-100%），并通过推荐链接、点击和转化跟踪自动处理联属归属和支出。它通过仪表板和 REST API 运作——邀请合作伙伴、读取佣金数据并列出每位合作伙伴的统计信息都是通过记录在案的端点完成的。它没有重命名按钮，你也不应该从这里开始——但如果你正在发布一个文件实用程序并希望通过联属计划进行分发，这就是为此构建的基础设施。完全披露：该链接是我的联属链接，如果你通过它加入，我会赚取佣金；加入该计划本身是免费的，所以成本对你来说是零。

对于其他所有人：使用 F2 处理快速序列，安装 PowerToys 并让 PowerRename 处理所有有规律的操作，在数千个文件上运行任何命令之前，务必先使用 PowerShell `-WhatIf` 进行检查。
