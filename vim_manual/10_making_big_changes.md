# Chapter 10: Making big changes — Practice Worksheet

## Introduction
This worksheet provides exercises for Chapter 10 of the Vim user manual: Making big changes. The chapter covers powerful commands for editing large amounts of text, repeating complex changes using macros, performing global substitutions, managing visual blocks, reading and writing portions of files, formatting text, altering case, and integrating with external programs. Practicing these concepts will significantly enhance your editing efficiency.

## Quick Reference
- **Macros**: `q{reg}` (start recording), `q` (stop), `@{reg}` (execute), `@@` (repeat last), `q{UPPER}` (append to register).
- **Substitution**: `:[range]s/from/to/[flags]`, flags: `g` (global on line), `c` (confirm), `p` (print).
- **Ranges**: `1,5` (lines 1 to 5), `.` (current line), `$` (last line), `%` (entire file, `1,$`), `'t,'b` (marks), `'<,'>` (visual selection).
- **Global**: `:[range]g/pattern/cmd` (run colon cmd on matching lines).
- **Visual Block**: `CTRL-V`, `I` (insert block), `A` (append block), `c` (change block), `C` (change to EOL), `r` (replace char), `>`, `<` (shift), `J` (join).
- **Read/Write**: `:r {file}` (insert file), `:0r {file}` (insert at top), `:[range]w {file}` (write to file), `:[range]w >>{file}` (append).
- **Format**: `gq{motion}` (format text), `gqap` (format paragraph).
- **Case**: `gu` (lowercase), `gU` (uppercase), `g~` (swap case), doubled for whole line (`guu`, `gUU`, `g~~`).
- **External Programs**: `!{motion}{program}` (filter through program), `:r !{cmd}` (read command output), `:w !{cmd}` (write to command input), `CTRL-L` (redraw screen).

## Exercises

### Exercise 1: Basic Macro Recording
- **Concept:** Recording a macro.
- **Task:** Start recording a macro into register `a`, go to the beginning of the line, insert `#include "`, go to the end of the line, append `"`, and stop recording.
- **Solution:**
```vim
qa0i#include "<Esc>$a"<Esc>jq
```

### Exercise 2: Playing Back a Macro
- **Concept:** Execute macro.
- **Task:** Execute the macro stored in register `a` exactly three times.
- **Solution:**
```vim
3@a
```

### Exercise 3: Repeat Last Macro
- **Concept:** Repeat last macro execution.
- **Task:** Execute the most recently used macro again.
- **Solution:**
```vim
@@
```

### Exercise 4: Edit a Macro
- **Concept:** Put register content.
- **Task:** Go to the end of the file, create an empty line below, and paste the contents of register `n` so you can edit the macro commands as text.
- **Solution:**
```vim
Go<Esc>"np
```

### Exercise 5: Save Edited Macro
- **Concept:** Yank to register.
- **Task:** From the start of the line containing your edited macro, yank the line back into register `n`, and delete the scratch line.
- **Solution:**
```vim
0"ny$dd
```

### Exercise 6: Append to a Macro
- **Concept:** Append to register.
- **Task:** Append a search for the word `word` to the existing macro in register `c`.
- **Solution:**
```vim
qC/word<Enter>q
```

### Exercise 7: Collect Lines into Register
- **Concept:** Append yank.
- **Task:** Yank the current line into register `a`, move down one line, and append the yank of that second line to register `a`.
- **Solution:**
```vim
"aYj"AY
```

### Exercise 8: Basic Substitution
- **Concept:** Substitute on current line.
- **Task:** Change the first occurrence of "Professor" to "Teacher" on the current line only.
- **Solution:**
```vim
:s/Professor/Teacher/<Enter>
```

### Exercise 9: Global Substitution
- **Concept:** Substitute all in file.
- **Task:** Change every occurrence of "Professor" to "Teacher" throughout the entire file.
- **Solution:**
```vim
:%s/Professor/Teacher/g<Enter>
```

### Exercise 10: Confirm Substitution
- **Concept:** Ask before substitute.
- **Task:** Substitute "Professor" with "Teacher" across the entire file, prompting for confirmation before each change.
- **Solution:**
```vim
:%s/Professor/Teacher/c<Enter>
```

### Exercise 11: Substitute at Start of Line
- **Concept:** Pattern match at line start.
- **Task:** Change the word "the" to "these" only when it appears at the very beginning of the current line.
- **Solution:**
```vim
:s/^the/these/<Enter>
```

### Exercise 12: Substitute with Different Delimiter
- **Concept:** Custom substitute delimiter.
- **Task:** Substitute "one/two" with "one or two" on the current line, using `+` as the delimiter instead of `/`.
- **Solution:**
```vim
:s+one/two+one or two+<Enter>
```

### Exercise 13: Line Range Substitute
- **Concept:** Absolute line range.
- **Task:** Substitute "this" with "that" globally on lines 1 through 5.
- **Solution:**
```vim
:1,5s/this/that/g<Enter>
```

### Exercise 14: Current to End Range
- **Concept:** Relative range.
- **Task:** Substitute the first occurrence of "yes" with "no" on every line from the current line to the end of the file.
- **Solution:**
```vim
:.,$s/yes/no/<Enter>
```

### Exercise 15: Search Pattern Range
- **Concept:** Range by search.
- **Task:** Substitute all occurrences of "grey" with "gray" in the lines between the previous line starting with "Chapter" and the next line starting with "Chapter".
- **Solution:**
```vim
:?^Chapter?,/^Chapter/s=grey=gray=g<Enter>
```

