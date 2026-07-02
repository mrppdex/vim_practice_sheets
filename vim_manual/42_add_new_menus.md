# Chapter 42: Add new menus — Practice Worksheet

## Introduction
Vim is highly flexible, allowing you to define your own menu entries to make certain commands easily accessible in the GUI. You can create custom menus, submenus, add keyboard accelerators, control their order using priority numbers, and configure toolbars and popup menus. While intended primarily for mouse users, understanding how menus work gives you deeper control over your Vim GUI environment.

## Quick Reference
- **Menu commands by mode**: `:menu` (Normal/Visual/OP), `:nmenu` (Normal), `:vmenu` (Visual), `:omenu` (Operator-pending), `:menu!` (Insert/Cmd-line), `:imenu` (Insert), `:cmenu` (Cmd-line), `:amenu` (All).
- **Non-recursive menus**: Prefix with `nore` (e.g., `:noremenu`, `:nnoremenu`, `:anoremenu`).
- **Silent menus**: Use `<silent>` right after the command to suppress output (e.g., `:amenu <silent>`).
- **Menu Hierarchy**: Use a dot `.` to separate levels (e.g., `File.Save`).
- **Accelerators**: Precede a character with `&` (e.g., `&File.&Save`).
- **Priorities**: Prefix the menu name with numbers like `10.340` (e.g., `:menu 10.340 File.Save`).
- **Special Characters**: Escape spaces `\ ` and dots `\.`, use `<Tab>` to right-align hint text.
- **Separators**: Use a name starting and ending with `-` (e.g., `-sep1-`).
- **Listing Menus**: Use the menu command without arguments (e.g., `:amenu`, `:imenu File`).
- **Deleting Menus**: Replace `menu` with `unmenu` (e.g., `:aunmenu File.Save`).
- **GUI Options (`'guioptions'`)**:
  - `m`: Show menubar
  - `M`: Don't load default menus
  - `g`: Grey out inactive items (remove to hide them)
  - `t`: Enable tearoff menus
- **ToolBar**: Prefix menu names with `ToolBar.`. Add tooltips with `:tmenu` and remove with `:tunmenu`.
- **PopUp**: Prefix menu names with `PopUp.`. Controlled by `'mousemodel'` (`popup` or `popup_setpos`).
- **Interactive Prompts**: Use `:browse` for a file picker and `:confirm` for dialogs.

## Exercises

### Exercise 1: Basic Menu Creation
**Concept:** Using `:menu`
**Task:** Create a menu item `Code.Format` that executes `gg=G`.
**Solution:**
```vim
:menu Code.Format gg=G<CR>
```

### Exercise 2: Multi-Level Menus
**Concept:** Submenus using dot separator
**Task:** Create a menu item `Code.Settings.Format` that executes `gg=G`.
**Solution:**
```vim
:menu Code.Settings.Format gg=G<CR>
```

### Exercise 3: Menu Accelerators
**Concept:** Using `&` for keyboard accelerators
**Task:** Create a menu item `Project.Build` with `P` as the accelerator for Project and `B` for Build. It should execute `:make`.
**Solution:**
```vim
:menu &Project.&Build :make<CR>
```

### Exercise 4: Menu Priorities - Top Level
**Concept:** Using priority numbers to position menus
**Task:** Create a menu item `Custom.Run` with a top-level priority of `80` so it appears between Window (70) and Help (9999). It should execute `:!run`.
**Solution:**
```vim
:menu 80 Custom.Run :!run<CR>
```

### Exercise 5: Menu Priorities - Submenus
**Concept:** Using dot-separated priority numbers for submenus
**Task:** Create an item `Custom.Run` with top priority `80` and submenu priority `100`. It should execute `:!run`.
**Solution:**
```vim
:menu 80.100 Custom.Run :!run<CR>
```

