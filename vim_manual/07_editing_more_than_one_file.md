# Chapter 07: Editing more than one file — Practice Worksheet

## Introduction
No matter how many files you have, you can edit them without leaving Vim. This chapter covers how to define a list of files to work on, jump from one to the other, copy text between files, handle backups, view files read-only, and change file names. By mastering these commands, you can efficiently manage multi-file editing workflows.

## Quick Reference
- `:edit {file}` : Edit another file
- `:edit! {file}` : Edit another file, discarding unsaved changes
- `:hide edit {file}` : Edit another file, hiding the current file with unsaved changes
- `:next` : Go to the next file in the argument list
- `:wnext` : Write current file and go to the next file
- `:args` : Show the list of files (argument list)
- `:previous`, `:wprevious` : Go to previous file
- `:last`, `:first` : Go to the last or first file in the argument list
- `:set autowrite` : Automatically write modified files when moving between them
- `CTRL-^` : Jump between the current and the alternate file
- `` `" `` : Jump to the position where the cursor was when you left the file
- `` `. `` : Jump to the position of the last change
- `m{A-Z}` : Place a global mark
- `'{A-Z}` : Jump to a global mark
- `:set backup`, `:set patchmode=.orig` : Backup options
- `"{a-z}y`, `"{a-z}p` : Yank and put using specific registers
- `:write >> {file}` : Append current file to another file
- `vim -R {file}`, `vim -M {file}` : Open in read-only or non-modifiable mode
- `:saveas {file}` : Save file under a new name and edit it
- `:file {file}` : Change the name of the file you are editing

## Exercises

### Exercise 1
**Concept:** Edit another file
**Task:** Open a file named `foo.txt` for editing.
**Solution:**
```vim
:edit foo.txt<CR>
```

### Exercise 2
**Concept:** Write current file
**Task:** Save the changes to the current file.
**Solution:**
```vim
:write<CR>
```

### Exercise 3
**Concept:** Edit another file (force)
**Task:** Edit `foo.txt`, discarding any unsaved changes in the current file.
**Solution:**
```vim
:edit! foo.txt<CR>
```

### Exercise 4
**Concept:** Edit another file (hide)
**Task:** Edit `foo.txt` and hide the current file without writing its unsaved changes.
**Solution:**
```vim
:hide edit foo.txt<CR>
```

### Exercise 5
**Concept:** A list of files
**Task:** Start Vim from the terminal editing three files: `one.c`, `two.c`, and `three.c`.
**Solution:**
```bash
vim one.c two.c three.c
```

### Exercise 6
**Concept:** Move to next file
**Task:** Move to the next file in the argument list.
**Solution:**
```vim
:next<CR>
```

### Exercise 7
**Concept:** Move to next file (force)
**Task:** Abandon changes in the current file and move to the next file in the argument list.
**Solution:**
```vim
:next!<CR>
```

### Exercise 8
**Concept:** Write and move to next file
**Task:** Write the changes to the current file and move to the next file.
**Solution:**
```vim
:wnext<CR>
```

### Exercise 9
**Concept:** View argument list
**Task:** Display the list of files you started Vim with (the argument list).
**Solution:**
```vim
:args<CR>
```

### Exercise 10
**Concept:** Move to previous file
**Task:** Go back to the previous file in the argument list.
**Solution:**
```vim
:previous<CR>
```

### Exercise 11
**Concept:** Write and move to previous file
**Task:** Write the changes to the current file and go to the previous file.
**Solution:**
```vim
:wprevious<CR>
```

### Exercise 12
**Concept:** Move to the last file
**Task:** Move to the very last file in the argument list.
**Solution:**
```vim
:last<CR>
```

### Exercise 13
**Concept:** Move to the first file
**Task:** Move to the very first file in the argument list.
**Solution:**
```vim
:first<CR>
```

### Exercise 14
**Concept:** Skip multiple files
**Task:** Skip two files forward in the argument list.
**Solution:**
```vim
:2next<CR>
```

### Exercise 15
**Concept:** Automatic writing
**Task:** Tell Vim to automatically write modified files when moving around files.
**Solution:**
```vim
:set autowrite<CR>
```

### Exercise 16
**Concept:** Disable automatic writing
**Task:** Switch off automatic writing.
**Solution:**
```vim
:set noautowrite<CR>
```