### Exercise 16: Range with Offsets
- **Concept:** Line offsets.
- **Task:** Prepare a colon command (do not execute it) that targets the range starting 3 lines below the cursor and ending 5 lines before the last line of the file.
- **Solution:**
```vim
:.+3,$-5
```

### Exercise 17: Range by Marks
- **Concept:** Marks range.
- **Task:** Prepare a colon command targeting the lines between mark `t` and mark `b`.
- **Solution:**
```vim
:'t,'b
```

### Exercise 18: Range by Visual Selection
- **Concept:** Visual range.
- **Task:** Visually select the current line and the next line, then start a colon command for that range.
- **Solution:**
```vim
vj:
```

### Exercise 19: Relative Line Count Range
- **Concept:** Count range.
- **Task:** Start a colon command that will apply to the current line and the next 4 lines (spanning 5 lines total) by typing a count before `:`.
- **Solution:**
```vim
5:
```

### Exercise 20: Global Command
- **Concept:** Execute on matched lines.
- **Task:** Globally change "foobar" to "barfoo" across the file, but only on lines that contain the pattern `//`. Use `+` as the global pattern delimiter.
- **Solution:**
```vim
:g+//+s/foobar/barfoo/g<Enter>
```

### Exercise 21: Block Insert
- **Concept:** Insert in block.
- **Task:** Enter visual block mode, select down 3 lines (4 lines total), and insert the string "main." at the left edge of the block on all lines.
- **Solution:**
```vim
<C-V>3jImain.<Esc>
```

### Exercise 22: Block Append to End
- **Concept:** Append to ragged block.
- **Task:** In visual block mode, select down 3 lines, extend the selection to the end of all lines using `$`, and append " XXX" to the end of each line.
- **Solution:**
```vim
<C-V>3j$A XXX<Esc>
```

### Exercise 23: Block Change
- **Concept:** Change block.
- **Task:** In visual block mode, select to the end of the current word, change the block text to "_LONG_", and apply it to all selected lines.
- **Solution:**
```vim
<C-V>ec_LONG_<Esc>
```

### Exercise 24: Block Replace Character
- **Concept:** Fill block.
- **Task:** In visual block mode, select down 3 lines and to the end of the word, then replace all characters in the block with 'x'.
- **Solution:**
```vim
<C-V>3jerx
```

### Exercise 25: Block Shift Right
- **Concept:** Shift block.
- **Task:** In visual block mode, select down 3 lines and to the end of the word, then shift the block right by one shiftwidth.
- **Solution:**
```vim
<C-V>3je>
```

### Exercise 26: Block Join
- **Concept:** Join block.
- **Task:** In visual block mode, select down 3 lines, then join all selected lines into a single line.
- **Solution:**
```vim
<C-V>3jJ
```

### Exercise 27: Read File Below Cursor
- **Concept:** Read file.
- **Task:** Read the contents of a file named "patch" and insert them below the current cursor line.
- **Solution:**
```vim
:read patch<Enter>
```

### Exercise 28: Read File at Top
- **Concept:** Read at line 0.
- **Task:** Read the contents of the file "patch" and insert them above the very first line of the current file.
- **Solution:**
```vim
:0read patch<Enter>
```

### Exercise 29: Write Range
- **Concept:** Write partial file.
- **Task:** Write the lines from the cursor to the end of the file into a new file named "tempo".
- **Solution:**
```vim
:.,$write tempo<Enter>
```

### Exercise 30: Append Range to File
- **Concept:** Append write.
- **Task:** Append the current line to the end of an existing file named "collection".
- **Solution:**
```vim
:.write >>collection<Enter>
```

### Exercise 31: Format Paragraph
- **Concept:** Format text object.
- **Task:** Format the current paragraph to wrap lines according to the `textwidth` setting.
- **Solution:**
```vim
gqap
```

### Exercise 32: Format Whole File
- **Concept:** Format with motion.
- **Task:** Go to the first line and format the entire file through to the last line.
- **Solution:**
```vim
gggqG
```

### Exercise 33: Format Two Lines
- **Concept:** Format lines.
- **Task:** Format the current line and the one below it.
- **Solution:**
```vim
gqj
```

### Exercise 34: Uppercase Word
- **Concept:** Case change motion.
- **Task:** Make all characters in the current word uppercase.
- **Solution:**
```vim
gUw
```

### Exercise 35: Swap Case Line
- **Concept:** Case change whole line.
- **Task:** Swap the case of every character on the entire current line.
- **Solution:**
```vim
g~~
```

### Exercise 36: Lowercase Line
- **Concept:** Case change line.
- **Task:** Make all characters on the entire current line lowercase.
- **Solution:**
```vim
guu
```

### Exercise 37: Filter Lines Through External Program
- **Concept:** Filter through external program.
- **Task:** Use a filter command to pass the lines from the current line down to line 5 through the external `sort` program.
- **Solution:**
```vim
!5Gsort<Enter>
```

### Exercise 38: Replace Line With Command Output
- **Concept:** Filter current line.
- **Task:** Replace the current line with the output of the external `date` command.
- **Solution:**
```vim
!!date<Enter>
```

### Exercise 39: Read Command Output
- **Concept:** Read from external command.
- **Task:** Read the output of the external `ls` command and insert it below the current cursor line.
- **Solution:**
```vim
:read !ls<Enter>
```

### Exercise 40: Write to Command
- **Concept:** Write to external command.
- **Task:** Send the entire current file to the external `wc` command to count words, lines, and characters, without writing to a file on disk.
- **Solution:**
```vim
:write !wc<Enter>
```

### Exercise 41: Redraw Screen
- **Concept:** Redraw.
- **Task:** Redraw the screen to clear any messed up display artifacts caused by an external program.
- **Solution:**
```vim
<C-L>
```
