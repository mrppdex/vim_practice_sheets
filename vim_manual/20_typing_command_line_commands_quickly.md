# Chapter 20: Typing command-line commands quickly — Practice Worksheet

## Introduction
Vim provides a powerful set of tools to make entering command-line commands (colon commands and searches) fast and efficient. Command-line mode allows you to edit your commands before execution, recall previous commands from history, abbreviate long commands, and take advantage of advanced, context-sensitive tab completion. For complex edits, Vim even offers a dedicated command-line window where you can use Normal mode commands to modify your history.

## Quick Reference

| Key(s) / Command | Action |
| :--- | :--- |
| `<BS>` | Delete the character before the cursor |
| `<Left>` / `<Right>` | Move cursor one character left/right |
| `<S-Left>` / `<S-Right>` | Move cursor one word left/right (or `CTRL-Left` / `CTRL-Right`) |
| `CTRL-B` / `<Home>` | Move cursor to the beginning of the command line |
| `CTRL-E` / `<End>` | Move cursor to the end of the command line |
| `CTRL-W` | Delete the word before the cursor |
| `CTRL-U` | Remove all text from the command line |
| `<Insert>` | Toggle between inserting and replacing (overstrike) characters |
| `<Esc>` / `CTRL-C` | Cancel the command line without executing |
| `<Tab>` | Autocomplete the word before the cursor |
| `CTRL-P` / `CTRL-N` | Cycle through completion matches backwards/forwards (or History backwards/forwards ignoring prefix) |
| `CTRL-D` | List all possible matches for completion |
| `CTRL-L` | Complete word to the longest unambiguous string |
| `<Up>` / `<Down>` | Recall older/newer command lines from history (filtered by typed prefix) |
| `:history` | View the history of colon (`:`) commands |
| `:history /` | View the search history (`/` or `?`) |
| `q:` | Open the command-line window |

## Exercises

### Exercise 1: Enter Command Line Mode
**Concept:** Pressing `:` or `/` puts the cursor at the bottom of the screen.
**Task:** Enter command-line mode for a colon command.
**Solution:**
```vim
:
```

### Exercise 2: Basic Deletion
**Concept:** The `<BS>` key erases the character before the cursor.
**Task:** Start typing `:substitut`, realize it's wrong, and delete the last 3 characters.
**Solution:**
```vim
:substitut<BS><BS><BS>
```

### Exercise 3: Moving Cursor Left
**Concept:** You can move the cursor left to correct mistakes without deleting text.
**Task:** You typed `:s/col/pig/`. Move the cursor left to correct `col` to `cow`.
**Solution:**
```vim
:s/col/pig/<Left><Left><Left><Left><Left><BS>w
```

### Exercise 4: Moving Cursor Right
**Concept:** Move the cursor right with `<Right>`.
**Task:** After making the correction to `cow`, move the cursor right by 2 characters.
**Solution:**
```vim
<Right><Right>
```

### Exercise 5: Executing from the Middle of a Line
**Concept:** You can press `<Enter>` to execute a command even if the cursor is not at the end of the line.
**Task:** With the cursor in the middle of `:s/cow/pig/`, execute the command.
**Solution:**
```vim
<Enter>
```

### Exercise 6: Moving Word Left
**Concept:** Use `CTRL-Left` or `Shift-Left` to move one word left.
**Task:** Move the cursor one word left in the command line.
**Solution:**
```vim
<S-Left>
```

### Exercise 7: Moving Word Right
**Concept:** Use `CTRL-Right` or `Shift-Right` to move one word right.
**Task:** Move the cursor one word right in the command line.
**Solution:**
```vim
<S-Right>
```

### Exercise 8: Move to Beginning of Command Line
**Concept:** `CTRL-B` or `<Home>` moves to the beginning of the command line.
**Task:** Move to the start of the command line.
**Solution:**
```vim
<C-B>
```

### Exercise 9: Move to End of Command Line
**Concept:** `CTRL-E` or `<End>` moves to the end of the command line.
**Task:** Move to the end of the command line.
**Solution:**
```vim
<C-E>
```

### Exercise 10: Deleting a Whole Word
**Concept:** `CTRL-W` deletes the word before the cursor.
**Task:** Delete the word before the cursor in the command line.
**Solution:**
```vim
<C-W>
```

### Exercise 11: Clearing the Command Line
**Concept:** `CTRL-U` removes all text in the command line, allowing you to start over.
**Task:** Clear all text from the current command line.
**Solution:**
```vim
<C-U>
```

### Exercise 12: Toggling Overstrike Mode
**Concept:** `<Insert>` toggles between inserting characters and replacing them (overstrike mode).
**Task:** Toggle to overstrike mode and type "great" to overwrite existing text.
**Solution:**
```vim
<Insert>great
```

### Exercise 13: Cancelling with Esc
**Concept:** `<Esc>` cancels the command line without executing it.
**Task:** Cancel the current command line using the universal "get out" key.
**Solution:**
```vim
<Esc>
```

### Exercise 14: Cancelling with CTRL-C
**Concept:** `CTRL-C` also cancels the command, and works regardless of Vi compatibility options.
**Task:** Cancel the current command line using the Control key combination.
**Solution:**
```vim
<C-C>
```

