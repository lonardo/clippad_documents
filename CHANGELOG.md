# Changelog / 更新日志

All public product changes must be copied from the matching signed Release. This file must not contain a version or date that has not actually been published.

所有公开产品变更必须从对应的签名 Release 同步。本文件不得填写尚未真实发布的版本号或日期。

## Unreleased / 未发布

Documentation updates that are not tied to a new installer may land here until the next signed Release.

未绑定新安装包的文档更新可先记在这里，直到下一个签名 Release。

## [1.0.0.1020] - 2026-12-30

Public GitHub Release: https://github.com/lonardo/clippad_documents/releases/tag/1.0.0.1020

- Fixed Ctrl+N and Ctrl+O opening a browser window or file dialog while the workbench has focus. Copy still works.
- Fixed Word workbench sessions staying on another document or answering for it after you switch documents.
- Fixed the workbench opening before its page is ready, and focus being pulled away when you click in the Word document.
- Improved the About page, installer, and add-in registration name to Office AI Assistant, with the Chinese name Office 办公助手. The ribbon label remains AI Assistant.
- Improved the product icon so the installer, add-in, and helper use the rounded logo.
- Added workbench input history so the Up and Down arrows recall recent entries.
- Added Excel intent confirmation in the workbench that records the choice and does not change cells.
- Added previews for Excel percent and thousands formats, and for selections that appear later.

- 修复工作台获得焦点时按下 Ctrl+N 或 Ctrl+O 会打开浏览器窗口或文件对话框的问题，复制快捷键保持可用。
- 修复在 Word 里切换文档后，工作台仍停留在另一篇文档或继续回复那篇文档的问题。
- 修复工作台再次打开时页面尚未准备好就显示，以及在 Word 中点击正文时焦点被拉走的问题。
- 优化关于页、安装程序和加载项登记名称，中文显示为 Office 办公助手，英文显示为 Office AI Assistant，功能区名称仍为 AI Assistant。
- 优化产品图标，安装包、加载项和辅助程序改用圆角标志。
- 新增工作台输入历史，可用上箭头和下箭头回看最近输入。
- 新增在工作台确认 Excel 意图时只记录选择、不修改单元格。
- 新增 Excel 百分比和千分位等数字格式预览，以及较晚出现的选区预览。

### Compatibility / 兼容性

- Windows: desktop Windows with Office 2010 or later, including Microsoft 365 desktop.
- Office: Word, Excel, PowerPoint.
- 32/64-bit: both, matching the installed Office bitness.

### Assets / 发布资产

- OfficeAddinSetup.exe
- SHA256: 282fc6d000a93825c8b79df001df2120712cb7afcc7a79cc1ffb72f138895096
- Signature: Valid (Ningbo Wang)

## [1.0.0.1019] - 2026-12-18

Public GitHub Release: https://github.com/lonardo/clippad_documents/releases/tag/1.0.0.1019

- Added Word heading cleanup in the workbench: select text, pick Heading 1 to 9, confirm the paragraphs, apply once, and undo once in Word. The same task remembers it; you can view the source, change it, or clear it. Continue organizing headings opens this task and does not edit the document. A changed or restored selection uses the current text. Another document does not inherit it.
- Fixed background crash records missing the fault location.
- Fixed Word freezing for several seconds while the workbench read the command catalog.
- Improved long sessions and the session list: recent items show first, and older ones open on demand.
- Fixed English UI still showing Chinese for search types, the Ribbon insight button, generation progress, and command-editor insight options.
- Fixed reopening the workbench overwriting the saved session before the read finishes.

- 新增在 Word 工作台整理标题：选中正文，选择标题 1 到 9，看清将要改的段落，确认后一次应用，并用 Word 自己的撤销一次收回。同一次任务会记住已确认的标题，可以查看来源、改选或清除；点「继续整理标题」会进入这次任务，不会直接改文档。选区变了或恢复旧会话后，按当前选区确认，不会套到旧范围。另一份文档不会沿用这份已确认的标题。
- 修复后台崩溃时记录不到出错位置的问题。
- 修复打开工作台时读取指令目录把 Word 卡住数秒的问题。
- 优化较长的会话和会话列表，先显示最近的一段，更早的消息和其余会话按需展开。
- 修复英文界面里搜索类型、功能区洞察按钮、生成进度和指令编辑里的洞察选项仍显示中文的问题。
- 修复重新打开工作台时，在读取完成前覆盖已保存会话的问题。

### Compatibility / 兼容性

- Windows: desktop Windows with Office 2010 or later, including Microsoft 365 desktop.
- Office: Word, Excel, PowerPoint.
- 32/64-bit: both, matching the installed Office bitness.

### Assets / 发布资产

