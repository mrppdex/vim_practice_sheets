# Chapter 22: Finding the file to edit — Practice Worksheet

## Introduction
Vim offers several ways to find and navigate to the files you want to edit. You can browse the directory tree using the built-in file explorer (netrw), change the current working directory, easily jump to files referenced in the current text, and manage multiple open files using the buffer list. This worksheet will guide you through mastering these file discovery and navigation techniques.

## Quick Reference
- **File Browser**: `:edit .`, `:Explore`, `<Enter>` (open), `-` (up dir), `o` (horiz split), `v` (vert split), `p` (preview), `P` (prev window), `t` (new tab), `i` (list style), `s` (sort), `r` (reverse sort), `c` (make current dir), `R` (rename), `D` (delete), `d` (new dir), `mb` (make bookmark), `gb` (go to bookmark).
- **Current Directory**: `:pwd` (print), `:cd {dir}` (change), `:cd -` (previous dir), `:lcd {dir}` (local window dir).
- **Finding a File**: `gf` (goto file under cursor), `:set path+={dir}` (add to path), `:find {file}` (find in path), `CTRL-W f` or `:sfind {file}` (find in split).
- **Buffer List**: `:hide edit {file}` (edit & hide current), `:buffers` or `:ls` (list), `:buffer {nr}` (edit by number), `:sbuffer {nr}` (edit by number in split), `:bnext`, `:bprevious`, `:bfirst`, `:blast` (navigate), `:bdelete {nr}` (delete), `:bwipe` (completely wipe).

## Exercises

### Exercise 1: Open the File Browser
**Concept**: Opening the netrw file browser in the current directory.
**Task**: Open the file browser to see the contents of the directory you are currently in.
**Solution**:
```vim
:edit .<CR>
```

### Exercise 2: Open File Browser via Explore
**Concept**: Using the `:Explore` command.
**Task**: Open the file browser using the alternative `:Explore` command.
**Solution**:
```vim
:Explore<CR>
```

### Exercise 3: Navigate Up One Directory
**Concept**: Moving up the directory tree in netrw.
**Task**: While in the file browser, navigate to the parent directory.
**Solution**:
```vim
-
```

### Exercise 4: Open File Browser Help
**Concept**: Getting help specific to the netrw browser.
**Task**: While in the file browser, open its help page.
**Solution**:
```vim
<F1>
```

### Exercise 5: Open File or Directory
**Concept**: Opening the item under the cursor in netrw.
**Task**: Move the cursor over a file or directory name in the file browser and open it.
**Solution**:
```vim
<Enter>
```

### Exercise 6: Open in Horizontal Split
**Concept**: Opening a file from netrw in a horizontally split window.
**Task**: Open the file under the cursor in the file browser in a new horizontal split.
**Solution**:
```vim
o
```

### Exercise 7: Open in Vertical Split
**Concept**: Opening a file from netrw in a vertically split window.
**Task**: Open the file under the cursor in the file browser in a new vertical split.
**Solution**:
```vim
v
```

### Exercise 8: Open in Preview Window
**Concept**: Previewing a file from netrw.
**Task**: Open the file under the cursor in a preview window without leaving the file browser.
**Solution**:
```vim
p
```

### Exercise 9: Open in Previous Window
**Concept**: Opening a file in the previously focused window.
**Task**: Open the file under the cursor in the window you were in before the file browser.
**Solution**:
```vim
P
```

### Exercise 10: Open in a New Tab
**Concept**: Opening a file from netrw in a new tab page.
**Task**: Open the file under the cursor in a new tab.
**Solution**:
```vim
t
```

### Exercise 11: Change Listing Style
**Concept**: Modifying how netrw displays files.
**Task**: Cycle through the different file listing styles (thin, long, wide, tree) in the file browser.
**Solution**:
```vim
i
```

### Exercise 12: Change Sorting Method
**Concept**: Sorting files in netrw by name, time, or size.
**Task**: Change the sorting criteria in the file browser.
**Solution**:
```vim
s
```

### Exercise 13: Reverse Sorting Order
**Concept**: Reversing the current sorting order in netrw.
**Task**: Reverse the order in which files are listed in the file browser.
**Solution**:
```vim
r
```

### Exercise 14: Make Directory Current
**Concept**: Changing Vim's current working directory to match the file browser.
**Task**: Make the directory currently shown in the file browser the global current working directory.
**Solution**:
```vim
c
```

### Exercise 15: Rename a File or Directory
**Concept**: Renaming items directly from the file browser.
**Task**: Rename the file or directory currently under the cursor in the file browser.
**Solution**:
```vim
R
```

### Exercise 16: Delete a File or Directory
**Concept**: Deleting items directly from the file browser.
**Task**: Delete the file or directory currently under the cursor in the file browser.
**Solution**:
```vim
D
```

### Exercise 17: Create a New Directory
**Concept**: Making a new directory from the file browser.
**Task**: Create a new directory inside the current directory shown in the file browser.
**Solution**:
```vim
d
```

### Exercise 18: Bookmark a Directory
**Concept**: Saving a directory path for quick access later in netrw.
**Task**: Bookmark the directory you are currently browsing.
**Solution**:
```vim
mb
```