### Exercise 17
**Concept:** Editing another list of files
**Task:** Redefine the argument list to edit three new files: `five.c`, `six.c`, and `seven.h`.
**Solution:**
```vim
:args five.c six.c seven.h<CR>
```

### Exercise 18
**Concept:** Editing another list of files with wildcards
**Task:** Redefine the argument list using a wildcard to include all `.txt` files.
**Solution:**
```vim
:args *.txt<CR>
```

### Exercise 19
**Concept:** Exiting with unedited files
**Task:** Attempt to quit Vim even though you haven't edited the last file in the argument list (override E173).
**Solution:**
```vim
:q<CR>:q<CR>
```

### Exercise 20
**Concept:** Jumping to alternate file
**Task:** Quickly jump back to the file you were previously editing (the alternate file).
**Solution:**
```vim
CTRL-^
```

### Exercise 21
**Concept:** Predefined marks (cursor position)
**Task:** Jump to the exact position where the cursor was when you last left the current file.
**Solution:**
```vim
`"
```

### Exercise 22
**Concept:** Predefined marks (last change)
**Task:** Jump to the exact position where you made the last change in the current file.
**Solution:**
```vim
`.
```

### Exercise 23
**Concept:** File marks (global)
**Task:** Place a global mark named `F` at the current cursor position.
**Solution:**
```vim
mF
```

### Exercise 24
**Concept:** Jump to file mark (global)
**Task:** Jump to the beginning of the line of the global mark named `B`.
**Solution:**
```vim
'B
```

### Exercise 25
**Concept:** View specific marks
**Task:** Check the location of the global mark `M`.
**Solution:**
```vim
:marks M<CR>
```

### Exercise 26
**Concept:** Backup files
**Task:** Configure Vim to produce a backup file (ending in `~`) each time you save.
**Solution:**
```vim
:set backup<CR>
```

### Exercise 27
**Concept:** Change backup extension
**Task:** Change the backup file extension from `~` to `.bak`.
**Solution:**
```vim
:set backupext=.bak<CR>
```

### Exercise 28
**Concept:** Keeping the original file
**Task:** Configure Vim to keep the original file untouched on the first edit by saving it with a `.orig` extension.
**Solution:**
```vim
:set patchmode=.orig<CR>
```

### Exercise 29
**Concept:** Copy text using registers
**Task:** Yank a sentence into the register `f`.
**Solution:**
```vim
"fyas
```

### Exercise 30
**Concept:** Copy multiple lines using registers
**Task:** Yank three whole lines into the register `l`.
**Solution:**
```vim
"l3Y
```

### Exercise 31
**Concept:** Yank visual block to register
**Task:** Yank a visual block of text into the register `b`.
**Solution:**
```vim
"by
```

### Exercise 32
**Concept:** Put text from a register
**Task:** Paste (put) the text stored in register `f` after the cursor.
**Solution:**
```vim
"fp
```

### Exercise 33
**Concept:** Delete text into a register
**Task:** Delete a word and store it in the register `w`.
**Solution:**
```vim
"wdaw
```

### Exercise 34
**Concept:** Appending to a file
**Task:** Append the text of the current file to the end of `logfile`.
**Solution:**
```vim
:write >> logfile<CR>
```

### Exercise 35
**Concept:** Viewing a file (read-only)
**Task:** Open `file.txt` in read-only mode from the terminal.
**Solution:**
```bash
vim -R file.txt
```

### Exercise 36
**Concept:** Forbid making changes
**Task:** Start Vim from the terminal in a viewer mode that forbids all text changes in `file.txt`.
**Solution:**
```bash
vim -M file.txt
```

### Exercise 37
**Concept:** Remove protection
**Task:** Remove the protection that forbids changes in viewer mode.
**Solution:**
```vim
:set modifiable<CR>
```

### Exercise 38
**Concept:** Changing the file name (save as)
**Task:** Save the current file under the new name `move.c` and begin editing `move.c`.
**Solution:**
```vim
:saveas move.c<CR>
```

### Exercise 39
**Concept:** Changing the file name
**Task:** Change the name of the file you are currently editing to `move.c` without writing it yet.
**Solution:**
```vim
:file move.c<CR>
```
