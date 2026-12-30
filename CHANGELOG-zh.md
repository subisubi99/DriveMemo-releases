# DriveMemo - 更新日志

## 0.62.1 (2026-12-30)

- 修复：拖动分隔线或打开、关闭左侧栏时，窗口可能短暂变黑的问题（部分使用不同缩放比例显示器的电脑）
- 修复：切换主题时，不相关的位置可能闪现一个窗口的问题（部分使用不同缩放比例显示器的电脑）
- 修复：向左拖动分隔线时，编辑器右侧出现被拉长的黑色条带的问题
- 在“设置 → 主题”中选择“仅浅色主题”或“仅深色主题”后，无需先点“确定”，“立即切换主题”就会马上按此选择

## 0.62.0 (2026-12-29)

- 标签页：把笔记组成标签页，在编辑区上方来回切换。可以有多个标签组，每组颜色不同，重启后仍在（在列表中右键 → 添加为标签页，或从列表拖到编辑区顶部）
- 每条待办都可设截止日期：在复选框行输入 @tomorrow 或 @fri 再按空格，或输入 /due。有截止日期的待办会集中在“今日”(Ctrl+Shift+T) 的最上方
- 图库 (Ctrl+Shift+I)：在一个窗口中查看和查找所有笔记里的图片。左侧栏也新增了标签页中的笔记和含图片的笔记
- 图片中的文字：搜索时也能找到图片里的文字，右键单击图片即可复制其中的文字（Windows 10 及以上）
- 已保存的搜索会像文件夹一样显示在左侧栏，点击搜索框会立即显示最近的搜索
- 实际的 txt、md 文件的表格单元格中也能放图片（图片保存在该文件旁边的文件夹中）
- 用自己的图片制作收藏标记（最多 10 个）
- 设置：重新整理页面并加上分隔线，可以搜索设置项，也可以只把当前页面恢复为默认值
- 列表：可同时拖动多个文件夹、整个复制文件夹、一起删除文件夹和笔记，并显示 TXT 等类型标签
- 便利贴：便利贴列表显示匹配数和预览行数，浮动窗口与便利贴可原地互换，菜单颜色也与便利贴一致
- 更快：笔记很多时的列表与搜索、切换笔记、打开回收站。空闲时的后台工作也减少了
- 修复：切换到其他笔记再回来后 Ctrl+Z 失效、在复制出的笔记中输入的文字进入原笔记、表格单元格开头的空格消失、窗口置顶自行取消、粘贴清单时出现两个复选框、新笔记的顺序改变，以及连续更改标题时 [[链接]] 没有跟着更新

## 0.61.0 (2026-12-27)

- 笔记里的真正表格：表格以单元格显示，按 F5 选择单元格，即可合并、拆分、调整宽高，设置边框、底色、斜线和对齐。单元格内可以换行，也可以放图片（在空行输入 /table 新建）
- 表格计算：在单元格输入 =A2+B2 或 =SUM(A2:A5) 就会得出结果，修改数字后结果也会更新。点击公式单元格，表格上方会显示公式
- 从 Excel、Google 表格、韩文 Hangul、Word 或网页复制的表格，粘贴后颜色、边框和合并单元格都保留。Excel 和 Google 表格的求和等公式也会一起带入
- 另存为其他格式时表格也保持原样：PDF（新增）、HTML、Word、Excel、PowerPoint
- 笔记加锁：笔记加密保存，直接打开文件也无法阅读（在列表中右键 → 用密码锁定）。忘记密码后任何人都无法打开
- 从其他应用导入：Evernote、Google Keep、Simplenote、Notion、Obsidian 导出的文件（文件菜单）
- 完整备份与恢复：笔记、附件、文件夹和设置存为一个 zip 文件（文件菜单）
- 每日笔记（Ctrl+Alt+D）、标签中的标签（#工作/会议）、自定义快捷键（设置菜单）
- “跟随原文件”可按文件类型分别开关。由 md、txt 文件创建的笔记也会跟随原文件的更改，开关操作也能用 Ctrl+Z 撤销
- 把文件拖到圆形按钮上即可直接打开，并可在资源管理器的“打开方式”列表中显示 DriveMemo（设置 → 文件类型）
- 列表：滚动时出现跳到顶部和底部的按钮；已用浮动窗口打开的笔记也能在列表中选择、重命名和删除；固定的笔记显示在所在文件夹的顶部
- 在其他电脑上更改的设置会直接应用，不再询问（可在提示气泡中撤销），并换上新的程序图标
- 修复：加载设置的窗口反复弹出；替换 PDF 原文件后仍显示旧 PDF；复选框需要点两次；设置窗口首次打开较慢

## 0.60.0 (2026-12-24)

- 便利贴模式：收起主窗口，把笔记像便利贴一样贴在屏幕上。支持颜色、图钉、透明度、贴在桌面上、卷起，屏幕边缘还有环形菜单（用顶部一行的便利贴按钮或 Win+Alt+P 随时切换）
- 提醒：在设定的日期和时间提醒你某条笔记，也可以重复（在列表中右键单击 → 提醒，或输入 /reminder）
- 今日 (Ctrl+Shift+T)：在一个窗口里查看今天的提醒和所有笔记中未勾选的复选框，并直接勾选
- 反向链接：在底部的“链接 n”中查看哪些笔记链接到这条笔记；重命名笔记后链接会自动更新，鼠标指向链接可预览该笔记
- 笔记关系图 (Ctrl+Shift+M)：以图形查看相互链接的笔记，拖动即可建立新链接；把 + 按钮拖到另一条笔记上也会添加链接
- 打印：连同格式、表格和图片一起预览并打印笔记 (Ctrl+Alt+P)；PDF 也会先显示每页在纸上的位置
- 复制笔记和文件夹 (Ctrl+D)、标签建议、从网页拖入链接或文字，以及连同来源粘贴 (Ctrl+Alt+V)
- 新增四种界面语言：简体中文、日语、西班牙语和俄语（设置 → 语言）
- 选中多条笔记后可一起拖动调整顺序；拖到列表边缘停住时，列表会平滑滚动
- 中键滚动、列表和 Markdown 视图的滚动更加流畅，未在查看的图片会从内存中释放
- 文字现在会占满整个窗口宽度（想要居中栏，请在 设置 → 编辑器 中把“文字宽度”设为 680）
- 浮动窗口的图钉每次单击依次切换：普通、窗口置顶、贴在桌面上
- 修复：带复选框的行无法清除格式、Ctrl+滚轮调整文字大小时只在 90% 到 110% 之间变化，以及图片右键菜单过大的问题