- OfficeAddinSetup.exe
- SHA256: 267e113968ddf9d42a3b8917c9df5c6e6988f9e29d9df95b147c43e37a7bf723
- Signature: Valid (Ningbo Wang)

## [1.0.0.1018] - 2026-12-03

Public GitHub Release: https://github.com/lonardo/clippad_documents/releases/tag/1.0.0.1018

- Fixed Chinese names turning into garbled text when pinning a command to My Toolbar.
- Fixed garbled Chinese when the workbench replaces the selection with a translation.
- Fixed occasional crashes when closing a document, switching windows, or reading the selection.
- Improved the workbench so insights no longer pop up while it is already open, and the Ribbon Smart Suggestions button shows a dot.
- Improved Settings so opening it is no longer blocked by secondary loading.
- Improved the workbench so it follows the current document window.
- Improved diagnostic logs so a log rolls over after about 10 MB instead of growing without limit.
- Added recording of Ribbon Bold, Italic, alignment, and font size, plus Excel percent and decimal styles, in operation insights by default.
- Added a Word prompt when the same action changed several places and one place is still unchanged; it only prompts and does not change the document.
- Added insight cards split into observation, judgment, and suggestion.
- Added workbench memory for how far this task has gone, so reopening returns to that step and does not repeat document changes that were already made.
- Added a workbench explanation, before it changes the document, of how far this run can go.
- Known issue: repeating Italic or Excel Percent Style with F4 may not be recorded.

- 修复钉到我的工具栏时中文名称变成乱码的问题。
- 修复工作台把翻译结果替换进选区时中文乱码的问题。
- 修复关闭文档、切换窗口或读取选区时偶发崩溃的问题。
- 优化工作台已经打开时不再弹出洞察，功能区「智能建议」显示圆点。
- 优化设置页打开时不再被次要加载挡住。
- 优化工作台跟着当前文档窗口。
- 优化诊断日志超过约 10 MB 后自动换新，避免一直变大。
- 新增功能区上的加粗、斜体、对齐、字号，以及 Excel 的百分比和小数位样式，默认会被操作洞察记下来。
- 新增 Word 里同一组操作改了多处、还有一处没改到时的提示，只提示，不自动改文档。
- 新增洞察卡片分成观察、判断和建议。
- 新增工作台记住这次任务做到哪一步，重新打开回到原步骤，不会把已经做过的修改再做一遍。
- 新增工作台在改文档之前先说明这次能做到哪一步。
- 已知问题：用 F4 重复斜体或 Excel 百分比样式时，这次操作可能不会被洞察记下来。

### Compatibility / 兼容性

- Windows: desktop Windows with Office 2010 or later, including Microsoft 365 desktop.
- Office: Word, Excel, PowerPoint.
- 32/64-bit: both, matching the installed Office bitness.

### Assets / 发布资产

- OfficeAddinSetup.exe
- SHA256: af863d2767ae492a869d976e0cc14eece773d0e67d15c24fc7f433495474a042
- Signature: Valid (Ningbo Wang)

## [1.0.0.1017] - 2026-11-12

Public GitHub Release: https://github.com/lonardo/clippad_documents/releases/tag/1.0.0.1017

- Fixed the archive star map leaving empty margins after the popup is resized.
- Fixed Word crashing when search prewarm unloaded the add-in.
- Fixed the workbench sometimes crashing while clearing a live run.
- Improved a saved command so confirming it from a suggestion runs it directly, without opening a preview first.
- Improved a binding whose script has changed so the archive only shows it and it cannot trigger or run.
- Improved settings so insight suggestions can be turned off on their own; saved commands can still be run by hand.
- Added an archive star map that shows actions, behaviors, and bindings by layer, with wheel zoom, drag, and fit.
- Added viewing this judgment from an insight and locating that record in the archive.
- Added replacing, inserting below, copying, or discarding a selection result; a changed selection is not written.
- Extended the font-size prompt to PowerPoint when the same text tries several sizes; nothing runs automatically.
- Extended toolbar pinning so a market-installed command cannot be pinned, and a pinned run asks first.
- Host API v1 still lists the same 126 methods. Write `confirmMode` as `required`. An empty value or `preview_first` is treated as `required`. `auto` is still rejected.

