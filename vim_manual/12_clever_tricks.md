# Chapter 12: Clever tricks — Practice Worksheet

## Introduction
This worksheet provides practical exercises to master the clever combinations and tricks in Vim, as covered in Chapter 12. You'll learn to efficiently replace words across multiple files, use regular expressions with backreferences, sort lists, reverse line orders, count words, browse man pages inside Vim, trim blanks, and utilize `grep` for navigating projects.

## Quick Reference
- `:%s/from/to/g` : Replace in whole file.
- `:%s/\<word\>/to/gc` : Replace exact word with confirmation.
- `:%s/\(from\)/\1/` : Backreferences in substitutions.
- `!sort` : Filter lines through external sort.
- `:g/^/m 0` : Reverse entire file.
- `g CTRL-G` : Count words.
- `K` : Open man page for word under cursor.
- `:Man {page}` : Open man page in Vim window (requires ftplugin/man.vim).
- `:%s/\s\+$//` : Trim trailing whitespace.
- `:grep {pattern} {files}` : Search for a pattern in files.
- `:cnext` / `:cprev` : Navigate quickfix list after grep.

## Exercises

### Exercise 1: Replace all occurrences of a string
**Concept**: Basic substitution
**Task**: Replace every instance of "foo" with "bar" throughout the entire file.
**Solution**:
```vim
:%s/foo/bar/g<CR>
```

### Exercise 2: Match the start of a word
**Concept**: Word boundaries
**Task**: Replace "four" with "4" only when it is at the start of a word (e.g. changing "fourteen" to "4teen").
**Solution**:
```vim
:%s/\<four/4/g<CR>
```

### Exercise 3: Match an exact word
**Concept**: Exact word boundaries
**Task**: Replace the exact word "four" with "4", ignoring "fourteen" or "thirtyfour".
**Solution**:
```vim
:%s/\<four\>/4/g<CR>
```

### Exercise 4: Replace with confirmation
**Concept**: Safe substitution
**Task**: Replace the exact word "four" with "4" in the whole file, but prompt for confirmation before each replacement.
**Solution**:
```vim
:%s/\<four\>/4/gc<CR>
```

### Exercise 5: Open multiple files for processing
**Concept**: Argument list
**Task**: Start Vim from the shell, defining the argument list to contain all `.cpp` files in the current directory.
**Solution**:
```bash
vim *.cpp
```

### Exercise 6: Start recording a macro for multi-file replacement
**Concept**: Macro recording
**Task**: Start recording a macro into the `q` register.
**Solution**:
```vim
qq
```

### Exercise 7: Multi-file substitution ignoring missing matches
**Concept**: Substitution error handling
**Task**: Replace exact word "GetResp" with "GetAnswer" across the file, ignoring errors if "GetResp" is not found.
**Solution**:
```vim
:%s/\<GetResp\>/GetAnswer/ge<CR>
```

### Exercise 8: Save and move to the next file
**Concept**: Argument list navigation
**Task**: Write the current file and move to the next file in the argument list.
**Solution**:
```vim
:wnext<CR>
```

### Exercise 9: Stop recording macro
**Concept**: Macro recording
**Task**: Stop the macro recording you started earlier.
**Solution**:
```vim
q
```

### Exercise 10: Test the macro
**Concept**: Macro execution
**Task**: Execute the macro stored in register `q` to verify it works without errors on the current file.
**Solution**:
```vim
@q
```

### Exercise 11: Execute macro on remaining files
**Concept**: Multi-file macro execution
**Task**: Execute the macro in register `q` 999 times to process all remaining files.
**Solution**:
```vim
999@q
```

### Exercise 12: Swap "Last, First" to "First Last"
**Concept**: Backreferences
**Task**: Change a list of names formatted as "Last, First" into "First Last" for the entire file.
**Solution**:
```vim
:%s/\([^,]*\), \(.*\)/\2 \1/<CR>
```

### Exercise 13: Understand the first capture group
**Concept**: Regular expression components
**Task**: Write the regex part to capture "anything but a comma, any number of times" into a group.
**Solution**:
```vim
\([^,]*\)
```

### Exercise 14: Use the entire match in substitution
**Concept**: Backreferences
**Task**: Replace "important" with "[important]" using a backreference for the whole matched pattern.
**Solution**:
```vim
:%s/important/[\0]/g<CR>
```

### Exercise 15: Sort a block of lines until an empty line
**Concept**: Filtering through external commands
**Task**: From the current line, sort lines through the external `sort` command until the line before the next empty line.
**Solution**:
```vim
:.,/^$/-1!sort<CR>
```

