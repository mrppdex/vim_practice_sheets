# Chapter 08: Splitting windows — Practice Worksheet

## Introduction
This worksheet provides practical exercises to master window management in Vim, as covered in Chapter 08 of the Vim manual. You will practice creating horizontal and vertical splits, resizing windows, moving between them, rearranging their layout, working with multiple files simultaneously, diffing changes, and organizing your workspace using tab pages.

## Quick Reference
- **Splits:** `:split` (horizontal), `:vsplit` (vertical), `:new`, `:vnew`
- **Navigation:** `CTRL-W w` (next window), `CTRL-W h/j/k/l` (left/down/up/right)
- **Resizing:** `CTRL-W +` (increase height), `CTRL-W -` (decrease height), `CTRL-W _` (maximize height)
- **Moving Windows:** `CTRL-W H/J/K/L` (move window far left/bottom/top/right)
- **Closing:** `:close`, `:only`, `:qall`, `:wqall`
- **Diff Mode:** `]c` (next change), `[c` (previous change), `dp` (diff put), `do` (diff obtain)
- **Tabs:** `:tabedit file`, `gt` (next tab), `:tabonly`

## Exercises

### Exercise 1: Basic Split
- **Concept:** Split window horizontally.
- **Task:** Split the current window horizontally into two windows.
- **Solution:** 
  ```
  :split<CR>
  ```

### Exercise 2: Navigate Windows
- **Concept:** Switch focus between windows.
- **Task:** Move the cursor focus to the next window.
- **Solution:** 
  ```
  CTRL-W w
  ```

### Exercise 3: Close Window
- **Concept:** Safely close the current window.
- **Task:** Close the current split window without accidentally exiting Vim if it is the last window open.
- **Solution:** 
  ```
  :close<CR>
  ```

### Exercise 4: Close All Other Windows
- **Concept:** Maximize current window by closing others.
- **Task:** Keep the current window open and close all other open windows.
- **Solution:** 
  ```
  :only<CR>
  ```

### Exercise 5: Split on a Specific File
- **Concept:** Open a file in a new split window.
- **Task:** Split the window horizontally and open a file named `two.c`.
- **Solution:** 
  ```
  :split two.c<CR>
  ```

### Exercise 6: Split on a New Empty File
- **Concept:** Create a new blank file in a horizontal split.
- **Task:** Open a new, empty file in a horizontally split window.
- **Solution:** 
  ```
  :new<CR>
  ```

### Exercise 7: Split with Specific Height
- **Concept:** Splitting with a predetermined window height.
- **Task:** Split the window horizontally with a height of exactly 3 lines, opening the file `alpha.c`.
- **Solution:** 
  ```
  :3split alpha.c<CR>
  ```

### Exercise 8: Increase Window Height
- **Concept:** Increasing the size of the current window.
- **Task:** Increase the height of the current window by one line.
- **Solution:** 
  ```
  CTRL-W +
  ```

### Exercise 9: Decrease Window Height
- **Concept:** Decreasing the size of the current window.
- **Task:** Decrease the height of the current window by one line.
- **Solution:** 
  ```
  CTRL-W -
  ```

### Exercise 10: Increase Window Height by Count
- **Concept:** Resize window by multiple lines at once.
- **Task:** Increase the window height by exactly 4 lines.
- **Solution:** 
  ```
  4 CTRL-W +
  ```

### Exercise 11: Set Exact Window Height
- **Concept:** Setting window height to a specific number.
- **Task:** Set the current window's height to exactly 10 lines.
- **Solution:** 
  ```
  10 CTRL-W _
  ```

### Exercise 12: Maximize Window Height
- **Concept:** Making a window as tall as possible.
- **Task:** Maximize the current window's height.
- **Solution:** 
  ```
  CTRL-W _
  ```

### Exercise 13: Vertical Split
- **Concept:** Split window vertically.
- **Task:** Split the current window vertically.
- **Solution:** 
  ```
  :vsplit<CR>
  ```

### Exercise 14: Vertical Split on a File
- **Concept:** Open a specific file in a vertical split.
- **Task:** Open the file `two.c` in a vertically split window.
- **Solution:** 
  ```
  :vsplit two.c<CR>
  ```

### Exercise 15: Vertical Split on New File
- **Concept:** Open a new empty file in a vertical split.
- **Task:** Create a new empty vertically split window.
- **Solution:** 
  ```
  :vnew<CR>
  ```

### Exercise 16: Move Cursor Left
- **Concept:** Directional window navigation.
- **Task:** Move the cursor to the window to the left.
- **Solution:** 
  ```
  CTRL-W h
  ```

### Exercise 17: Move Cursor Right
- **Concept:** Directional window navigation.
- **Task:** Move the cursor to the window to the right.
- **Solution:** 
  ```
  CTRL-W l
  ```

### Exercise 18: Move Cursor Up
- **Concept:** Directional window navigation.
- **Task:** Move the cursor to the window above.
- **Solution:** 
  ```
  CTRL-W k
  ```

### Exercise 19: Move Cursor Down
- **Concept:** Directional window navigation.
- **Task:** Move the cursor to the window below.
- **Solution:** 
  ```
  CTRL-W j
  ```

### Exercise 20: Move Cursor to Top Window
- **Concept:** Direct navigation to window boundaries.
- **Task:** Move the cursor directly to the top-most window.
- **Solution:** 
  ```
  CTRL-W t
  ```

### Exercise 21: Move Cursor to Bottom Window
- **Concept:** Direct navigation to window boundaries.
- **Task:** Move the cursor directly to the bottom-most window.
- **Solution:** 
  ```
  CTRL-W b
  ```