- 修复档案柜星图在窗口拉大后四周留白、不能铺满弹窗的问题。
- 修复 Word 搜索预热时加载项被卸掉导致崩溃的问题。
- 修复工作台清理进行中的任务时可能崩溃的问题。
- 优化已保存指令从建议确认后直接执行，不再先强制打开预演。
- 优化脚本已变更的绑定只在档案柜里展示，不能再触发或执行。
- 优化设置里可以单独关闭洞察建议，关闭后不再弹出，已保存指令仍可手动运行。
- 新增档案柜星图，可按层次查看动作、行为和绑定，并支持滚轮缩放、拖动和适配。
- 新增从洞察里查看这条判断，并在档案柜里定位到对应记录。
- 新增选区结果可以替换选区、插到下面、复制或放弃，选区已变化时不会写入。
- 拓展同一处文字反复改字号时，PowerPoint 也会提示是否停在最后一次，且不会自动改文档。
- 拓展市场安装的指令不能钉到工具栏，钉选后运行会先确认，取消则不改文档。
- Host API v1 仍是同样的 126 个方法。绑定请写 `required`。空值或 `preview_first` 会按 `required` 处理。`auto` 仍会被拒绝。

### Compatibility / 兼容性

- Windows: desktop Windows with Office 2010 or later, including Microsoft 365 desktop.
- Office: Word, Excel, PowerPoint.
- 32/64-bit: both, matching the installed Office bitness.

### Assets / 发布资产

- OfficeAddinSetup.exe
- SHA256: 87d0de61ae5f0c3bd87b8a23faaf3955f13b22d3f5157d7fb8a08a2a40b0cefb
- Signature: Valid (Ningbo Wang)

## [1.0.0.1016] - 2026-11-04

Public GitHub Release: https://github.com/lonardo/clippad_documents/releases/tag/1.0.0.1016

- Fixed Bold and other Ribbon format actions sometimes not being recognized.
- Fixed clicking the window close button being treated as a Ribbon action.
- Fixed reopening Settings still bypassing the cache and adding an extra history page.
- Fixed English mode still showing Chinese for clearing local records, viewing a script, and confirming a write.
- Improved operation insights to a single Enable operation insights switch, while the diagnostic log and read-status check stay separate.
- Improved formatting insights so they are judged after you change formatting, instead of scanning the document on a timer.
- Improved Later, dismiss, and reject so restarting Office still waits out the original quiet period.
- Improved insights so they appear only for formatting and review actions that match, with fewer mismatched suggestions.
- Improved the workbench so existing-command choices match the current Office app, and suggestion popups grow to fit their text.
- Improved the More ribbon group and the search-scope name so they match the real scope, and insight scripts stay collapsed until opened.
- Added clearing local operation records from the archive. It asks first, and saved commands stay.

- 修复加粗等功能区格式操作有时识别不到的问题。
- 修复点窗口关闭按钮时被当成功能区操作的问题。
- 修复再次打开设置页时仍跳过缓存、返回时多出一页历史的问题。
- 修复英文界面里清理本机记录、查看脚本和确认写入仍显示中文的问题。
- 优化操作洞察收成一个「启用操作洞察」开关，写诊断日志和查看读取状态仍单独保留。
- 优化格式洞察改为在你改完格式后再判断，不再定时扫描文档。
- 优化点稍后、关闭或拒绝洞察后，重启 Office 仍按原来的时间先不重复弹出。
- 优化洞察只在能对上的格式和修订动作上出现，减少对不上的建议。
- 优化工作台只列出当前 Office 能用的已有指令，建议弹层按文字高度展开。
- 优化功能区「更多」分组和搜索范围名称与实际范围一致，洞察脚本默认收起。
- 新增在档案柜里清理本机操作记录，清理前会先询问，已保存的指令会保留。

### Compatibility / 兼容性

- Windows: desktop Windows with Office 2010 or later, including Microsoft 365 desktop.
- Office: Word, Excel, PowerPoint.
- 32/64-bit: both, matching the installed Office bitness.

### Assets / 发布资产

- OfficeAddinSetup.exe
- SHA256: 0599a310d55d74b5f201b54559bb1b7081ad3c07cf9dc9c381ddab272e2b434d
- Signature: Valid (Ningbo Wang)

## [1.0.0.1015] - 2026-10-27

Public GitHub Release: https://github.com/lonardo/clippad_documents/releases/tag/1.0.0.1015

- Fixed clicking a Ribbon search result closing the popup and stopping further typing.
- Fixed Ribbon search results covering the search box.
- Fixed global search and the Ribbon search box opening together.
- Fixed a Word workbench dropdown closing by itself when clicked.
- Fixed a pinned workbench growing wider on every refresh.
- Fixed Smart Suggestions saying the engine was not initialized.
- Added workbench follow-up history, Markdown answers, and text that appears while it is still generating.
- Improved the workbench so it can shrink, a long title is truncated, and the send button stays on screen.
- Improved the command list so a second open does not reread unchanged scripts.
- Improved settings so reopening the page no longer forces a cache bypass.