## 0.58.1 (2026-12-23)

- 修复：只有你一个人在编辑时，也会自动多出一条内容相同或文字混杂的“冲突”笔记（在 Google 云端硬盘上，几秒内保存同一条笔记两次时会出现）。在另一台电脑上编辑的内容仍会像以前一样单独保留。

## 0.58.0 (2026-12-23)

- 左侧栏：所有笔记、今天编辑的笔记、待办、文件夹外的笔记和带附件的笔记会自动归集，收藏和文件夹也集中在一处（默认开启；用搜索框左侧的按钮或 Ctrl+Shift+E 可在所有电脑上同时开关）
- 关闭左侧栏后功能照常可用：列表上方的收藏行，以及 查看 → 快捷列表
- 把多个文件夹拖到另一个文件夹上，只会移动其中的笔记并删除被拖动的文件夹（按住 Shift 则移动文件夹本身）；文件夹旁的数字表示直接包含的笔记数 / 含子文件夹的笔记数
- 把笔记拖到另一个文件夹时，会询问是移动还是复制（可在 设置 → 列表 中设为始终移动或始终复制）
- 在列表中按住 Ctrl 拖动，可框选多条笔记
- 把资源管理器中的文件拖到文件夹上，即可直接放入该文件夹
- 删除收藏的笔记时，可以选择仅从收藏中移除
- 单击文件夹行只会选中它；再次单击或使用箭头即可展开或折叠
- 开关左侧栏、展开文件夹、移动笔记，以及缩放、字体、行距和日历弹窗，现在都有平滑动画
- 开关左侧栏和调整其宽度也可以用 Ctrl+Z / Ctrl+Y 撤销和重做
- 修复编辑器和 Markdown 视图滚动时偶尔卡顿的问题
- 双击浮动笔记按钮可把所有浮动窗口移到最前；修复关闭提示窗口后浮动窗口被其他程序遮住的问题
- 修复一次附加多张图片时，有时会有一张不在笔记中显示的问题

## 0.57.1 (2026-12-23)

- 修复更改数据文件夹后，云端仍在下载文件时程序卡住的问题（现在会显示进度，并可取消）
- 修复云端较慢时启动可能出现“未响应”的问题（先打开窗口，笔记准备好后再显示）

## 0.57.0 (2026-12-22)

- 主窗口焕然一新：菜单行兼作标题栏，工具栏按钮改为图标，文字排在舒适的居中栏中（可在设置中更改宽度）
- 笔记列表显示预览行、“几分钟前”，以及图片、PDF 和文档标记（搜索框旁的按钮可在 1 行、2 行和关闭之间切换）
- 文件夹可以设置颜色并置顶，还可以同时选中多个文件夹一起移动、设置颜色或置顶
- 在列表中的操作（新建、重命名和移动文件夹、颜色、置顶、标记、移到回收站等）可用 Ctrl+Z / Ctrl+Y 撤销和重做，移动窗口和调整窗口大小也可以
- 附件也能撤销：按 Ctrl+Z 会从正文中移除图片，再按一次会移除附加的文件（移到回收站）
- 新增收藏标记：爱心、旗帜、对勾、感叹号和问号（右键单击标记即可选择；其他电脑升级到 0.57 后也会显示）
- 在资源管理器中放入已打开笔记附件文件夹的图片会自动出现在笔记中，在那里删除后也会从笔记中消失
- 新增动画设置：开启 / 跟随 Windows / 关闭（设置 → 主题）
- 单击主窗口不再把浮动笔记带到最前（可以改回原来的方式）
- Ctrl+W 会关闭浮动笔记并放回列表，在主窗口中则是最小化
- 更快：笔记在后台保存，列表滚动、切换笔记、设置窗口和还原程序都更加流畅
- 保存更安全：同步文件夹离线时留在此电脑上的文字与其他电脑的修改不再互相覆盖
- 辅助备份遇到无法读取的附件文件夹时不再中断，会继续完成其余部分

## 0.56.1 (2026-12-17)

- 刚启动 Windows 或从睡眠中唤醒后的短暂卡顿不再当作错误报告（那是在等待 Windows 准备屏幕，现在只写入记录）

## 0.56.0 (2026-12-12)

- 文字颜色和高亮颜色：选中文字后使用 格式 → 文字颜色 / 高亮颜色，或顶部的颜色按钮（只改变选中的部分；Ctrl+Shift+C / Ctrl+Shift+H 沿用上次的颜色）
- 颜色选择器（色轮和十六进制代码），最多保存 10 种颜色，所有电脑共用
- 笔记颜色：右键单击笔记 → 笔记颜色（在列表中显示色条）；在搜索框中输入 color:red 即可只看这些笔记
- 韩语首辅音搜索（ㅎㄱㄷ 可找到 홍길동），用韩语键盘误打的英文也能找到
- 已保存和最近的搜索：输入时搜索框下方会显示以前的搜索；漏斗按钮 → 保存此搜索（所有电脑共用）
- 粘贴为纯文本 (Ctrl+Shift+V)
- 并排排列浮动窗口（Ctrl+Alt+A 或浮动笔记菜单）：可选当前显示器或所有显示器，按 Ctrl+Z 可立即撤销
- 在列表中右键双击笔记，会以你保存的窗口布局打开；列表的右键菜单按类别分组
- 格式标记（** 和 {red} 等）现在默认在光标所在行也会隐藏；按住左 Alt 键可临时查看
- 所有右键菜单都换成新外观（拖动顶部的手柄可移动，并会记住位置）；鼠标指向菜单栏即可打开菜单
- 保存更安全：笔记先写入临时文件再替换；两台电脑上更改的设置会逐项合并，而不是互相覆盖
- 韩语界面中“浮动笔记”改称“弹出笔记”，连接按钮更短，修复检查其他电脑上更改的实际文件时卡住的问题，以及许多其他修复

## 0.55.0 (2026-12-10)