### Exercise 16: Sort visually selected lines
**Concept**: Visual mode filtering
**Task**: Assuming you have lines visually selected, filter them through the `sort` command.
**Solution**:
```vim
!sort<CR>
```

### Exercise 17: Append to the end of a line
**Concept**: Editing specific positions
**Task**: Append a space and a backslash (` \`) to the end of the current line, then return to Normal mode.
**Solution**:
```vim
A \<Esc>
```

### Exercise 18: Reverse the entire file
**Concept**: Global and move commands
**Task**: Move all lines in the file to reverse their order.
**Solution**:
```vim
:global/^/m 0<CR>
```

### Exercise 19: Reverse entire file (abbreviated)
**Concept**: Global command abbreviation
**Task**: Execute the abbreviated version of the command to reverse the entire file.
**Solution**:
```vim
:g/^/m 0<CR>
```

### Exercise 20: Mark a line for range operation
**Concept**: Marks
**Task**: Mark the current line with the letter `t` so it can be used as the start of a range.
**Solution**:
```vim
mt
```

### Exercise 21: Reverse a specific range of lines
**Concept**: Ranged global commands
**Task**: Assuming mark `t` is set on the first line of the block and the cursor is on the last line, reverse the lines in this range.
**Solution**:
```vim
:'t+1,.g/^/m 't<CR>
```

### Exercise 22: Count words in the entire file
**Concept**: Word counting
**Task**: Display the word count and current word position for the whole file.
**Solution**:
```vim
g<C-g>
```

### Exercise 23: Count words in a visual selection
**Concept**: Visual word counting
**Task**: Assuming you have selected a block of text in Visual mode, count the words within that selection.
**Solution**:
```vim
g<C-g>
```

### Exercise 24: Look up man page (external)
**Concept**: External pager
**Task**: Open the external man page for the word under the cursor.
**Solution**:
```vim
K
```

### Exercise 25: Load the man filetype plugin
**Concept**: Plugins
**Task**: Execute the command to load the man filetype plugin so you can view man pages in a Vim window.
**Solution**:
```vim
:runtime! ftplugin/man.vim<CR>
```

### Exercise 26: Open a man page in a Vim window
**Concept**: Built-in man pager
**Task**: Open the man page for `csh` in a new Vim window.
**Solution**:
```vim
:Man csh<CR>
```

### Exercise 27: Open a specific section man page
**Concept**: Built-in man pager sections
**Task**: Open section 3 of the man page for `echo`.
**Solution**:
```vim
:Man 3 echo<CR>
```

### Exercise 28: Jump to another man page
**Concept**: Tag jumping
**Task**: While viewing a man page, jump to the man page referenced under the cursor (e.g. `word(1)`).
**Solution**:
```vim
<C-]>
```

### Exercise 29: Open man page for word under cursor (in window)
**Concept**: Leader mappings
**Task**: Assuming the man plugin is loaded, display the man page for the word under the cursor in a Vim window.
**Solution**:
```vim
\K
```

### Exercise 30: Trim trailing whitespace
**Concept**: Regex substitution
**Task**: Remove all spaces and tabs at the end of every line in the file.
**Solution**:
```vim
:%s/\s\+$//<CR>
```

### Exercise 31: Find a space before a tab
**Concept**: Searching whitespace
**Task**: Search for a literal space character immediately followed by a tab character.
**Solution**:
```vim
/<Space><Tab><CR>
```

### Exercise 32: Open files containing a word (UNIX shell)
**Concept**: Command substitution
**Task**: From the shell, start Vim and edit all `.c` files that contain the word "frame_counter".
**Solution**:
```bash
vim `grep -l frame_counter *.c`
```

### Exercise 33: Search for a string across files inside Vim
**Concept**: Built-in grep
**Task**: Search for the string "error_string" in all `.c` files using Vim's internal command.
**Solution**:
```vim
:grep error_string *.c<CR>
```

### Exercise 34: Go to the next match
**Concept**: Quickfix navigation
**Task**: After running `:grep`, go to the next matching line.
**Solution**:
```vim
:cnext<CR>
```

### Exercise 35: Go to the previous match
**Concept**: Quickfix navigation
**Task**: After running `:grep`, go to the previous matching line.
**Solution**:
```vim
:cprev<CR>
```

### Exercise 36: List all matches
**Concept**: Quickfix list
**Task**: Display a list of all matches found by your last `:grep` command.
**Solution**:
```vim
:clist<CR>
```
