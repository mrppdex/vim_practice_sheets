# Chapter 09: Using the GUI — Practice Worksheet

## Introduction
This worksheet provides practical exercises to master the Graphical User Interface (GUI) features of Vim (gVim). You will practice starting gVim, navigating its interface elements, customizing the toolbar and scrollbars, controlling mouse behavior, managing the clipboard, and utilizing Select mode.

## Quick Reference
- **Start gVim:** `gvim file.txt` or `vim -g file.txt`
- **Window Title Symbols:** `-` (cannot modify), `+` (changes), `=` (read-only), `=+` (read-only with changes)
- **Toggle Toolbar:** `:set guioptions-=T` (hide), `:set guioptions+=T` (show)
- **Toggle Left Scrollbar:** `:set guioptions+=l` (show)
- **Mouse Behaviors:** `:behave xterm`, `:behave mswin`
- **Current Selection (X11):** `"*y`, `"*P`
- **Real Clipboard:** `"+y`, `"+P`
- **Select Mode Enable:** `:set selectmode+=mouse`

## Exercises

### 1. Launching gVim Directly
**Concept:** Starting gVim from the terminal.
**Task:** Open a file named `document.txt` using the standard gVim command.
**Solution:**
```bash
gvim document.txt
```

### 2. Launching gVim via Vim Flag
**Concept:** Starting gVim using the `vim` command with a flag.
**Task:** Open a file named `notes.md` in GUI mode using the `vim` command.
**Solution:**
```bash
vim -g notes.md
```

### 3. Interpreting Window Title - Unmodified
**Concept:** Understanding window title symbols.
**Task:** You see `file.txt (~/dir) - VIM` in the title bar. What does this mean?
**Solution:**
```text
The file is an ordinary, unchanged file.
```

### 4. Interpreting Window Title - Modified
**Concept:** Window title indicating changes.
**Task:** How does gVim indicate that the current file has unsaved changes in the window title?
**Solution:**
```text
It displays a '+' symbol next to the file name.
```

### 5. Interpreting Window Title - Read-Only
**Concept:** Window title indicating read-only status.
**Task:** You open a file and see `=` in the title. What does it signify?
**Solution:**
```text
The file is read-only.
```

### 6. Interpreting Window Title - Cannot Modify
**Concept:** Window title indicating unmodifiable files like help files.
**Task:** You are reading a help file and notice a symbol in the title. Which symbol represents a file that cannot be modified?
**Solution:**
```text
The '-' symbol.
```

### 7. Tearing Off Menus
**Concept:** Creating floating menu windows.
**Task:** You want the 'Edit' menu to stay open as a separate window. How do you tear it off?
**Solution:**
```text
Click the top item of the menu that looks like a dashed line.
```

### 8. Hiding the Toolbar via Menu
**Concept:** Toggling toolbar visibility using the menu.
**Task:** Use the menu system to hide the toolbar.
**Solution:**
```text
Navigate to Edit -> Global Settings -> Toggle Toolbar.
```

### 9. Hiding the Toolbar via Command
**Concept:** Removing the toolbar using `guioptions`.
**Task:** Execute a command to remove the toolbar ('T' flag) from the GUI.
**Solution:**
```vim
:set guioptions-=T<Enter>
```

### 10. Showing the Toolbar via Command
**Concept:** Adding the toolbar using `guioptions`.
**Task:** Execute a command to show the toolbar ('T' flag) in the GUI.
**Solution:**
```vim
:set guioptions+=T<Enter>
```

### 11. Adding a Left Scrollbar
**Concept:** Adding scrollbars via `guioptions`.
**Task:** Add a vertical scrollbar to the left side of the window.
**Solution:**
```vim
:set guioptions+=l<Enter>
```

### 12. Removing a Left Scrollbar
**Concept:** Removing scrollbars via `guioptions`.
**Task:** Remove the vertical scrollbar from the left side of the window.
**Solution:**
```vim
:set guioptions-=l<Enter>
```

### 13. Toggling Bottom Scrollbar
**Concept:** Enabling the horizontal scrollbar.
**Task:** Use the menu to make the bottom scrollbar appear.
**Solution:**
```text
Navigate to Edit -> Global Settings -> Toggle Bottom Scrollbar.
```

### 14. Setting XTERM Mouse Behavior
**Concept:** Configuring mouse standards.
**Task:** Set Vim to use the X Window system mouse behavior.
**Solution:**
```vim
:behave xterm<Enter>
```

