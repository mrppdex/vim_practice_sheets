# Chapter 11: Recovering from a crash — Practice Worksheet

## Introduction
This worksheet provides practical exercises to master recovering lost work in Vim after a crash. You will practice using recovery commands, configuring swap file settings, and handling the `ATTENTION` (E325) prompt.

## Quick Reference
- `vim -r <file>`: Recover a file using its swap file.
- `vim -r ""`: Recover an unnamed file.
- `vim -r`: List all swap files in the current directory.
- `:recover`: Recover a file while already in Vim.
- `:preserve`: Manually flush the swap file to disk.
- `:swapname`: Display the current swap file name.
- `'updatetime'`: Milliseconds of inactivity before saving the swap file.
- `'updatecount'`: Number of typed characters before saving the swap file.
- `'directory'`: Where to store swap files.

## Exercises

### Exercise 1: Basic File Recovery
- **Concept:** Recovering a file from the command line.
- **Task:** Recover the file `report.txt` after a crash.
- **Solution:**
```bash
vim -r report.txt
```

### Exercise 2: Saving a Recovered File Safely
- **Concept:** Saving the recovered text to a new file to avoid overwriting the original immediately.
- **Task:** Once you have recovered `report.txt`, save it as `report.txt.recovered`.
- **Solution:**
```vim
:write report.txt.recovered<CR>
```

### Exercise 3: Switching to the Original File
- **Concept:** Opening the original file to compare it with the recovered version.
- **Task:** Switch to the alternate file (the original `report.txt`) after saving the recovered file.
- **Solution:**
```vim
:edit #<CR>
```

### Exercise 4: Diffing the Recovered File
- **Concept:** Using `Vimdiff` to compare the original file with the recovered file.
- **Task:** Split the window and show the differences between the current file and `report.txt.recovered`.
- **Solution:**
```vim
:diffsp report.txt.recovered<CR>
```

### Exercise 5: Recovering an Unnamed File
- **Concept:** Getting back text that was never saved to a named file.
- **Task:** Start Vim to recover an unnamed edit session.
- **Solution:**
```bash
vim -r ""
```

### Exercise 6: Listing Available Swap Files
- **Concept:** Finding out which swap files exist in the current directory.
- **Task:** Start Vim to list all swap files in the current directory.
- **Solution:**
```bash
vim -r
```

### Exercise 7: Recovering from a Specific Swap File
- **Concept:** Specifying an older or differently-named swap file for recovery.
- **Task:** Recover `report.txt` using the specific swap file `.report.txt.swo`.
- **Solution:**
```bash
vim -r .report.txt.swo
```

### Exercise 8: Manually Triggering a Swap Flush
- **Concept:** Writing all current changes to the swap file immediately.
- **Task:** Use the command to manually flush the swap file to disk.
- **Solution:**
```vim
:preserve<CR>
```

### Exercise 9: Finding the Current Swap File Name
- **Concept:** Discovering the exact name and path of the swap file for your current buffer.
- **Task:** Show the swap file name.
- **Solution:**
```vim
:swapname<CR>
```

### Exercise 10: Lowering the Update Time
- **Concept:** Making Vim save the swap file more frequently based on idle time.
- **Task:** Set Vim to flush the swap file to disk after 2 seconds (2000 milliseconds) of inactivity.
- **Solution:**
```vim
:set updatetime=2000<CR>
```

### Exercise 11: Lowering the Update Count
- **Concept:** Making Vim save the swap file more frequently based on characters typed.
- **Task:** Set Vim to flush the swap file after every 100 characters typed.
- **Solution:**
```vim
:set updatecount=100<CR>
```

### Exercise 12: Changing the Swap File Directory
- **Concept:** Keeping your project directories clean by saving swap files elsewhere.
- **Task:** Configure Vim to save swap files in `~/tmp` instead of the current directory.
- **Solution:**
```vim
:set directory=~/tmp<CR>
```

### Exercise 13: Handling E325 Prompt - Read-Only
- **Concept:** Viewing a file that someone else is editing without making changes.
- **Task:** At the `ATTENTION` prompt, choose to open the file read-only.
- **Solution:**
```vim
O
```

### Exercise 14: Handling E325 Prompt - Edit Anyway
- **Concept:** Forcing Vim to edit a file even though a swap file exists.
- **Task:** At the `ATTENTION` prompt, choose to edit the file anyway.
- **Solution:**
```vim
E
```