### Exercise 6: Spaces in Menu Names
**Concept:** Escaping spaces with `\`
**Task:** Create a menu item under `Code` named `Format File` that executes `gg=G`.
**Solution:**
```vim
:menu Code.Format\ File gg=G<CR>
```

### Exercise 7: Dots in Menu Names
**Concept:** Escaping dots with `\`
**Task:** Create a menu item `File.source\.vimrc` that sources your `.vimrc`.
**Solution:**
```vim
:menu File.source\.vimrc :source ~/.vimrc<CR>
```

### Exercise 8: Adding Menu Hints
**Concept:** Using `<Tab>` to separate menu name from hint
**Task:** Create a menu item `File.Save` with accelerator `S` under `File` (`F`), and show the hint `:w`. It should execute `:w`.
**Solution:**
```vim
:menu &File.&Save<Tab>:w :w<CR>
```

### Exercise 9: Menu Separators
**Concept:** Using `-name-` for separator items
**Task:** Add a separator named `-sep1-` under the `File` menu with priority `10.355`.
**Solution:**
```vim
:menu 10.355 File.-sep1- :
```

### Exercise 10: Normal Mode Menus
**Concept:** `:nmenu` for Normal mode only
**Task:** Create a Normal mode menu item `Search.Next` that executes `n`.
**Solution:**
```vim
:nmenu Search.Next n
```

### Exercise 11: Visual Mode Menus
**Concept:** `:vmenu` for Visual mode only
**Task:** Create a Visual mode menu item `Text.Yank` that executes `y`.
**Solution:**
```vim
:vmenu Text.Yank y
```

### Exercise 12: Insert Mode Menus
**Concept:** `:imenu` for Insert mode only
**Task:** Create an Insert mode menu item `Insert.Date` that types out `2026-07-02`.
**Solution:**
```vim
:imenu Insert.Date 2026-07-02
```

### Exercise 13: Operator-pending Mode Menus
**Concept:** `:omenu`
**Task:** Create an Operator-pending menu item `Motion.NextWord` that executes `w`.
**Solution:**
```vim
:omenu Motion.NextWord w
```

### Exercise 14: Command-line Mode Menus
**Concept:** `:cmenu`
**Task:** Create a Command-line mode menu item `Cmd.Help` that types `help `.
**Solution:**
```vim
:cmenu Cmd.Help help<Space>
```

### Exercise 15: All Modes Menus
**Concept:** `:amenu` for all modes
**Task:** Create an all-modes menu item `Edit.Save` that executes `:w`.
**Solution:**
```vim
:amenu Edit.Save :w<CR>
```

### Exercise 16: Non-Recursive Menus
**Concept:** `:anoremenu` for preventing nested mappings
**Task:** Create a non-recursive all-modes menu `Custom.Make` that executes `:make`.
**Solution:**
```vim
:anoremenu Custom.Make :make<CR>
```

### Exercise 17: Non-Recursive Normal Menu
**Concept:** `:nnoremenu`
**Task:** Create a non-recursive Normal mode menu `Custom.Make` that executes `:make`.
**Solution:**
```vim
:nnoremenu Custom.Make :make<CR>
```

### Exercise 18: Silent Menus
**Concept:** `<silent>` to prevent echoing commands
**Task:** Create a silent all-modes menu `File.Save` that executes `:w`.
**Solution:**
```vim
:amenu <silent> File.Save :w<CR>
```

### Exercise 19: Silent Non-Recursive Menus
**Concept:** Combining `<silent>` with `:nnoremenu`
**Task:** Create a silent non-recursive Normal mode menu `Tool.Build` that executes `:make`.
**Solution:**
```vim
:nnoremenu <silent> Tool.Build :make<CR>
```

### Exercise 20: Function Calls in Menus
**Concept:** Calling a function from a menu
**Task:** Create an all-modes menu `Tools.NextFile` that calls the script-local function `NextFile()`.
**Solution:**
```vim
:amenu Tools.NextFile :call <SID>NextFile()<CR>
```

### Exercise 21: Listing All Menus
**Concept:** `:amenu` with no arguments
**Task:** List all currently defined menus.
**Solution:**
```vim
:amenu<CR>
```

### Exercise 22: Listing Specific Menus
**Concept:** `:amenu {menu}` to list specific menus
**Task:** List all menu items under the `File` menu.
**Solution:**
```vim
:amenu File<CR>
```

### Exercise 23: Listing Mode-Specific Menus
**Concept:** Using specific mode commands to list
**Task:** List all Insert mode menu items under the `Edit` menu.
**Solution:**
```vim
:imenu Edit<CR>
```

### Exercise 24: Deleting a Menu Item
**Concept:** `:aunmenu`
**Task:** Delete the `File.Save` menu item for All modes.
**Solution:**
```vim
:aunmenu File.Save<CR>
```

### Exercise 25: Deleting an Insert Mode Menu Item
**Concept:** `:iunmenu`
**Task:** Delete the `Insert.Date` menu item for Insert mode.
**Solution:**
```vim
:iunmenu Insert.Date<CR>
```

### Exercise 26: Deleting an Entire Menu
**Concept:** Deleting a top-level menu
**Task:** Delete the entire `Custom` menu for all modes.
**Solution:**
```vim
:aunmenu Custom<CR>
```

### Exercise 27: GUI Options - Hide Menubar
**Concept:** Removing 'm' from `guioptions`
**Task:** Hide the GUI menubar.
**Solution:**
```vim
:set guioptions-=m<CR>
```

### Exercise 28: GUI Options - Disable Tearoff
**Concept:** Removing 't' from `guioptions`
**Task:** Disable tearoff menus.
**Solution:**
```vim
:set guioptions-=t<CR>
```

### Exercise 29: GUI Options - Prevent Default Menus
**Concept:** Adding 'M' to `guioptions`
**Task:** Prevent default menus from being loaded when Vim starts.
**Solution:**
```vim
:set guioptions+=M<CR>
```

### Exercise 30: GUI Options - Remove Inactive Menus
**Concept:** Removing 'g' from `guioptions`
**Task:** Configure the GUI to completely remove inactive menu items instead of making them grey.
**Solution:**
```vim
:set guioptions-=g<CR>
```

### Exercise 31: Menus with Browse
**Concept:** Using `:browse` in a menu command
**Task:** Create an all-modes menu `File.Open` that opens a file browser to edit a file.
**Solution:**
```vim
:amenu File.Open :browse edit<CR>
```

### Exercise 32: Menus with Confirm
**Concept:** Using `:confirm` in a menu command
**Task:** Create an all-modes menu `File.Quit` that asks for confirmation if there are unsaved changes before quitting.
**Solution:**
```vim
:amenu File.Quit :confirm quit<CR>
```

### Exercise 33: Menus with Browse and Confirm
**Concept:** Combining `:browse` and `:confirm`
**Task:** Create an all-modes menu `File.Open` that browses for a file and asks for confirmation to discard unsaved changes in the current buffer.
**Solution:**
```vim
:amenu File.Open :browse confirm edit<CR>
```

### Exercise 34: Adding a Toolbar Item
**Concept:** `ToolBar.` prefix
**Task:** Create a toolbar item `ToolBar.Compile` that runs `:make` in all modes.
**Solution:**
```vim
:amenu ToolBar.Compile :make<CR>
```

### Exercise 35: Adding a Toolbar Tooltip
**Concept:** `:tmenu`
**Task:** Add a tooltip "Run make" to the `ToolBar.Compile` item.
**Solution:**
```vim
:tmenu ToolBar.Compile Run make<CR>
```

### Exercise 36: Removing a Toolbar Tooltip
**Concept:** `:tunmenu`
**Task:** Remove the tooltip from the `ToolBar.Compile` item.
**Solution:**
```vim
:tunmenu ToolBar.Compile<CR>
```

### Exercise 37: Setting Popup Mouse Model
**Concept:** `mousemodel=popup_setpos`
**Task:** Configure the right mouse button to open a popup menu and move the cursor to the mouse pointer position.
**Solution:**
```vim
:set mousemodel=popup_setpos<CR>
```

### Exercise 38: Menu Translation
**Concept:** `:menutrans`
**Task:** Translate the menu item `File` to `Fichier`.
**Solution:**
```vim
:menutrans File Fichier<CR>
```