### 15. Setting MSWIN Mouse Behavior
**Concept:** Configuring mouse standards.
**Task:** Set Vim to use the Microsoft Windows mouse behavior.
**Solution:**
```vim
:behave mswin<Enter>
```

### 16. XTERM Mouse: Visual Selection
**Concept:** Selecting text with an XTERM mouse.
**Task:** In `xterm` mouse behavior, select a block of text.
**Solution:**
```text
Left mouse drag over the text.
```

### 17. XTERM Mouse: Extending Selection
**Concept:** Modifying selection with an XTERM mouse.
**Task:** In `xterm` mouse behavior, extend your current visual selection to the mouse pointer.
**Solution:**
```text
Right mouse click.
```

### 18. MSWIN Mouse: Extending Selection
**Concept:** Modifying selection with an MSWIN mouse.
**Task:** In `mswin` mouse behavior, extend your current selection to the mouse pointer.
**Solution:**
```text
Left mouse click with Shift pressed.
```

### 19. MSWIN Mouse: Context Menu
**Concept:** Accessing popup menus with an MSWIN mouse.
**Task:** In `mswin` mouse behavior, display the pop-up menu.
**Solution:**
```text
Right mouse click.
```

### 20. Hiding Mouse While Typing
**Concept:** Tuning mouse options.
**Task:** Which option would you set to hide the mouse cursor while you are typing?
**Solution:**
```vim
:set mousehide<Enter>
```

### 21. Adjusting Double-Click Time
**Concept:** Tuning mouse options.
**Task:** Which option controls the time allowed between clicks to register as a double-click?
**Solution:**
```text
'mousetime'
```

### 22. Pasting Current Selection (Mouse)
**Concept:** Using the X11 current selection with the mouse.
**Task:** Paste the currently highlighted text (current selection) using the mouse.
**Solution:**
```text
Middle mouse click.
```

### 23. Copying to Real Clipboard (Menu)
**Concept:** Using the real clipboard via the GUI.
**Task:** Copy selected text to the real clipboard using the menu.
**Solution:**
```text
Navigate to Edit -> Copy.
```

### 24. Pasting from Real Clipboard (Menu)
**Concept:** Using the real clipboard via the GUI.
**Task:** Paste text from the real clipboard using the menu.
**Solution:**
```text
Navigate to Edit -> Paste.
```

### 25. Pasting Current Selection (Keyboard)
**Concept:** Accessing the current selection register `*`.
**Task:** Insert the contents of the current selection before the cursor using the keyboard.
**Solution:**
```vim
"*P
```

### 26. Pasting Current Selection After Cursor
**Concept:** Accessing the current selection register `*`.
**Task:** Insert the contents of the current selection after the cursor using the keyboard.
**Solution:**
```vim
"*p
```

### 27. Yanking to Real Clipboard
**Concept:** Accessing the real clipboard register `+`.
**Task:** Copy text from the cursor position to the end of the line to the real clipboard.
**Solution:**
```vim
"+y$
```

### 28. Pasting from Real Clipboard (Keyboard)
**Concept:** Accessing the real clipboard register `+`.
**Task:** Insert the contents of the real clipboard before the cursor using the keyboard.
**Solution:**
```vim
"+P
```

### 29. Enabling Select Mode via Mouse
**Concept:** Configuring Select mode triggers.
**Task:** Set Vim to start Select mode when text is selected with the mouse.
**Solution:**
```vim
:set selectmode+=mouse<Enter>
```

### 30. Replacing Text in Select Mode
**Concept:** Using Select mode.
**Task:** While in Select mode with a word highlighted, replace the entire word with the letter 'a'.
**Solution:**
```text
a
```
(Type the letter 'a'. The selected text is deleted, replaced by 'a', and Vim enters Insert mode.)

### 31. Navigating in Select Mode
**Concept:** Moving the cursor in Select mode without deleting text.
**Task:** While in Select mode, extend the selection one character to the left using the keyboard.
**Solution:**
```text
<S-Left>
```
(Hold Shift and press the Left arrow key)

### 32. Select Mode Option
**Concept:** Tuning Select mode.
**Task:** Which option is used to tune whether the mouse or keyboard starts Visual or Select mode?
**Solution:**
```text
'selectmode'
```
