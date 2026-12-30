# DriveMemo - Changelog

## 0.62.1 (2026-12-30)

- Fixed: the window could turn black for a moment while dragging the split line or opening and closing the left pane (on some PCs with monitors at different scaling)
- Fixed: a window could flash in an unrelated spot when the theme changed (on some PCs with monitors at different scaling)
- Fixed: a dark band stretched along the right side of the editor while dragging the split line to the left
- In Settings → Theme, choosing 'Light themes only' or 'Dark themes only' now applies to 'Switch Theme Now' right away, before you click OK

## 0.62.0 (2026-12-29)

- Tabs: group notes as tabs above the editor and switch between them. You can keep several groups, each with its own color, and they are still there after a restart (right-click in the list → Add as Tab, or drag notes from the list to the top of the editor)
- Due dates for each to-do: on a checkbox line, type @tomorrow or @fri and press Space, or type /due. To-dos with a due date gather at the top of Today (Ctrl+Shift+T)
- Gallery (Ctrl+Shift+I): see and find the pictures from all your notes in one window. The left pane also gains notes in tabs and notes with pictures
- Text in pictures: search also finds words inside pictures, and you can right-click a picture to copy its text (Windows 10 or later)
- Saved searches appear in the left pane like folders, and clicking the search box shows recent searches right away
- Put pictures in table cells of real txt and md files too (they are kept in a folder next to the file)
- Make favorite marks from your own pictures (up to 10)
- Settings: pages regrouped with dividing lines, a search box for settings, and a button to reset only the page you are viewing
- List: drag several folders at once, copy whole folders, delete folders and notes together, and see file type labels such as TXT
- Sticky notes: match counts and preview lines in the sticky list, switch a note between floating window and sticky note in place, and menus that match the sticky color
- Faster: the list and search with many notes, switching notes and opening the trash. DriveMemo also does less while idle
- Fixed: Ctrl+Z not working after visiting another note, text typed in a duplicated note going into the original, leading spaces disappearing in table cells, always on top turning off by itself, double checkboxes when pasting a checklist, new notes changing order, and [[links]] not following when a title is changed twice in a row

## 0.61.0 (2026-12-27)