- 修复点击功能区搜索结果时弹层马上收回、后面无法继续输入的问题。
- 修复功能区搜索结果挡住搜索框的问题。
- 修复全局搜索和功能区搜索框同时打开的问题。
- 修复 Word 工作台里点开下拉列表时，列表自己关掉的问题。
- 修复钉住工作台宽度后，刷新把窗口越撑越宽的问题。
- 修复点击智能建议时提示引擎尚未初始化的问题。
- 新增工作台对话会记住后续上下文，回答可以按 Markdown 显示，并在生成过程中逐步出现。
- 优化工作台窗口可以收到更窄，标题过长时会省略，发送按钮仍留在屏幕上。
- 优化再次打开指令列表时，未改动的脚本不再逐个重读。
- 优化再次打开设置页时不再强制跳过缓存。

### Compatibility / 兼容性

- Windows: desktop Windows with Office 2010 or later, including Microsoft 365 desktop.
- Office: Word, Excel, PowerPoint.
- 32/64-bit: both, matching the installed Office bitness.

### Assets / 发布资产

- OfficeAddinSetup.exe
- SHA256: 215949ce6639fdae3bcf0c0809763c0bb9cd2b1f84be9286c263742f8192c838
- Signature: Valid (Ningbo Wang)

## [1.0.0.1013] - 2026-09-29

- Fixed workbench typing in Word and Excel losing Chinese input, paste, shortcuts, and characters after returning from the document.
- Fixed preview confirmation being covered by the preview.
- Fixed a workbench page that sometimes stayed blank.
- Improved reopening the workbench so it restores the locally saved preview and task note.
- Improved Excel cross-sheet confirmation to one frameless prompt.
- Extended opening an insight in the workbench so it carries the observed selection and operation.
- Added a settings check for whether the insight window can open.

- 修复 Word 和 Excel 工作台输入时中文、粘贴、快捷键丢失，以及从正文回到工作台后字符不在工作台的问题。
- 修复预览确认被预览挡住的问题。
- 修复工作台偶发打开成空白页的问题。
- 优化重新打开工作台时恢复本机保存的预览和任务说明。
- 优化 Excel 跨表核对改为一张无边框确认。
- 拓展从洞察窗口展开到工作台时带上刚才的选区和操作。
- 新增设置里可以检查洞察窗口是否能弹出。

### Security / 安全

- None.

### Compatibility / 兼容性

- Windows: desktop Windows with Office 2010 or later, including Microsoft 365 desktop.
- Office: Word, Excel, PowerPoint.
- 32/64-bit: both, matching the installed Office bitness.

### Assets / 发布资产

- OfficeAddinSetup.exe
- SHA256: f5715ae301e03305036d8fca1a5f026b262f74481c06e179e621a5171529165a
- Signature: Valid (Ningbo Wang)

Public GitHub Release: https://github.com/lonardo/clippad_documents/releases/tag/1.0.0.1013

## [1.0.0.1012] - 2026-09-16

### Added / 新增

- None. This build tightens existing insight, Excel candidate, and startup/close behavior.

### Changed / 变更

- Visible insight prompts require repeated independent behavior in the same document.
- Excel cross-sheet reconciliation cards appear only when workbook, sheet, and selection context is stable.
- Excel avoids UIA tracking before a workbook is opened.

### Fixed / 修复

- Word/Excel insight trigger boundaries and Excel start-page close interaction with UIA.
- Suggestion card layout and action affordances.

### Security / 安全

- None.

### Compatibility / 兼容性

- Windows: desktop Windows with Office 2010 or later, including Microsoft 365 desktop.
- Office: Word, Excel, PowerPoint.
- 32/64-bit: both, matching the installed Office bitness.

### Assets / 发布资产

- OfficeAddinSetup.exe
- SHA256: 5d6bfb7c143f60ed28cddbf3edd2e3b5e31053d755e19a3a2e30fd2754bad0af
- Signature: Valid (Ningbo Wang)

Public GitHub Release: https://github.com/lonardo/clippad_documents/releases/tag/1.0.0.1012

## Release entry template / 版本条目模板

When a real Release is published, add an entry in this format:

~~~text
## [X.Y.Z.BUILD] - YYYY-MM-DD

### Added / 新增
- User-visible change.

### Changed / 变更
- User-visible behavior or compatibility change.

### Fixed / 修复
- Reproducible issue fixed.

### Security / 安全
- Security-relevant change or "None".

### Compatibility / 兼容性
- Windows:
- Office:
- Word / Excel / PowerPoint:
- 32/64-bit:

### Assets / 发布资产
- OfficeAddinSetup.exe
- SHA256:
- Signature:
~~~

Do not copy internal implementation plans, customer incidents, private backend details, or legal filing materials into the public changelog.

不要把内部实施计划、客户事件、私有后端细节或申报资料写入公开更新日志。