### Exercise 19: Go to a Bookmarked Directory
**Concept**: Navigating to a previously bookmarked directory.
**Task**: Jump to a directory you bookmarked earlier.
**Solution**:
```vim
gb
```

### Exercise 20: Print Working Directory
**Concept**: Checking the current directory Vim is using.
**Task**: Print the path of the current working directory.
**Solution**:
```vim
:pwd<CR>
```

### Exercise 21: Change Directory
**Concept**: Changing the global current working directory.
**Task**: Change Vim's current working directory to `/etc`.
**Solution**:
```vim
:cd /etc<CR>
```

### Exercise 22: Change to Previous Directory
**Concept**: Switching back to the last used directory.
**Task**: Change the current working directory back to the one you were just in.
**Solution**:
```vim
:cd -<CR>
```

### Exercise 23: Change Local Window Directory
**Concept**: Changing the directory only for the current window.
**Task**: Change the working directory of the current window to `/tmp` without affecting other windows.
**Solution**:
```vim
:lcd /tmp<CR>
```

### Exercise 24: Go to File Under Cursor
**Concept**: Jumping to a file whose name is written in the text.
**Task**: While editing a file, jump to the file whose name is under your cursor.
**Solution**:
```vim
gf
```

### Exercise 25: Add Absolute Path to 'path'
**Concept**: Modifying the 'path' option to tell Vim where to look for files.
**Task**: Add the absolute directory `c:/prog/include` to the 'path' option.
**Solution**:
```vim
:set path+=c:/prog/include<CR>
```

### Exercise 26: Add Relative Path to 'path'
**Concept**: Adding a directory relative to the current file to the 'path' option.
**Task**: Add the directory `proto`, located relative to the file being edited, to the 'path' option.
**Solution**:
```vim
:set path+=./proto<CR>
```

### Exercise 27: Find a File
**Concept**: Searching for a file in the 'path' and editing it.
**Task**: Use the find command to locate and edit `inits.h`.
**Solution**:
```vim
:find inits.h<CR>
```

### Exercise 28: Find a File in a Split
**Concept**: Searching for a file in the 'path' and opening it in a new window.
**Task**: Find the file `inits.h` and open it in a horizontally split window.
**Solution**:
```vim
:sfind inits.h<CR>
```

### Exercise 29: Open File Under Cursor in Split
**Concept**: Jumping to a file whose name is under the cursor, but in a new window.
**Task**: Open the file whose name is under the cursor in a new horizontally split window.
**Solution**:
```vim
CTRL-W f
```

### Exercise 30: Edit and Hide Current Buffer
**Concept**: Editing a new file while hiding the current modified buffer without saving.
**Task**: Edit the file `two.txt` and hide the current buffer so its changes are not lost.
**Solution**:
```vim
:hide edit two.txt<CR>
```

### Exercise 31: List Buffers
**Concept**: Viewing all buffers Vim knows about.
**Task**: Display a list of all active, hidden, and inactive buffers.
**Solution**:
```vim
:ls<CR>
```
*(Note: `:buffers<CR>` also works)*

### Exercise 32: Switch to Buffer by Number
**Concept**: Navigating to a specific buffer using its number from the buffer list.
**Task**: Switch to buffer number 2.
**Solution**:
```vim
:buffer 2<CR>
```

### Exercise 33: Switch to Buffer by Name
**Concept**: Navigating to a buffer using part of its filename.
**Task**: Switch to the buffer whose filename contains `help`.
**Solution**:
```vim
:buffer help<CR>
```

### Exercise 34: Open Buffer in a Split
**Concept**: Opening an existing buffer in a horizontally split window.
**Task**: Open buffer number 3 in a new horizontal split.
**Solution**:
```vim
:sbuffer 3<CR>
```

### Exercise 35: Next Buffer
**Concept**: Navigating through the buffer list sequentially.
**Task**: Switch to the next buffer in the buffer list.
**Solution**:
```vim
:bnext<CR>
```

### Exercise 36: Previous Buffer
**Concept**: Navigating backward through the buffer list.
**Task**: Switch to the previous buffer in the buffer list.
**Solution**:
```vim
:bprevious<CR>
```

### Exercise 37: First Buffer
**Concept**: Jumping to the very first buffer in the list.
**Task**: Switch to the first buffer in the buffer list.
**Solution**:
```vim
:bfirst<CR>
```

### Exercise 38: Last Buffer
**Concept**: Jumping to the very last buffer in the list.
**Task**: Switch to the last buffer in the buffer list.
**Solution**:
```vim
:blast<CR>
```

### Exercise 39: Delete a Buffer
**Concept**: Removing a buffer from the active/listed buffers.
**Task**: Delete buffer number 3 from the buffer list.
**Solution**:
```vim
:bdelete 3<CR>
```

### Exercise 40: Wipe a Buffer Completely
**Concept**: Making Vim completely forget about a buffer, including all marks and history.
**Task**: Completely wipe buffer number 3 from Vim's memory.
**Solution**:
```vim
:bwipe 3<CR>
```