- / 插入菜单：在行首输入 / 可插入复选框、标题、表格、日期、链接或模板（继续输入可缩小范围，/ Enter 重复上一次，Esc 保留普通的 /）；初期会在空行显示淡淡的提示
- 命令面板 (Ctrl+Shift+P)：按名称查找并运行任意菜单或右键命令
- 后退和前进（Alt+← →、鼠标侧键）：像浏览器一样在刚看过的笔记之间切换
- 大纲栏 (Ctrl+Shift+O)：在右侧显示笔记的 # 标题，单击即可跳转
- #标签 和 [[笔记链接]]：单击 #词 可搜索该标签，单击 [[标题]] 可打开该笔记（输入 [[ 会出现选择列表）
- 搜索筛选：folder:名称 · mark: · has:attach · #标签 · -排除词，也可以从漏斗按钮中选择。在附件文档中找到的结果会显示位置，例如“PDF 第 27 页”
- 替换功能增强 (Ctrl+H)：全字匹配、正则表达式、替换前预览，以及常用整理（删除空行、合并从 PDF 复制的行等）
- 选择相同内容：Alt+J 添加下一处，Ctrl+Shift+L 全部选中，然后输入即可一次全部修改
- 模板输入项：模板中 {customer} 这样的名称会在插入前询问
- 显示空白字符 (Ctrl+Shift+8)，以及导出为 Markdown 或 HTML（另存为）
- 辅助备份会按日期保留每条笔记的早期版本，可从笔记的右键菜单恢复（30 天）
- 其他电脑的更改改为在后台读取，收到大量内容时窗口不再卡住；两台电脑同时更改的标题、文件夹和标记会合并
- 右键单击图片或 GIF → 复制图片，错误报告中加入显示器信息，搜索框文字更平滑，以及许多其他修复

## 0.54.1 (2026-12-04)

- 修复在字体很多的电脑上，打开设置中的字体列表时长时间卡住的问题

## 0.54.0 (2026-12-02)

- 除了 Google 云端硬盘，现在还可以通过 OneDrive、Dropbox、iCloud、Synology、MEGA 或 Naver MYBOX 文件夹同步
- 首次运行时可分别选择主同步文件夹和辅助备份（在“更改数据文件夹”中也可以）
- 辅助备份文件夹现在按电脑分别设置（同一个 NAS 在每台电脑上的路径可能不同）
- 菜单栏右侧的连接状态更准确，云端应用未运行或备份失败时也会显示
- 可以直接在同步状态窗口中更改数据文件夹
- GIF 动图现在可以在编辑器和图片查看器中播放
- 附加图片后会立即显示在笔记中，删除附件时也会一并移除（可在设置中关闭）
- 编辑器的右键菜单不再闪烁
- 配对括号的突出显示现在与字符大小一致
- 修复打开含有许多图片的笔记时，以及跟随源文件时卡住的问题
- 修复在 [Attachment] 行输入特殊字符时出错的问题
- 修复在缩放比例不同（如 150%）的显示器上，状态栏字体按钮的文字贴到边框的问题
- 更改数据文件夹时，之前数据文件夹的笔记和备份不再混入

## 0.53.0 (2026-12-01)