### Exercise 15: Cancelling with Backspace
**Concept:** Pressing `<BS>` at the start of an empty command line cancels it.
**Task:** Start a colon command, then cancel it using the backspace key.
**Solution:**
```vim
:<BS>
```

### Exercise 16: Command Abbreviations
**Concept:** Colon commands can be abbreviated to their shortest unambiguous form.
**Task:** Type the shortest abbreviation for the `:substitute` command.
**Solution:**
```vim
:s
```

### Exercise 17: Command Abbreviations (Set)
**Concept:** Some short abbreviations are ambiguous. For example, `:s` is `:substitute`, so `:set` needs more letters.
**Task:** Type the shortest abbreviation for the `:set` command.
**Solution:**
```vim
:se
```

### Exercise 18: Short Option Names
**Concept:** Many options have a single short name that works.
**Task:** Use the short option name to set `autoindent`.
**Solution:**
```vim
:set ai
```

### Exercise 19: File Name Completion
**Concept:** Pressing `<Tab>` completes words (like file names) before the cursor.
**Task:** Start typing `:edit b` and use completion to finish the file name.
**Solution:**
```vim
:edit b<Tab>
```

### Exercise 20: Cycling Through Matches
**Concept:** If there are multiple matches, Vim beeps and uses the first. Press `<Tab>` again to see the next match.
**Task:** Start typing `:edit i` (where there are multiple matches) and select the second match.
**Solution:**
```vim
:edit i<Tab><Tab>
```

### Exercise 21: Returning to Original Text
**Concept:** Pressing `<Tab>` on the last matching entry cycles back to what you originally typed.
**Task:** Cycle past the last match of `:edit i` back to your original input.
**Solution:**
```vim
:edit i<Tab><Tab><Tab>
```

### Exercise 22: Cycling Backwards
**Concept:** `CTRL-P` cycles through completion matches in the opposite direction.
**Task:** After pressing `<Tab>` to see the first match, go back to the previous match in the list.
**Solution:**
```vim
<C-P>
```

### Exercise 23: Context-Sensitive Completion
**Concept:** Vim completion knows what context you are in.
**Task:** Type `:set i` and use completion to autocomplete an option name, not a file.
**Solution:**
```vim
:set i<Tab>
```

### Exercise 24: Completing Option Values
**Concept:** Pressing `<Tab>` after an option's `=` inserts the old value of the option so you can edit it.
**Task:** Complete the current value of the `iskeyword` option for editing.
**Solution:**
```vim
:set iskeyword=<Tab>
```

### Exercise 25: Listing Matches
**Concept:** `CTRL-D` lists all possible matches for the current word, then returns you to the prompt.
**Task:** List all options that match `:set is`.
**Solution:**
```vim
:set is<C-D>
```

### Exercise 26: Matching Short Option Names
**Concept:** `CTRL-D` will also list long options that match if you typed their short name.
**Task:** List matches for `:set is` and observe that `incsearch` is included (its short name is `is`).
**Solution:**
```vim
:set is<C-D>
```

### Exercise 27: Longest Unambiguous String Completion
**Concept:** `CTRL-L` completes the word to the longest unambiguous string across all matches.
**Task:** Use the Control key to complete `:edit i` to the longest string common to all matches (e.g. `info`).
**Solution:**
```vim
:edit i<C-L>
```

### Exercise 28: Command History Recall (Previous)
**Concept:** The `<Up>` key recalls older command lines.
**Task:** Recall the most recent colon command from history.
**Solution:**
```vim
:<Up>
```

### Exercise 29: Command History Recall (Next)
**Concept:** The `<Down>` key takes you back to newer commands in the history.
**Task:** After recalling an older command, move forward to a newer command.
**Solution:**
```vim
<Down>
```

### Exercise 30: Filtered History Recall
**Concept:** Typing text before pressing `<Up>` filters the history to only show lines starting with that text.
**Task:** Recall the last `:set` command by typing `se` and searching history.
**Solution:**
```vim
:se<Up>
```

### Exercise 31: Unfiltered History Recall
**Concept:** `CTRL-P` acts like `<Up>` but ignores whatever text you have already typed, showing strict history.
**Task:** Recall the previous history item regardless of the current typed text.
**Solution:**
```vim
<C-P>
```

### Exercise 32: Viewing Command History
**Concept:** The `:history` command displays all the lines in the command-line history.
**Task:** View the history of colon commands.
**Solution:**
```vim
:history<Enter>
```

### Exercise 33: Viewing Search History
**Concept:** The `:history /` command displays the search history.
**Task:** View the search history.
**Solution:**
```vim
:history /<Enter>
```

### Exercise 34: Opening the Command Line Window
**Concept:** Typing `q:` opens a small window containing the command-line history, allowing Normal mode editing.
**Task:** Open the command line window.
**Solution:**
```vim
q:
```

### Exercise 35: Executing from the Command Line Window
**Concept:** Pressing `<Enter>` on any line in the command line window executes it and closes the window.
**Task:** Execute the command under the cursor in the command line window.
**Solution:**
```vim
<Enter>
```