### Exercise 22: Move Window to Top
- **Concept:** Rearranging window layout.
- **Task:** Move the current window to occupy the very top of the Vim screen, taking full width.
- **Solution:** 
  ```
  CTRL-W K
  ```

### Exercise 23: Move Window to Bottom
- **Concept:** Rearranging window layout.
- **Task:** Move the current window to occupy the very bottom of the Vim screen, taking full width.
- **Solution:** 
  ```
  CTRL-W J
  ```

### Exercise 24: Move Window to Far Left
- **Concept:** Rearranging window layout vertically.
- **Task:** Move the current window to the far left of the Vim screen, taking full height.
- **Solution:** 
  ```
  CTRL-W H
  ```

### Exercise 25: Move Window to Far Right
- **Concept:** Rearranging window layout vertically.
- **Task:** Move the current window to the far right of the Vim screen, taking full height.
- **Solution:** 
  ```
  CTRL-W L
  ```

### Exercise 26: Quit All Windows
- **Concept:** Quitting Vim from a multi-window setup.
- **Task:** Attempt to quit all windows at once (Vim will stop if changes are unsaved).
- **Solution:** 
  ```
  :qall<CR>
  ```

### Exercise 27: Write All Windows
- **Concept:** Saving multiple files simultaneously.
- **Task:** Save changes in all modified windows simultaneously.
- **Solution:** 
  ```
  :wall<CR>
  ```

### Exercise 28: Write and Quit All
- **Concept:** Saving and quitting completely.
- **Task:** Save all modified windows and quit Vim entirely.
- **Solution:** 
  ```
  :wqall<CR>
  ```

### Exercise 29: Force Quit All
- **Concept:** Exiting without saving changes across all windows.
- **Task:** Quit all open windows immediately, discarding any unsaved changes.
- **Solution:** 
  ```
  :qall!<CR>
  ```

### Exercise 30: Start Vim with Horizontal Splits
- **Concept:** Shell command for opening multiple files.
- **Task:** From your terminal/shell, launch Vim opening `one.txt` and `two.txt` in horizontal splits.
- **Solution:** 
  ```
  vim -o one.txt two.txt
  ```

### Exercise 31: Start Vim with Vertical Splits
- **Concept:** Shell command for opening multiple files vertically.
- **Task:** From your terminal/shell, launch Vim opening `one.txt` and `two.txt` in vertical splits.
- **Solution:** 
  ```
  vim -O one.txt two.txt
  ```

### Exercise 32: Open Windows for All Argument Files
- **Concept:** Loading all files in the argument list into windows.
- **Task:** Assuming Vim is open with multiple files in the argument list, open a horizontal split for each file automatically.
- **Solution:** 
  ```
  :all<CR>
  ```

### Exercise 33: Vertical Diff Mode
- **Concept:** Comparing files in Vim.
- **Task:** Vertically split the current window and start diff mode against the file `main.c~`.
- **Solution:** 
  ```
  :vertical diffsplit main.c~<CR>
  ```

### Exercise 34: Jump to Next Diff Change
- **Concept:** Navigating diff changes.
- **Task:** While in diff mode, jump the cursor forward to the next change.
- **Solution:** 
  ```
  ]c
  ```

### Exercise 35: Jump to Previous Diff Change
- **Concept:** Navigating diff changes.
- **Task:** While in diff mode, jump the cursor backward to the previous change.
- **Solution:** 
  ```
  [c
  ```

### Exercise 36: Apply Difference (Diff Put)
- **Concept:** Resolving differences by pushing text.
- **Task:** Move the highlighted differing text from the current window over to the other window.
- **Solution:** 
  ```
  dp
  ```

### Exercise 37: Retrieve Difference (Diff Obtain)
- **Concept:** Resolving differences by pulling text.
- **Task:** Overwrite the differing text in the current window with the text from the other window.
- **Solution:** 
  ```
  do
  ```

### Exercise 38: Update Diff Highlighting
- **Concept:** Refreshing diff view.
- **Task:** Force Vim to update the diff highlighting after you have made manual text edits.
- **Solution:** 
  ```
  :diffupdate<CR>
  ```

### Exercise 39: Split and Edit Alternate File
- **Concept:** Quick editing of alternate file in a new window.
- **Task:** Split the window and edit the alternate file (the previously edited file).
- **Solution:** 
  ```
  CTRL-W CTRL-^
  ```

### Exercise 40: Edit in a New Tab Page
- **Concept:** Tab page creation.
- **Task:** Open the file `thatfile` in a brand new tab page.
- **Solution:** 
  ```
  :tabedit thatfile<CR>
  ```

### Exercise 41: Navigate to Next Tab Page
- **Concept:** Tab page navigation.
- **Task:** Switch focus to the next tab page.
- **Solution:** 
  ```
  gt
  ```

### Exercise 42: Duplicate Window into New Tab
- **Concept:** Duplicating buffers in tabs.
- **Task:** Create a new tab page editing the exact same buffer as the current window.
- **Solution:** 
  ```
  :tab split<CR>
  ```

### Exercise 43: Open Help in New Tab
- **Concept:** Prefixing commands to execute in tabs.
- **Task:** Open the help page for `gt` but ensure it opens in a new tab page instead of a split window.
- **Solution:** 
  ```
  :tab help gt<CR>
  ```

### Exercise 44: Close All Other Tabs
- **Concept:** Managing tab clutter.
- **Task:** Close all tab pages except the current one.
- **Solution:** 
  ```
  :tabonly<CR>
  ```

### Exercise 45: Modifier for Window Placement
- **Concept:** Customizing split placement.
- **Task:** Execute a basic `:split` command, but force the new window to appear at the very bottom of the entire Vim application window.
- **Solution:** 
  ```
  :botright split<CR>
  ```