### Exercise 15: Handling E325 Prompt - Recover
- **Concept:** Recovering a file directly from the E325 prompt.
- **Task:** At the `ATTENTION` prompt, choose to recover the file.
- **Solution:**
```vim
R
```

### Exercise 16: Handling E325 Prompt - Quit
- **Concept:** Backing out of editing a file when you realize someone else is working on it.
- **Task:** At the `ATTENTION` prompt, choose to quit.
- **Solution:**
```vim
Q
```

### Exercise 17: Handling E325 Prompt - Abort
- **Concept:** Aborting the loading of a script or multiple windows when a swap file is found.
- **Task:** At the `ATTENTION` prompt, choose to abort further commands.
- **Solution:**
```vim
A
```

### Exercise 18: Handling E325 Prompt - Delete
- **Concept:** Removing an obsolete swap file when the original file is newer.
- **Task:** At the `ATTENTION` prompt, choose to delete the swap file.
- **Solution:**
```vim
D
```

### Exercise 19: In-Session Recovery
- **Concept:** Recovering a file while already editing it in a Vim session.
- **Task:** Execute the ex command to recover the current file.
- **Solution:**
```vim
:recover<CR>
```

### Exercise 20: Hiding the ATTENTION Prompt
- **Concept:** Disabling the E325 swap file warning entirely (use with caution).
- **Task:** Add the `A` flag to the `shortmess` option to suppress the message.
- **Solution:**
```vim
:set shortmess+=A<CR>
```

### Exercise 21: Changing Swap Synchronization
- **Concept:** Controlling whether the disk is synced when the swap file is flushed.
- **Task:** Read the help for the `swapsync` option to learn how to disable syncing for speed.
- **Solution:**
```vim
:help 'swapsync'<CR>
```

### Exercise 22: Limiting Single File Memory Usage
- **Concept:** Limiting memory before Vim starts writing text to a swap file instead of RAM.
- **Task:** Set the maximum memory for a single file to 1024 Kilobytes.
- **Solution:**
```vim
:set maxmem=1024<CR>
```

### Exercise 23: Limiting Total Memory Usage
- **Concept:** Limiting the combined memory usage of all edited files before using swap.
- **Task:** Set the maximum total memory usage to 2048 Kilobytes.
- **Solution:**
```vim
:set maxmemtot=2048<CR>
```

### Exercise 24: Checking Swap File Dates
- **Concept:** Using the command line to check if the swap file is newer than the original.
- **Task:** List the detailed directory contents to compare timestamps of `file.txt` and `.file.txt.swp`.
- **Solution:**
```bash
ls -l file.txt .file.txt.swp
```

### Exercise 25: Identifying the Process ID
- **Concept:** Determining if the process that created the swap file is still running.
- **Task:** Look at the `ATTENTION` prompt output. Which line indicates the process is active? (Answer mentally, then press Q to quit).
- **Solution:**
```vim
Q
```

### Exercise 26: Dealing with a Zero-Byte Swap File
- **Concept:** Cleaning up a crash that happened before any changes were made.
- **Task:** You see `[cannot be read]` and a zero-byte swap file. Delete it at the prompt.
- **Solution:**
```vim
D
```

### Exercise 27: Investigating a Swap Read Error
- **Concept:** Dealing with a swap file you don't have permission to read.
- **Task:** At the prompt, open the file read-only to see what was "forgotten".
- **Solution:**
```vim
O
```

### Exercise 28: Resolving "NEWER than swap file!"
- **Concept:** Knowing what to do when your file was saved after the crash.
- **Task:** At the prompt with the "NEWER than swap file!" warning, delete the useless swap file.
- **Solution:**
```vim
D
```

### Exercise 29: Getting Help with the Swap File Pattern
- **Concept:** Understanding how Vim names swap files (`*.swp`, `*.swo`, `*.swn`).
- **Task:** Open the help documentation for swap file naming.
- **Solution:**
```vim
:help swap-file<CR>
```

### Exercise 30: Getting Help with Encryption and Recovery
- **Concept:** Learning how to recover an encrypted file.
- **Task:** Open the help documentation for `:recover-crypt`.
- **Solution:**
```vim
:help :recover-crypt<CR>
```

### Exercise 31: Deleting a Swap File from the Terminal
- **Concept:** Manually cleaning up an orphaned swap file without starting Vim.
- **Task:** Use the command line to delete the swap file for `report.txt`.
- **Solution:**
```bash
rm .report.txt.swp
```
