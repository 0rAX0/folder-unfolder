# Folder / Unfolder

![Folder / Unfolder banner](screenshots/banner.png)

Two commands for the Windows 11 right-click menu in File Explorer and on the
desktop. You don't need to click "Show more options".

## Demo

![Creating a folder from a selection and unpacking it](screenshots/demo.gif)

## Install
The mod is [waiting for review](https://github.com/ramensoftware/windhawk-mods/pull/8947) in the Windhawk catalog. Until then, choose **Create a new mod** in Windhawk, paste in [folder-unfolder.wh.cpp](folder-unfolder.wh.cpp) and compile.

## Create folder with selection
Select files or folders, right-click, and choose the command. They move into
a new folder next to them, and the folder is ready to rename.

The folder is named after what your items have in common:
- `IMG_0412.jpg` and `IMG_0413.jpg` give **IMG**
- `Trip 2024 - 01` and `Trip 2024 - 02` give **Trip 2024**
- `report.docx` and `report.pdf` give **report**
- A single file gives a folder with its name
- Nothing in common? You get the default name from the settings

## Unpack folder
Select one or more folders, right-click, and choose the command. Everything
inside moves up to the parent folder, the empty folder is removed, and the
unpacked items are selected.

## Shortcuts
**Ctrl+G** creates the folder and **Ctrl+Shift+G** unpacks, whenever the file
list has the focus. You can change both in the settings, or leave one blank to
turn it off. Write them like `Ctrl+Alt+K` or `Shift+F2`: any mix of Ctrl,
Shift and Alt, then a letter, a number or an F key.

## How it differs from Files 2 Folders
Files 2 Folders moves a selection into a new folder from the classic "Show
more options" menu. This mod puts the commands in the Windows 11 menu itself,
names the folder after what the items have in common, works from shortcuts
while the file list has the focus, and adds **Unpack folder**, the reverse
action, which no other mod offers.

## Good to know
- Both commands use Explorer's own file operation, so you get the usual
  progress and conflict prompts. **Ctrl+Z** undoes the move, and pressing it
  again removes the new folder.
- They show up in the new menu only, not in "Show more options".
- They appear when everything selected is in one regular folder. Search
  results, Home and Recent don't count.
- With tabs, they act on the tab you right-clicked in.

## Safety
- Unpack leaves shortcuts, junctions and symbolic links alone.
- Unpack refuses system folders (Windows, Program Files, ProgramData), your
  user profile and its standard folders (Desktop, Documents, Downloads...).
- Unpack asks before moving more than 300 items.
- A folder is removed only if it is empty afterwards. Anything that can't be
  moved (in use, no access) stays, and so does its folder. The folder
  settings files desktop.ini and Thumbs.db are deleted, not moved.