- Real tables inside notes: tables show as cells; press F5 to pick cells, then merge, split, resize, or change lines, fills, diagonals and alignment. Line breaks and pictures work inside cells too (type /table on an empty line to make one)
- Table formulas: type =A2+B2 or =SUM(A2:A5) in a cell to get the answer, and it updates when you change the numbers. Click a formula cell to see its formula above the table
- Paste tables from Excel, Google Sheets, Hangul, Word or the web with their colors, lines and merged cells. Formulas such as totals come along from Excel and Google Sheets
- Tables keep their look when you save in another format: PDF (new), HTML, Word, Excel and PowerPoint
- Locked notes: a note is saved encrypted, so opening its file shows nothing readable (right-click in the list → Lock with a password). If you forget the password, no one can open it
- Import from other apps: files exported from Evernote, Google Keep, Simplenote, Notion and Obsidian (File menu)
- Full backup and restore: notes, attachments, folders and settings in one zip file (File menu)
- Daily note (Ctrl+Alt+D), tags inside tags (#work/meeting) and custom shortcuts (Settings menu)
- Follow the original can be turned on or off for each file type. Notes made from md and txt files now follow changes to the original too, and Ctrl+Z undoes turning it on or off
- Drop files on the ring button to open them right away, and show DriveMemo in Explorer's Open with list (Settings → File types)
- List: buttons to jump to the top or bottom while scrolling, notes open in floating windows can be selected, renamed and deleted, and pinned notes stay at the top of their own folder
- Settings changed on another PC now apply right away without asking (undo from the tip), and a new program icon
- Fixed: the load-settings window that kept appearing, old PDFs still showing after the original was replaced, checkboxes that needed a second click, and Settings opening slowly the first time

## 0.60.0 (2026-12-24)

- Sticky mode: put the main window away and keep notes on the screen as sticky notes, with colors, pin, opacity, sticking to the desktop, roll-up and a ring menu at the screen edge (switch any time with the sticky note button in the top row or Win+Alt+P)
- Reminders: get reminded of a note at a set date and time, repeating if you like (right-click in the list → Reminder, or type /reminder)
- Today (Ctrl+Shift+T): today's reminders and unchecked boxes from all notes in one window, ready to check off
- Backlinks: see which notes link to this one under 'Links n' at the bottom; links follow when you rename a note, and pointing at a link previews the note
- Note graph (Ctrl+Shift+M): see linked notes as a picture and drag to link more; dropping the + button on another note adds a link too
- Printing: preview and print notes with formatting, tables and pictures (Ctrl+Alt+P); PDFs show how each page sits on the paper first
- Duplicate notes and folders (Ctrl+D), tag suggestions, drag links or text in from the web, and paste with source (Ctrl+Alt+V)
- Four more languages: Simplified Chinese, Japanese, Spanish and Russian (Settings → Language)
- Select several notes and drag them together to reorder; the list scrolls smoothly while you hold at its edge
- Smoother middle-click, list and Markdown scrolling, and pictures you aren't viewing are released from memory
- Text now fills the full window width (for a centered column, set Text width to 680 in Settings → Editor)
- The pin on floating windows cycles through normal, always on top and stuck to the desktop
- Fixed: formatting that couldn't be cleared on checkbox lines, Ctrl+wheel text size stuck between 90 and 110%, and an oversized right-click menu on pictures

## 0.58.1 (2026-12-23)

- Fixed: an extra 'conflict' note, a copy or with mixed-up text, could appear on its own while you were the only one editing (on Google Drive, when a note was saved twice within a few seconds). Text edited on another PC is still kept separately as before.

## 0.58.0 (2026-12-23)

- Left pane: all notes, notes edited today, to-dos, notes outside folders and notes with attachments gather by themselves, with favorites and folders in one place (on by default; the button left of the search box or Ctrl+Shift+E turns it on or off for all your PCs)
- Everything still works with the left pane off: a favorites row above the list, and View → Quick Lists
- Drop several folders on another folder to move just their notes and remove the dragged folders (Shift moves the folders themselves); the number beside a folder shows notes directly inside / including subfolders
- Dragging notes to another folder asks whether to move or copy them (set always move or always copy in Settings → List)
- Hold Ctrl and drag in the list to select several notes with a box
- Drop files from Explorer on a folder to put them straight into it
- When deleting a favorite note you can choose to remove it from favorites only
- Clicking a folder row only selects it; click again or use the arrow to open or close it
- Turning the pane on and off, opening folders, moving notes, and the zoom, font, line spacing and calendar popups now move smoothly
- Ctrl+Z / Ctrl+Y also undo and redo turning the left pane on or off and changing its width
- Fixed occasional stutter when scrolling the editor and the Markdown view
- Double-click the floating notes button to bring all floating windows to the front; fixed floating windows being covered by other programs after closing a prompt
- Fixed one picture sometimes not showing in the note when attaching several at once

## 0.57.1 (2026-12-23)

- Fixed a freeze after changing the data folder while the cloud was still downloading files (you now see the progress and can cancel)
- Fixed a possible 'not responding' at startup when the cloud is slow (the window opens first and your notes fill in once they are ready)

## 0.57.0 (2026-12-22)

- A refreshed main window: the menu row doubles as the title bar, toolbar buttons are icons, and text sits in a comfortable centered column (change the width in Settings)
- The note list shows preview lines, 'minutes ago', and badges for pictures, PDFs and documents (the button by the search box switches between 1 line, 2 lines and off)
- Folders can have colors and be pinned to the top, and several folders can be selected and moved, colored or pinned at once
- What you do in the list (creating, renaming and moving folders, colors, pins, marks, moving to the Trash and more) can be undone with Ctrl+Z / Ctrl+Y, and so can moving or resizing windows
- Attachments undo too: Ctrl+Z takes the picture out of the text, once more removes the attached file (to the Trash)
- New favorite marks: heart, flag, check, exclamation and question mark (right-click the mark to pick one; other PCs show them once they are on 0.57 too)
- Pictures added in File Explorer to the attachment folder of an open note appear in the note by themselves, and disappear from it when deleted there
- New animation setting: On / Follow Windows / Off (Settings → Theme)
- Clicking the main window no longer brings pop-up notes to the front (you can turn the old behavior back on)
- Ctrl+W closes a pop-up note back to the list, and minimizes the main window
- Faster: notes are saved in the background, and list scrolling, switching notes, the Settings window and restoring the app are smoother
- Safer saving: text kept on this PC while the sync folder is offline and edits from other PCs no longer overwrite each other
- The secondary backup no longer stops at an attachment folder it cannot read and finishes the rest

## 0.56.1 (2026-12-17)

- No longer reports a brief freeze right after starting Windows or waking from sleep as an error (it was waiting for Windows to get the screen ready; now only noted in the log)

## 0.56.0 (2026-12-12)

- Text color and highlight color: select text, then Format → Text Color / Highlight Color, or use the color buttons on the top bar (only the selection changes; Ctrl+Shift+C / Ctrl+Shift+H reuse the last color)
- A color picker (color wheel and hex code) and up to 10 saved colors, shared by all your PCs
- Note colors: right-click a note → Note Color (a color strip in the list); type color:red in the search box to show only those notes
- Korean initial-consonant search (ㅎㄱㄷ finds 홍길동), and English typed on the Korean layout is found too
- Saved and recent searches: earlier searches appear under the search box as you type; funnel → Save This Search (shared by all PCs)
- Paste as plain text (Ctrl+Shift+V)
- Arrange popup windows side by side (Ctrl+Alt+A or the Popup Notes menu): this monitor or all monitors, undo right away with Ctrl+Z
- Right double-click a note in the list to open it with your saved window layout; the list's right-click menu is grouped by kind
- Formatting marks (** and {red} etc.) are now hidden even on the caret line by default; hold the left Alt key to peek at them
- All right-click menus use the new look (drag the handle at the top to move one, and it remembers the spot); menu bar menus open on hover
- Safer saving: notes are written to a temporary file first and then swapped in, and settings changed on two PCs are merged key by key instead of overwritten
- 'Floating notes' are now called 'popup notes' in Korean, a shorter connection button, fixed a freeze while checking real files changed on other PCs, and many other fixes

## 0.55.0 (2026-12-10)

- / insert menu: type / at the start of a line to insert a checkbox, heading, table, date, link or template (keep typing to narrow it, / Enter repeats the last one, Esc keeps a plain /) — at first a faint hint shows on empty lines
- Command palette (Ctrl+Shift+P): find any menu or right-click command by name and run it
- Back and Forward (Alt+← →, mouse side buttons): move between the notes you just viewed, like a browser
- Outline pane (Ctrl+Shift+O): the note's # headings on the right; click one to jump there
- #tags and [[note links]]: click #word to search that tag, click [[title]] to open that note (typing [[ opens a picker)
- Search filters: folder:name · mark: · has:attach · #tag · -exclude — or pick them from the funnel button. Results found inside attached documents show where, e.g. 'PDF p. 27'
- More in Replace (Ctrl+H): whole word, regex, a preview before replacing, and common fixes (remove blank lines, join lines copied from a PDF, etc.)
- Select occurrences: Alt+J adds the next one, Ctrl+Shift+L selects all — then type to change them all at once
- Template fields: names like {customer} in a template are asked for before inserting
- Show whitespace (Ctrl+Shift+8), and export to Markdown or HTML (Save As)
- The secondary backup keeps earlier versions of each note by date, and you can restore one from the note's right-click menu (30 days)
- Changes from other PCs are read in the background, so large incoming notes no longer freeze the window, and titles, folders and marks changed on two PCs at once are merged
- Right-click a picture or GIF → Copy Image, monitor info in error reports, smoother text in search boxes, and many other fixes

## 0.54.1 (2026-12-04)

- Fixed a long freeze when opening the font list in Settings on PCs with many fonts

## 0.54.0 (2026-12-02)

- Besides Google Drive, you can now sync through OneDrive, Dropbox, iCloud, Synology, MEGA or Naver MYBOX folders
- On first run you choose the main sync folder and the secondary backup separately (also in Change Data Folder)
- The secondary backup folder is now set per PC (the same NAS can have a different path on each PC)
- The connection status at the right of the menu bar is more accurate — it also shows when the cloud app isn't running or the backup is failing
- You can change the data folder right from the Sync Status window
- Animated GIFs now play inside the editor and in the image viewer
- Attaching a picture shows it in the note right away, and deleting the attachment removes it too (can be turned off in Settings)
- The editor's right-click menu no longer flashes
- Matching bracket highlights now fit the character size
- Fixed freezes when opening notes with many pictures and when following source files
- Fixed an error when typing special characters on an [Attachment] line
- Fixed the status bar font button text touching its border on monitors with a different scale (e.g. 150%)
- Notes and backups from the previous data folder no longer get mixed in when you change the data folder

## 0.53.0 (2026-12-01)

- Much easier editing: fold under # headings (▾, Ctrl+Shift+[), line numbers, word wrap off, focus mode (F11), go to line (Ctrl+G), word count (Ctrl+Shift+G)
- Column block selection: Alt+drag, or F4 like Hangul (F4 twice locks it until Esc, Ctrl+Alt+drag adds more boxes) — typing or deleting goes into every line
- Smart brackets and quotes: typing ( gives (), the closer is stepped over, an empty pair goes with one Backspace, and Enter at the end of an unclosed line closes it
- Matching brackets are highlighted (Delete before one removes the pair, right-click → Remove Brackets), and so is the same word (F3 / Shift+F3 for next / previous)
- Wrap the selection (type * ( [ with text selected), insert links (Ctrl+K, or paste an address over selected text), change case (Ctrl+Shift+U), jump by paragraph (Ctrl+↑↓)
- > quotes show a side bar and --- a divider line · Character map (Ctrl+F10, a symbol table like Hangul + the emoji panel)
- Auto-capitalize English sentences · fixing words typed in the wrong Korean/English mode now also works mid-word, over a selection and in column blocks (with a button to convert undone words again)
- Attached pictures show right under their line in the editor · the image viewer zooms and pans smoothly on the graphics card (up to 120Hz monitors)
- Checklists: checking a header checks the items under it · checked items move to the bottom (setting; unchecking puts them back) · tip bubbles for list tricks
- Note list: click the 📌 to pin or unpin, and hover the icons before a title for a short hint · double-click the character count in the status bar for word count
- The editing settings are split into five pages: Editor, Formatting, Typing, Lists & Checkboxes, Selection Buttons
- Fixes: search inside a PDF in a floating window, a freeze after Ctrl+Z, the error report window cut off on monitors with a different scale, tip bubbles flickering, and notes with many pictures stuttering

## 0.52.1 (2026-11-30)

- Formatting fixes: italic now works on highlighted or struck-through text, and stacked formats no longer get their marks tangled
- Clear Formatting removes all stacked formats in one go
- Pressing the same format button (B and so on) again removes it, even across several lines or mixed with other formats (it used to add the marks again)
- Applying a format, heading, checkbox, bullet or text size to part of several lines keeps exactly that selection (it used to select whole lines)
- Bold and italic now apply properly even when the selection starts in the middle of a word or next to a symbol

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

