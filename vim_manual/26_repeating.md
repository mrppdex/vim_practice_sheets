# Chapter 26: Repeating — Practice Worksheet

## Introduction
An editing task is hardly ever unstructured. A change often needs to be made several times. This worksheet covers the different ways to repeat a change in Vim, whether it's reselecting visual blocks, modifying numbers, executing substitutions across multiple files, or automating Vim operations via shell scripts.

## Quick Reference
- `gv`: Reselect the previous visual area.
- `CTRL-A`: Add 1 to the number under or after the cursor.
- `CTRL-X`: Subtract 1 from the number under or after the cursor.
- `[count]CTRL-A`: Add `[count]` to the number.
- `[count]CTRL-X`: Subtract `[count]` from the number.
- `:set nrformats-=octal`: Stop recognizing numbers with a leading zero as octal format.
- `:args {file list}`: Define the argument list with a set of files.
- `:argdo {cmd}`: Execute `{cmd}` for each file in the argument list.
- `:windo {cmd}`: Execute `{cmd}` for each open window.
- `:bufdo {cmd}`: Execute `{cmd}` for each loaded buffer.
- `vim -e -s {file} < {script}`: Run Vim in silent Ex mode for batch processing text files.
- `vim -`: Read text from standard input (stdin).
- `vim -S {script} -`: Read from stdin and source the given `{script}`.
- `vim -s {script} {file}`: Run Vim and source `{script}` as Normal mode commands.
- `vim -w {script} {file}`: Record all typed keystrokes and append them to `{script}`.
- `vim -W {script} {file}`: Record all typed keystrokes and overwrite `{script}`.

## Exercises

### 1. Reselect Visual Area
**Concept:** `gv` command.
**Task:** Select a line in visual mode, exit back to normal mode, and then reselect the exact same area.
**Solution:**
```vim
V
<Esc>
gv
```

### 2. Multiple Substitutions on Same Area
**Concept:** Applying multiple changes to a visual selection.
**Task:** Select lines visually, substitute "2001" with "2002", then reselect the same area and substitute "2000" with "2001".
**Solution:**
```vim
Vj
:s/2001/2002/g<CR>
gv
:s/2000/2001/g<CR>
```

### 3. Visual Indent Repeat
**Concept:** Repeating spatial changes with `gv`.
**Task:** Visually select a block of text, indent it using `>`, then reselect it and indent it again.
**Solution:**
```vim
vj
>
gv
>
```

### 4. Visual Case Change Repeat
**Concept:** Repeating text formatting with `gv`.
**Task:** Visually select a word, make it uppercase, then reselect the exact same area and make it lowercase.
**Solution:**
```vim
viw
U
gv
u
```

### 5. Visual Deletion Recovery
**Concept:** Reselecting an area to delete it later.
**Task:** Select 3 lines visually. Escape, move the cursor around, then reselect those exact 3 lines and delete them.
**Solution:**
```vim
Vjj
<Esc>
gv
d
```

### 6. Simple Increment
**Concept:** Adding to numbers.
**Task:** Move the cursor over the number "5" and increase it to "6".
**Solution:**
```vim
<C-a>
```

### 7. Simple Decrement
**Concept:** Subtracting from numbers.
**Task:** Move the cursor over the number "10" and decrease it to "9".
**Solution:**
```vim
<C-x>
```

### 8. Count Increment
**Concept:** Adding a specific amount.
**Task:** Move the cursor over a number and increase it by 15.
**Solution:**
```vim
15<C-a>
```

### 9. Count Decrement
**Concept:** Subtracting a specific amount.
**Task:** Move the cursor over a number and decrease it by 25.
**Solution:**
```vim
25<C-x>
```

### 10. Search and Increment
**Concept:** Finding numbers to increment.
**Task:** Search for a 4-digit year starting with "20" and increment it by 1 once found.
**Solution:**
```vim
/20[0-9][0-9]<CR>
<C-a>
```

### 11. Repeat Increment
**Concept:** Using the dot command with increment.
**Task:** Increment the number under the cursor, go to the next word, and repeat the increment action.
**Solution:**
```vim
<C-a>
w
.
```

### 12. Repeat Count Increment
**Concept:** Repeating numeric multipliers with the dot command.
**Task:** Increase a number by 5, move to the next word, and apply the exact same +5 increment using the repeat command.
**Solution:**
```vim
5<C-a>
w
.
```

### 13. Understanding Octal Increment
**Concept:** Octal number behavior.
**Task:** Place your cursor on `006` and increment it by 1 twice to see it reach `010`.
**Solution:**
```vim
<C-a>
<C-a>
```

### 14. Understanding Octal Decrement
**Concept:** Octal number behavior.
**Task:** Place your cursor on the octal number `010` and decrement it by 1.
**Solution:**
```vim
<C-x>
```

### 15. Disable Octal Number Format
**Concept:** `nrformats` option.
**Task:** Change Vim's settings so numbers with a leading zero are handled as standard decimal numbers instead of octal.
**Solution:**
```vim
:set nrformats-=octal<CR>
```