- 编辑更方便：按 # 标题折叠（▾、Ctrl+Shift+[）、行号、关闭自动换行、专注模式 (F11)、转到行 (Ctrl+G)、字数统计 (Ctrl+Shift+G)
- 列块选择：Alt+拖动，或像 Hangul（韩文办公软件）那样按 F4（按两次 F4 会锁定到按 Esc 为止，Ctrl+Alt+拖动可增加区域）；输入或删除会作用于每一行
- 智能括号和引号：输入 ( 会得到 ()，再输入右括号会直接跳过，空括号按一次 Backspace 即可删除，在未闭合的行尾按 Enter 会自动补上
- 突出显示配对的括号（在括号前按 Delete 会删除一对，或右键单击 → 去掉括号），相同的词也会突出显示（F3 / Shift+F3 跳到下一处 / 上一处）
- 为所选文字加上符号（选中后输入 * ( [）、插入链接（Ctrl+K，或在选中的文字上粘贴网址）、更改大小写 (Ctrl+Shift+U)、按段落移动 (Ctrl+↑↓)
- > 引用显示侧边线，--- 显示分隔线 · 字符映射表（Ctrl+F10，类似 Hangul 的符号表加表情符号面板）
- 英文句首自动大写 · 韩英输入模式打错的词，现在在词中间、所选内容和列块中也能更正（并有按钮可再次转换已撤销的词）
- 附加的图片会直接显示在编辑器中对应行的下方 · 图片查看器使用显卡平滑缩放和拖动（最高支持 120Hz 显示器）
- 清单：勾选上级项目会同时勾选其下的项目 · 勾选的项目移到底部（可在设置中选择，取消勾选会移回原处）· 列表技巧的提示气泡
- 笔记列表：单击 📌 可置顶或取消置顶，鼠标指向标题前的图标会显示简短说明 · 双击状态栏的字符数可统计字数
- 编辑相关设置分为五页：编辑器、格式、输入、列表和复选框、选择按钮
- 修复：在浮动窗口的 PDF 中搜索、按 Ctrl+Z 后卡住、错误报告窗口在缩放比例不同的显示器上被截断、提示气泡闪烁，以及图片较多的笔记卡顿

## 0.52.1 (2026-11-30)

- 格式修复：斜体现在可用于高亮或带删除线的文字，叠加的格式标记不再混乱
- “清除格式”会一次清除所有叠加的格式
- 再次按同一个格式按钮（如 B）会取消该格式，即使跨越多行或与其他格式混用也一样（以前会重复添加标记）
- 对多行中的一部分应用格式、标题、复选框、项目符号或文字大小时，会保持原来的选择范围（以前会变成选中整行）
- 即使选择从词的中间或符号旁边开始，粗体和斜体现在也能正确应用

## 0.52.0 (2026-11-30)

- DriveMemo now shows PDFs itself: select and copy text, find (Ctrl+F, wheel for next/previous), links and contents, a zoom bar at the bottom right, one-page or two-page view
- PDF printing is built in too (Ctrl+P, no other PDF app needed), and large PDFs open fast and use less memory
- View Hangul (.hwpx) and PowerPoint (.pptx) files right in the app (with Office installed, PowerPoint in its original look too)
- The main search also finds text inside PDFs and Word, Excel, PowerPoint and Hangul documents you've opened, and highlights the matches in them (Enter / ↑↓ for next/previous)
- Smoother search: Korean no longer breaks when typing fast, a search typed in the wrong Korean/English mode is fixed when you pause, and Esc once clears just the search text
- Save Locally As ▸ choose original, PDF, Word, Excel or PowerPoint
- Clear Formatting (right-click, Format ▾ or the selection buttons) leaves just the plain text
- Tips have a Tip Settings ▸ link, and More ▸ on the update tip opens the release notes
- Also fixed: bookmarks in the original-look view, cut-off text in the error report window, the attachment tip showing too often, and more

## 0.51.0 (2026-11-29)

- Selecting: triple-click selects the whole line, drag selected text to move it (hold Ctrl to copy), drag a checkbox to reorder its line
- Multiple selections: Ctrl+click adds a cursor and Ctrl+drag adds a selection, then type or delete in all of them at once (Korean too, and checkboxes, line menu and selection buttons work on each)
- Numbered lists renumber themselves when you add, remove or move lines (one Ctrl+Z undoes both)
- F5 inserts the current date and time (like Notepad; choose the format in Settings → Typing)
- Templates and snippets: notes in the Templates folder can start a new note or be inserted at the cursor ({date}, {cursor} and others fill in automatically)
- Red underlines for English spelling (built-in dictionary, right-click for suggestions) and automatic fixing of clear English typos (helo → hello)
- Words typed in the wrong Korean/English mode are converted (the input mode switches too; Backspace right after undoes it)
- Input mode indicator 한 / A on the main window's top bar and the floating window's title bar; click to switch
- Tips: drag a tip to move it (remembered), More ▸ opens the feature guide at that topic, tips stay 10 seconds by default
- New feature guide (F1): search box, contents on the left, easier to read, Ctrl+A works
- Settings opens much faster, and explanations moved into ⓘ tips at the end of each line
- Selection buttons sit a little further from the text and can be dragged by their handle; new Delete (selected text only) button

## 0.50.0 (2026-11-28)

- On a list line Tab indents and Shift+Tab outdents the whole line wherever the cursor is, several lines too (indent size in Settings → Typing)
- Backspace right after a checkbox, - or 1. removes the whole mark; quote lines (>) continue with Enter too
- Choose how checked lines look: dimmed / dimmed + strikethrough / unchanged (Settings → Formatting)
- Lines: Alt+↑↓ move · Ctrl+D duplicate · Ctrl+Shift+K delete · Ctrl+J join · with nothing selected Ctrl+C / Ctrl+X take the whole line · Home goes to where the text starts (also right-click → Line)
- Sort selected lines: A to Z · Z to A · unchecked first · remove duplicate lines (right-click → Sort)
- Select several lines for a row of buttons nearby: checkboxes, check, sort, indent, bold — pick from 14 buttons (Settings → Typing → Selection buttons)
- Tips are split into a title and one hint per line for easier reading; Settings has a new Editing group (Editor, Formatting, Typing)
- Fixed: bold or headings on a whole checkbox line broke the box, checkboxes on heading lines were small, ↑ did nothing in notes with wide line spacing, the right-click menu closed because of a tip

## 0.49.1 (2026-11-25)

- List continuation: press Enter on a checkbox, - or 1. line and the next line continues the list (numbers count up, a new box is empty)
- Enter on an empty item ends the list, Shift+Enter makes a plain new line, Enter at the start of an item adds an empty item above (can be turned off in Settings → Typing)
- Select lines and a button appears nearby: Remove Checkboxes if they all have boxes, Add Checkboxes if none do — for all selected lines at once

## 0.49.0 (2026-11-25)

- Follow source: a virtual copy of a PDF, image, Word or Excel file remembers where the original is — overwrite the original with the same name and the attachment updates too (on your other PCs as well, bookmarks and last page kept)
- Right-click → Follow Source ▸ on/off · Change Source File · Show Source in Folder; ↻ in the list (dim if the original can't be found); the default for new copies is in Settings → File Types
- An open PDF reloads on the same page when the file changes (real files and attachments)
- Hovering menus and buttons now shows a full tip bubble instead of a one-line tooltip (every item in the list's right-click menu)
- Tips now default to All (reduce to Important or Minimal in Settings → Help)
- Bookmark list, Sync Status, What's New, Trash, Recent Activity and small dialogs now open on the main window's monitor, not the primary one
- Fixed menus keeping the old colors when the theme changed automatically while they were open
- Fixed the right-click menu staying open when clicking the menu bar, and F1 not bringing a tip back while a menu is open
- Fixed Delete not working right away after returning to a previously viewed PDF from the list

## 0.48.0 (2026-11-22)

- Pin notes to the top of the list (right-click → Pin to Top) — up to 5 at the top of the list and 3 at the top of each folder (Settings → List); drag pinned notes to reorder; shared with your other PCs
- Tip bubbles no longer cover menus or the list — by default they appear in an empty spot of the window
- Tips appear inside the window you are using (main or floating) — before, some showed up in the other window
- Choose where tips appear (Settings → Help): Auto, one of six spots in the window, or right next to the feature (old way)
- Tips are gently tinted so they stand out from the theme, with a color choice (Auto, yellow, sky, green, pink, menu color)
- Using a shortcut from the Feature Guide shows a tip about that feature (copy, save, merge, undo, zoom, permanent delete and more, by tip level)
- Recent Activity shows one row per entry (time · what happened · details); select a row to see all file and note names below, and Save to File
- The activity log now also records writing a new note, editing a note (once per 10 minutes per note), favorite marks and new folders
- Removed the top-bar Sync Status button — the Google Drive and Backup buttons show it instead: green connected, yellow (connected · n waiting) for changes not uploaded yet, red disconnected; click for Sync Status, right-click for data folder/settings or backup options
- F1 now brings back a faded tip in more places — dialogs, the image window, PDF view, the bookmark name box, and right after dropping files
- Closing the file drop question (X or Cancel) in a floating window no longer brings another program to the front

## 0.47.2 (2026-11-21)

- Pasting a screenshot or image into an empty note makes an image note shown right in the editor area (title = image name, [Edit] on the top bar = write text)
- Images another app copied under a meaningless name like {028A…}.png are attached as 'Pasted image date-time'
- Fixed choppy dragging of images (image view and image window)
- Tip bubbles for the attachment bar and image previews

## 0.47.1 (2026-11-20)

- Fixed a 2–5 second delay when quitting — secondary backup now checks only changed files (fast even with many notes)

## 0.47.0 (2026-11-20)

- Italic (Ctrl+I), underline (Ctrl+U) and strikethrough (Ctrl+Shift+X), plus a [Format ▾] button on the top bar (main and floating windows)
- Tip bubbles — a short how-to appears next to a feature when you use it (choose when and how many in Settings → Help; F1 after it fades = show again, Esc = close)
- Fixed choppy scrolling in Help → What's New
- Fixed some installed fonts missing from the list (fonts registered under an English name)
- Resizing selected text with several wheel steps now undoes in one Ctrl+Z
- Formatting fixes (highlight inside resized text, removing bold from several headings, nested sizes)
- Settings: fixed the two choices on Startup & Exit unselecting each other, and cut-off button text

## 0.46.0 (2026-11-20)

- Formatting — **bold**, ==highlight== and # headings are drawn as formatted in the editor (Ctrl+B, Ctrl+Shift+H, Ctrl+1/2/3, right-click → Format; notes stay plain text)
- Resize just the selected text — select it and use Ctrl+wheel (nothing selected still zooms the whole note), Ctrl+] / Ctrl+[, or right-click → Format → Set Text Size
- Set heading sizes in % (Settings → Formatting)
- Choose fonts you installed yourself too (right-click a font file → Install; PCs without that font show Malgun Gothic)
- Help → What's New — see everything that changed since the version you used before, version by version
- Choose where a new note opens — separately for the main and floating windows (Settings → New Note)
- A new folder is created inside the selected folder
- Tooltips explain advanced features the first few times you use them

## 0.45.0 (2026-11-19)

- New note from anywhere with a hotkey (Win+Alt+N) — even while using another program
- Quick Switch (Ctrl+P or the [Quick Switch] button) — find a note by a few letters of its title and open it
- Checklists — start a line with [ ] for a checkbox; click it or press Ctrl+Enter to check
- Folders inside folders (up to 4 levels) — right-click a folder → 'New folder in ○○', Move folder, Open all subfolders
- Choose the color of folder guide lines (default: the theme accent color)
- Settings reorganized — 14 pages by topic, each visible at a glance without scrolling
- Help → Keyboard Shortcuts (Ctrl+/)
- Viewing HTML documents with the Edge engine is now on by default
- File type settings (drag-and-drop, virtual copies) are shared with your other PC
- Settings and Trash windows follow the main window to another monitor
- The search box count also shows which of the found notes you are on
- Fixed the folder rename (F2) box looking misaligned

## 0.43.1 (2026-11-14)

- The search box count also shows which of the found notes you are on (e.g. 1/1 · note 2/6)
- Fixed the folder rename (F2) box looking misaligned with the folder name

## 0.43.0 (2026-11-10)

- Translucent buttons at the top and bottom while scrolling — click to glide quickly to the top or bottom (editor and md·HTML·Word·Excel·CSV·PDF views; turn off in Settings → Editor)
- Attaching several dropped files now orders them by file name
- Notes made with [Combine into new] get a title like Combine does
- When trash cleanup removes attachments first, the Trash view shows it right away
- Fixed the zoom/font wheel changing the main window when a floating window sat over the main window's status bar
- Status bar wheel now works even while the cursor is in a Word·Excel·HTML·PDF view

## 0.42.0 (2026-11-08)

- Trash cleanup — new Trash page in Settings (notes older than 30 days deleted automatically, attachments can go first, size limit, shared by both PCs, Clean now and Empty trash buttons)
- Trash view shows size, total and 'deleted in n days'
- [Combine into new] when dropping several pictures, PDFs etc. — one new note with all of them attached
- Combining real-file pictures, PDFs, Word or Excel files now attaches them to the combined note (they used to be left out)
- Dropping several pictures with 'Attach and view' lets you flip through all of them with ← → or the wheel
- Fixed another program's window jumping to the front when closing Settings, Trash and similar windows

## 0.41.0 (2026-11-08)

- View Word and Excel (docx·xlsx) files inside the app — drop them to show in the editor area (view only, the file is not changed, no macros, no internet)
- HTML that draws charts with scripts asks the first time you open it: 'Allow scripts for this document only' (internet access stays blocked; turn off asking in Settings)
- 'Copy/Move to virtual note' puts the new note right above that file (same folder), titled with the file name (PDFs, pictures, Word and Excel become a note with the file attached)
- Combined notes appear where the first note was (same folder)
- Dropping a file on a real file to attach it creates the new note right above that file
- Numbers in CSV tables no longer wrap inside a cell
- Tells you when you drop a file that is already in the list

## 0.40.0 (2026-11-04)

- View PDFs inside the app — go to page, resume where you left off, drag empty space to pan, zoom
- Bookmarks overhauled — in notes, PDFs and document views alike, with names, several per page, undo for deleted ones, and recent bookmarks shortcuts
- Bookmark list — grouped by document, automatic grouping by words in names, sorting, search, rename
- Drag-and-drop per file type — for non-txt files choose Open as new, Attach only, Attach to new note or Attach and view, and set it per type in Settings → Actions
- View CSV·TSV as tables, view pictures in the editor area
- Clicking the green float button again on a floating note brings it back to the main window

## 0.31.0 (2026-11-03)

- File attachments — drop PDFs, pictures etc. on a note or paste with Ctrl+V (Ctrl+drop = attach, Alt+drop = open as real file; the note that will receive it lights up in the list while dragging)
- Attachment bar: picture previews, picture viewer (‹ › to flip, wheel to zoom), view styles (icons, list, details), select several to save, copy or delete together
- ↑ mark on attachments still uploading to Google Drive; deleting a note sends its attachments to the trash too (restored together)
- Pictures pasted into a Markdown note show in place in the view
- Automatic theme change (View → Theme → Auto change: every 5 minutes to once a day or custom, light or dark themes only)
- Renamed md·html·json copies and notes made with 'Copy to virtual note' also open in view mode
- Confirmation boxes appear over the floating window that asked for them
- Data folder and settings save/load menus moved to the Settings menu; removed the [Combine notes] button from the top bar (Ctrl+M and right-click still work)

## 0.30.4 (2026-11-03)

- When following search results into a floating window's note, the cursor stays in the search box so you can keep going through all notes

## 0.30.3 (2026-11-03)

- Main search also finds notes in floating windows (highlights matches; Enter takes you to that window)
- With many search results, PgDn·PgUp jump a screen at a time

## 0.30.2 (2026-11-03)

- Fixed the ↑ ↓ ✕ symbols on search box buttons looking cut off

## 0.30.1 (2026-11-03)

- Opening a note from search highlights the matches in a color that fits the theme (the current one is stronger; same for Ctrl+F in floating windows)

## 0.30.0 (2026-11-02)

- A brand-new editor — long notes and notes with many symbols open and scroll much faster (you can go back to the old editor in Settings → Editor)
- Middle-click auto scroll, whole-word Hanja conversion
- The list follows real files deleted or moved in File Explorer
- Recent activity log (right-click the activity area or the Help menu; view past days with a calendar)
- 10 new themes and a random theme; changing themes fades smoothly in every window
- Starts faster with many floating windows open

## 0.27.0 (2026-10-29)

- (Experimental) View HTML documents with the Edge engine — Settings → View (same look and speed as a browser, no scripts, no internet)
- Fixed the screen jumping when selecting with Shift+PgDn in a long note
- Smoother scrolling in long notes with many symbols

## 0.26.4 (2026-10-27)

- Faster viewing of large HTML documents (opening, switching notes, closing floating windows)
- The view keeps your place when you change font or size, and remembers your place per note
- No stutter on large documents while holding an arrow key in the list

## 0.26.3 (2026-10-24)

- Fixed opening or closing the Trash freezing for a long time after deleting a large file
- Fixed a possible crash when opening HTML with a broken SVG
- Deleting a new note that was never saved still keeps it in the trash
- Removing a real file from the list while saving fails no longer throws away your edits
- The Trash shows which notes were favorites
- Right-click in view mode for Copy and Select All
- Long notes open a bit faster; link underlines are easier to see

## 0.26.2 (2026-10-23)

- Blocked file: links in md·html documents that could start programs
- If a file can't be read, your edit is kept as a temporary save instead of overwriting changes made elsewhere
- Sending a note to the trash also keeps the latest edit not yet written
- Fixed notes that failed to load being treated as empty and deleted
- Temporary saves from another PC are applied instead of deleted

## 0.26.1 (2026-10-23)

- Font, zoom and line spacing apply right away in md·json·html views
- Scrolling is smoother, matched to the monitor refresh rate
- Fixed broken-looking borders on the zoom, line spacing and font popups

## 0.26.0 (2026-10-23)

- View md·json·html files nicely formatted (switch view/edit: Ctrl+E)
- Charts (SVG) and pictures inside HTML are drawn in the view (nothing is loaded from the internet)
- Virtual notes titled .md·.html·.json also open in view mode (on other PCs too)
- Virtual copies of real files can be chosen separately for text and document files (Settings → Save)
- Large documents open faster in view mode

## 0.25.3 (2026-10-23)

- Fixed freezes caused by real files on a disconnected network folder
- The sync icon turns yellow when there are temporary saves not yet applied
- Cut doesn't delete the text if it couldn't be put on the clipboard
- Unsaved notes are checked before updating or restarting
- Fixed find-in-note searching the wrong place while typing Korean
- Fixed misreading UTF-32 files; warns about files CP949 can't fully read

## 0.25.2 (2026-10-21)

- Fixed floating notes coming back after being deleted together with other notes from the list
- When saving fails, you are asked whether to keep the edit on the desktop before switching notes or closing a floating window (edits could be lost before)
- Empty-note cleanup checks the file contents too (notes that failed to load are not deleted)
- The local copy from Combine notes gets a number instead of overwriting a different file with the same name
- Different temporary saves from several PCs are all kept as conflict copies
- Fixed secondary backup missing files that changed but kept the same size

## 0.25.1 (2026-10-21)

- Your current settings are backed up before loading shared settings from another PC
- File → 'Undo Settings Load' returns to the settings from before loading

## 0.25.0 (2026-10-21)

- Design polish: tidier list columns and lines, short dates, a document icon for real files, the column fit button moved to the top bar
- Line spacing (↕ to the right of the font in the status bar, on screen only)
- New Gray theme
- Change zoom, font and line spacing with the wheel over their status bar boxes; double-click the font box for the default font
- Your place stays put when changing font or size
- Smooth wheel scrolling in the list
- Settings and other windows close smoothly

## 0.24.3 (2026-10-19)

- Fixed submenus flashing white when opening
- Menus appear smoothly (light and dark themes)

## 0.24.2 (2026-10-17)

- Fixed a false 'not responding' error log window after the PC wakes from sleep
- Fixed controls and buttons staying behind when moving a dialog to a monitor with different scaling

## 0.24.1 (2026-10-07)

- Dropping files from File Explorer on a folder row (or a note in a folder) puts them in that folder (the target folder is shown while dragging)

## 0.24.0 (2026-10-06)

- Notes opened in separate windows stay dimmed in their place in the list (click to go to that window; closing it returns it to that row · can be turned off in Settings → View)

## 0.23.1 (2026-10-06)

- If both Google Drive and the temporary save fail, it tries again; edits that couldn't be saved at exit go to a txt on the desktop
- Secondary backup also includes titles, order, folders, marks and shared settings
- Updates install only when the checksum (SHA-256) matches, and only from https addresses
- Files in an old encoding (ANSI) are saved as UTF-8 if they contain characters it can't hold
- The exe shows file information (publisher, version)

## 0.23.0 (2026-10-05)

- Adding a real file to the list (drag-and-drop, Open file) also makes a virtual copy with the same content right above it so other PCs can see it (can be turned off in Settings → Save)

## 0.22.1 (2026-10-04)

- Settings reopens on the page, scroll position and size you last used
- The Settings window can be resized (wider makes descriptions wrap wider)
- Font settings split into the UI font (menus, list, dialogs) and the note font
- Status bar [Font] button: with 'same for all notes', it changes the font for all notes

## 0.22.0 (2026-10-04)

- New installs start with free arrangement sorting
- Status bar messages are easier to notice ('Activity :' + blue text; new messages flash)
- Status bar boxes move smoothly
- File Properties (R) for regular notes too
- New folder in the note right-click menu
- Making a new folder while showing favorites only switches to the full list
- After restoring from the taskbar, clicking the main editor sends floating windows straight behind

## 0.21.2 (2026-10-03)

- Floating windows above the main window slipped beneath it when closing a floating window or minimizing and restoring from the taskbar
- Floating windows opened one after another from the list went under the main window
- Clicking the taskbar while using a floating window minimizes everything at once (it took two clicks)
- Coming back from another program keeps the window order from just before you left

## 0.21.1 (2026-10-03)

- You can keep writing notes with Sync Status, Feature Guide, Settings, bookmark list, change history, Trash and Feedback windows open (they minimize and restore with the main window)
- You can write notes in the main and floating windows while a folder or file picker is open
- Sync Status window: fixed jumping to the top and flicker; new entries appear at the bottom
- Fixed all floating windows docking even when changing the data folder was canceled

## 0.21.0 (2026-10-03)

- Choose the window layout ratio: each click on [Arrange] goes 1:1 → 1:1.6 → 1:2 → 1:3 → 1:4 → 1:5, double-click for 1:3, see or pick the current ratio in the box to the right
- In narrow windows the top and bottom buttons and info boxes move to a second row instead of hiding (main and floating windows)
- Fixed the main window ending up beneath floating windows when restoring from the taskbar or dragging

## 0.20.0 (2026-10-03)

- Favorites menu (right of Help): show all / favorites only, and up to 15 marked notes (click = main window, right-click = separate window)
- [Favorites] button in floating windows: change this note's mark; the box beside it opens a favorite note on top at the same position and size

## 0.19.2 (2026-10-02)

- Dragging an expanded folder moves its notes with it as one block
- Folders are not dropped between another folder's notes, so they don't jump after dropping

## 0.19.1 (2026-10-02)

- After deleting a note, the note just above it is selected instead of jumping to the top of the list

## 0.19.0 (2026-10-02)

- List folders: group notes into folders like File Explorer (New folder Ctrl+Shift+N or ▾ next to [New Note], F2 to rename, expand and collapse)
- In free arrangement, drag folders to move them too; drop a note on a folder row to put it inside
- Drag a whole folder or several selected notes out of the list to open them all as windows where you drop (also with the green button or the menu)
- Expanding, collapsing and new notes slide smoothly; opening many windows and Dock All got faster
- If the program freezes, the cause is recorded so you can send it next time

## 0.18.2 (2026-10-02)

- Settings: the View page is split into 'View' and 'Editor' (status bar, scroll glide, input)
- Settings windows taller than the screen get shorter and scroll

## 0.18.1 (2026-10-01)

- Letters, numbers and symbols are typed half-width even if the input method is in full-width mode (can be turned off in Settings → View → Input)
- Fixed link underlines running about one character too long at the end of the text

## 0.18.0 (2026-09-30)

- Note change history: right-click → Change History to see and restore earlier versions
- File → View Trash: restore deleted notes or delete them permanently
- If a real file (NAS etc.) can't be saved, it is kept on this PC and applied when the connection returns
- Links get a blue underline; a short click opens them (press longer to edit)
- Find and Replace (Ctrl+H), date and time in the status bar

## 0.17.1 (2026-09-29)

- Design polish: new colors (three layered backgrounds in the dark theme, warm paper tones in the light theme)
- Subtle raised buttons, [+ New Note] in blue
- Rounded list selection and search box, wider editor margins
- Gradient title bar on floating windows, crisper dividers (2px on high-DPI monitors)

## 0.17.0 (2026-09-29)

- Choose Korean or English in Settings → Language (applies after restart)
- English UI: Settings → Language (restart to apply)

## 0.16.9 (2026-09-28)

- The main window title shows the file path of the note being edited and the number of notes (real · virtual)
- Floating window titles show the file path after the title
- 'Open containing folder' in the list right-click menu works for virtual notes too (with the file selected in File Explorer)

## 0.16.8 (2026-09-28)

- Taskbar right-click list: [Virtual]/[Real] before titles, and real files show their file type icon
- Real files shown in blue in the status bar and the [Floating Notes] list (same as the list type column)

## 0.16.7 (2026-09-28)

- Closing a floating window made a floating window on another monitor pop up → now only the DriveMemo window right beneath it is activated, and nothing changes if you were using another program

## 0.16.6 (2026-09-28)

- Minimizing only the main window (_ button) hid floating windows behind other programs → floating windows stay in front and the top one is activated

## 0.16.5 (2026-09-28)

- Going from a floating window to another program (e.g. KakaoTalk) and minimizing it left the floating window hidden behind other windows → the floating window comes back to the front

## 0.16.4 (2026-09-28)

- Clicking [Custom Preset] again smoothly returns to the shape before applying it (toggles each click)
- ▾ colors: green = currently in the custom preset shape, red = not, yellow = changed after applying
- Feature Guide (F1) window can be resized and maximized, is wider by default and remembers its size

## 0.16.3 (2026-09-28)

- Floating window custom preset: changing the position, size, zoom, always-on-top etc. of an applied window turns ▾ yellow (differs from what was saved; save again from ▾ yourself)

## 0.16.2 (2026-09-28)

- Applying the custom preset grows and shrinks smoothly instead of snapping
- Maximize and restore of floating windows (button, title bar double-click) are smooth too
- Coming from another program, a single click in the editor puts the cursor there (it took two clicks)

## 0.16.1 (2026-09-28)

- Free arrangement: grab a note row anywhere (no handle needed) and drag up or down to reorder (drag sideways to open in a separate window)
- [Custom Preset][▾] in floating windows: save a window shape (position, size, maximized, always on top, zoom, font) and apply it in one click (▾ green = saved, red = none)
- List right-click → 'Open with Custom Preset'

## 0.16.0 (2026-09-27)

- Speed: fixed slow window opening, resizing and loading with long notes (opening a window went from several seconds in 0.15.0 to under one)
- [↶ Undo] [↷ Redo] next to [+ New Note] in the main window: press and hold for a numbered list of actions → undo up to the one you pick
- Undo keeps the screen and cursor in place; changes out of view are announced as 'Undone off screen (line 5)'
- Button bar at the top of floating windows: [+ New Note] (opens straight in a floating window, Ctrl+N) [↶] [↷] [Floating Notes]
- Fixed undo history being cleared after autosave, and formatted text possibly being pasted into floating windows

## 0.15.0 (2026-09-27)

- The editor now uses Windows' built-in RichEdit: wheel, arrow key and PageUp/Down scrolling glides smoothly (Settings → View → Scroll glide 1–10)
- Hanja: select a word and press the Hanja key (F9) to convert the whole word (호위 → 護衛)
- Editor right-click menu (Undo, Redo, Cut, Copy, Paste), multiple undo
- Ctrl+F in floating windows searches that note; main search results show floating notes as [Floating]
- ✕ (clear) button in the main search box; select all and delete several in the bookmark list
- Fixed the order being reversed when dropping several files in free arrangement

## 0.14.2 (2026-09-27)

- Fixed a crash with an error box when clicking the last note in the list from an empty new note

## 0.14.1 (2026-09-27)

- Send error log: if an error occurs or the app suddenly closes, it keeps a record and asks whether to send it to the developer (Help → Send Error Log)
- When a floating window is narrowed, the zoom and font buttons move to a second status bar row so they are always visible

## 0.14.0 (2026-09-27)

- Right-click DriveMemo on the taskbar for a list of floating notes — click one to bring just that window to the front
- Settings → Font: choose a Windows font, for documents only or the whole program, and per note (status bar [Font] button)
- [↔ Fit Columns] button: title first ↔ show all; [Arrange] uses title first
- Window borders are easier to grab for resizing
- Fixed floating windows on monitors with different scaling shrinking after restarting
- The Last Modified column can be made narrower

## 0.13.1 (2026-09-27)

- Fixed radio buttons and checkboxes looking blurry on monitors with different scaling
- Floating windows can be used and closed while Settings is open
- Fixed New Note and Delete buttons being too big after moving to a lower-scaling monitor

## 0.13.0 (2026-09-26)

- List right-click → Set Title: show your own title instead of the first line (also in floating windows and the floating notes list, shared with other PCs)
- The Hanja key converts the character before the cursor (F9 works too)
- Zoom now looks like a button you can press

## 0.12.2 (2026-09-26)

- Zoom box shows the zoom state (● saved for this note, * changed in this window only)
- Settings → View: list notes with their own zoom, or reset all to default
- Slimmer zoom slider; double-click anywhere on it for the default zoom

## 0.12.1 (2026-09-26)

- Vertical zoom slider (top 500% · middle 100% · bottom 10%)
- Settings → View: remember zoom per note (default is one zoom for all)

## 0.12.0 (2026-09-26)

- Sharp windows even when monitors use different scaling; window positions remembered per monitor arrangement (windows from a missing monitor appear over the main window)
- Floating window position and size remembered per note; fixed them being pulled to the main monitor
- [Floating Notes] button brings a hidden window to the front; floating windows minimize and restore smoothly with the taskbar
- Notepad-like status bar and zoom (default zoom in Settings → View)
- Menus open smoothly; ESC closes the selected floating window first

## 0.11.2 (2026-09-26)

- Smoother animation when returning a note to the list

## 0.11.1 (2026-09-25)

- Minor bug fixes

## 0.11.0 (2026-09-25)

- New list sort 'Smart': notes you read, edit or float for a long time move up (Settings → Interface)
- When the list gets wider, the Last Modified column shows date and time first
- Smoother animations for floating and docking notes

## 0.10.0 (2026-09-25)

- Bookmarks: right-click the scrollbar → 'Bookmark here'. Click a mark on the strip beside the scrollbar to jump there (several allowed; remove from the same menu)
- Remembers where you were reading: coming back from another note or restarting starts where you left off (Settings → Bookmarks, shared with other PCs)
- Fixed the number next to the search box (14/25) being cut off

## 0.9.56 (2026-09-25)

- Rolling the wheel over the search box also moves to the previous/next match
- 'Skip this version' in update notices (that version won't be offered again)
- Help → Roll Back to Previous Version: go back to the version before if you don't like the new one (and you can return)

## 0.9.55 (2026-09-25)

- Automatic update check at every start + every 6 hours while running (once a day missed versions released the same day)
- Retries 10 minutes later if the check fails (for when the internet connects late after boot)

## 0.9.54 (2026-09-25)

- Previous/next match buttons (↑ ↓) and the position (3/27) next to the search box
- ↑/↓ while searching go to the previous/next match (Ctrl+↓ to go to the list)

## 0.9.53 (2026-09-25)

- Adding several files at once puts them in the list in file name order
- Name sort works like File Explorer (numbers compared as numbers: 2 → 10)
- List order is kept when moving several real files to virtual notes

## 0.9.52 (2026-09-25)

- Combine selected notes: [Combine Notes] button, Ctrl+M or right-click to merge several notes into one in list order
- The combined title is made from what the titles have in common (e.g. Ch01~Ch03 combined); choose blank line/divider, creation time and blank line cleanup
- The combined note is a virtual note, and a txt copy is also saved to the default local save folder (can be turned off in Settings)

## 0.9.51 (2026-09-24)

- Scrolls to and selects the search term; Enter (F3) for next, Shift+Enter (Shift+F3) for previous
- Full-width digits and letters (５６７７) are found the same as normal ones (5677)

## 0.9.50 (2026-09-24)

- Help → Send Feedback to Developer: send problems or feature wishes from inside the program (note contents are not sent)

## 0.9.49 (2026-09-24)

- The divider between the list and the note is easier to grab (larger grab area, highlighted on hover)

## 0.9.48 (2026-09-24)

- Help → Check for Updates: check for a new version and download and install it right away
- Checks for a new version once a day at startup (can be turned off in Settings → Startup & Exit)

## 0.9.47 (2026-09-24)

- Now distributed as an executable (exe). Just unzip and run.

## 0.9.46 (2026-09-24)

- Settings → Save: set the default folder for Save Locally As