### 16. Decimal Increment with Leading Zeros
**Concept:** Incrementing after disabling octal.
**Task:** With octal format disabled, increment `007` so it becomes `008`.
**Solution:**
```vim
:set nrformats-=octal<CR>
<C-a>
```

### 17. Highlighting Matches Before Editing
**Concept:** Looking ahead with `hlsearch`.
**Task:** Enable search highlighting so you can clearly see all years matching `/19[0-9][0-9]` before you jump and increment them.
**Solution:**
```vim
:set hlsearch<CR>
/19[0-9][0-9]<CR>
```

### 18. Set Multiple Files in Argument List
**Concept:** `:args` command.
**Task:** Load all `.c` files in the current directory into Vim's argument list.
**Solution:**
```vim
:args *.c<CR>
```

### 19. Set Specific Files in Argument List
**Concept:** Targeted `:args`.
**Task:** Load exactly `main.c` and `utils.c` into the argument list.
**Solution:**
```vim
:args main.c utils.c<CR>
```

### 20. Substitute in Argument List
**Concept:** `:argdo` command.
**Task:** Replace all instances of `old_var` with `new_var` across all files in the argument list, without halting on files where it's not found.
**Solution:**
```vim
:argdo %s/old_var/new_var/ge<CR>
```

### 21. Substitute and Save in Argument List
**Concept:** `:argdo` combined with `:update`.
**Task:** Replace all instances of `x_cnt` with `x_counter` across all files in the argument list, and save only the files that were modified.
**Solution:**
```vim
:argdo %s/x_cnt/x_counter/ge | update<CR>
```

### 22. Whole Word Substitute in Argument List
**Concept:** Whole word boundaries.
**Task:** Replace the exact whole word `cnt` (but not `px_cnt`) with `counter` across all argument list files and save changes.
**Solution:**
```vim
:argdo %s/\<cnt\>/counter/ge | update<CR>
```

### 23. Substitute in Windows
**Concept:** `:windo`.
**Task:** Replace `foo` with `bar` in every currently open window.
**Solution:**
```vim
:windo %s/foo/bar/ge<CR>
```

### 24. Substitute in Buffers
**Concept:** `:bufdo`.
**Task:** Replace `bug` with `feature` in every loaded buffer.
**Solution:**
```vim
:bufdo %s/bug/feature/ge<CR>
```

### 25. Check Open Buffers Before Bufdo
**Concept:** Checking state before multi-file commands.
**Task:** List which files are currently in the buffer list before running a potentially destructive `:bufdo` command.
**Solution:**
```vim
:buffers<CR>
```

### 26. Ex Mode Script Creation
**Concept:** Writing batch processing files.
**Task:** Write an Ex mode script named `change.vim` containing a substitution command, a write command for `tempfile`, and a quit command.
**Solution:**
```vim
i%s/-person-/Jones/g<CR>write tempfile<CR>quit<Esc>
:w change.vim<CR>
```

### 27. Run Ex Mode Batch Process from Shell
**Concept:** Silent Ex mode `-e -s`.
**Task:** From a shell terminal, execute Vim in silent Ex mode on `file.txt`, reading commands from `change.vim`.
**Solution:**
```bash
vim -e -s file.txt < change.vim
```

### 28. Edit Output of Shell Command
**Concept:** Reading stdin `-`.
**Task:** From a shell terminal, run the `ls` command and pipe its output directly into a new Vim buffer for viewing or editing.
**Solution:**
```bash
ls | vim -
```

### 29. Source Script While Reading Stdin
**Concept:** Reading stdin and sourcing `-S`.
**Task:** Pipe the output of `producer` to Vim, and automatically source `change.vim` upon opening.
**Solution:**
```bash
producer | vim -S change.vim -
```

### 30. Execute Normal Mode Script
**Concept:** Sourcing keystroke scripts `-s`.
**Task:** Run Vim from the shell, edit `file.txt`, and automatically execute the normal mode keystrokes stored in `script.vim`.
**Solution:**
```bash
vim -s script.vim file.txt
```

### 31. Record Normal Mode Keystrokes (Append)
**Concept:** Recording scripts `-w`.
**Task:** Start Vim and edit `file.txt`, appending all your typed keystrokes into a file called `script`.
**Solution:**
```bash
vim -w script file.txt
```

### 32. Record Normal Mode Keystrokes (Overwrite)
**Concept:** Overwriting scripts `-W`.
**Task:** Start Vim and edit `file.txt`, recording all your typed keystrokes to a file called `script`, overwriting any existing contents.
**Solution:**
```bash
vim -W script file.txt
```

### 33. Mixed Increment/Decrement (Negative Numbers)
**Concept:** Incrementing negative numbers.
**Task:** Place your cursor on the text `-5` and use the increment command to change it to `-4`.
**Solution:**
```vim
<C-a>
```
