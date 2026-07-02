# Chapter 28: Folding — Practice Worksheet

## Introduction
Folding allows you to display a section of text (such as a paragraph, function, or block of code) as a single line, providing an overview of your file's structure. The text remains unchanged in the buffer, but folding affects how the lines are displayed on the screen.

## Quick Reference
- `zf{motion}`: Create a manual fold
- `zo`: Open a fold
- `zc`: Close a fold
- `zr`: Reduce folding (open one level)
- `zm`: Fold more (close one level)
- `zR`: Open all nested folds
- `zM`: Close all nested folds
- `zn`: Disable folding completely
- `zN`: Bring back folding
- `zi`: Toggle folding on and off
- `zd`: Delete fold at the cursor
- `zD`: Delete all nested folds at the cursor
- `zO`: Open all nested folds at the cursor
- `zC`: Close all nested folds at the cursor
- `:set foldmethod={method}`: Change the method used for folding (manual, indent, marker, syntax, expr, diff)
- `:mkview` / `:loadview`: Save and restore fold settings

## Exercises

### Exercise 1: Create a Manual Fold for a Paragraph
**Concept:** Manual folding with text objects
**Task:** Place your cursor in a paragraph and fold it into a single line.
**Solution:**
```vim
zfap
```

### Exercise 2: Open a Closed Fold
**Concept:** Opening folds
**Task:** Open the fold your cursor is currently resting on.
**Solution:**
```vim
zo
```

### Exercise 3: Close an Open Fold
**Concept:** Closing folds
**Task:** Close the fold that contains the cursor.
**Solution:**
```vim
zc
```

### Exercise 4: Create a Fold with a Motion
**Concept:** Manual fold creation with motions
**Task:** Create a fold containing the current line and the next 3 lines.
**Solution:**
```vim
zf3j
```

### Exercise 5: Create a Fold from Visual Selection
**Concept:** Folding selected text
**Task:** Select the current line and the two lines below it, then fold them.
**Solution:**
```vim
Vjjzf
```

### Exercise 6: Reduce Folding
**Concept:** Opening nested folds layer by layer
**Task:** Open one level of all nested folds across the entire file.
**Solution:**
```vim
zr
```

### Exercise 7: Fold More
**Concept:** Closing nested folds layer by layer
**Task:** Close one level of all nested folds across the entire file.
**Solution:**
```vim
zm
```

### Exercise 8: Open All Folds
**Concept:** Fully expanding all folds
**Task:** Open every single fold in the file, no matter how deep they are nested.
**Solution:**
```vim
zR
```

### Exercise 9: Close All Folds
**Concept:** Fully collapsing all folds
**Task:** Close every single fold in the file down to the highest level.
**Solution:**
```vim
zM
```

### Exercise 10: Disable Folding
**Concept:** Temporarily viewing all text without losing folds
**Task:** Quickly disable all folding so all text is visible.
**Solution:**
```vim
zn
```

### Exercise 11: Re-enable Folding
**Concept:** Restoring disabled folds
**Task:** Bring back the folding state exactly as it was before it was disabled.
**Solution:**
```vim
zN
```

### Exercise 12: Toggle Folding
**Concept:** Quickly flipping between folded and unfolded states
**Task:** Toggle folding on or off.
**Solution:**
```vim
zi
```

### Exercise 13: Move Over a Fold
**Concept:** Navigation with folds
**Task:** Move the cursor down across a folded block (it behaves as a single line).
**Solution:**
```vim
j
```

### Exercise 14: Delete a Folded Block
**Concept:** Manipulating folds
**Task:** Delete an entire closed fold (and all the text inside it).
**Solution:**
```vim
dd
```

### Exercise 15: Yank a Folded Block
**Concept:** Copying folds
**Task:** Yank an entire closed fold to memory.
**Solution:**
```vim
yy
```

### Exercise 16: Put a Folded Block
**Concept:** Pasting folds
**Task:** Paste a previously yanked or deleted fold below the current line.
**Solution:**
```vim
p
```

### Exercise 17: Show the Fold Column
**Concept:** Visualizing folds in the UI
**Task:** Add a 4-character wide column on the left side of the window to indicate where folds are.
**Solution:**
```vim
:set foldcolumn=4<CR>
```

### Exercise 18: Open All Folds Recursively at Cursor
**Concept:** Deeply opening specific folds
**Task:** Open the fold under the cursor and all folds nested inside it.
**Solution:**
```vim
zO
```

### Exercise 19: Close All Folds Recursively at Cursor
**Concept:** Deeply closing specific folds
**Task:** Close the fold under the cursor and all nested folds inside it.
**Solution:**
```vim
zC
```

### Exercise 20: Delete a Single Fold
**Concept:** Removing manual folds
**Task:** Remove the fold definition at the cursor (without deleting the text).
**Solution:**
```vim
zd
```

### Exercise 21: Delete All Folds Recursively
**Concept:** Deeply removing manual folds
**Task:** Remove the fold definition at the cursor and all nested fold definitions inside it.
**Solution:**
```vim
zD
```

### Exercise 22: Auto-Open Folds on All Commands
**Concept:** Customizing fold behavior
**Task:** Configure Vim so that moving onto a closed fold with any command automatically opens it.
**Solution:**
```vim
:set foldopen=all<CR>
```

### Exercise 23: Restore Default Auto-Open Behavior
**Concept:** Customizing fold behavior
**Task:** Restore the `foldopen` setting back to its default value.
**Solution:**
```vim
:set foldopen&<CR>
```

### Exercise 24: Auto-Close Folds When Leaving
**Concept:** Customizing fold behavior
**Task:** Configure Vim so that folds automatically close when the cursor moves out of them.
**Solution:**
```vim
:set foldclose=all<CR>
```

### Exercise 25: Save the View State
**Concept:** Persisting manual folds
**Task:** Save the current state of folds (and other view settings) for the current file.
**Solution:**
```vim
:mkview<CR>
```

### Exercise 26: Restore the View State
**Concept:** Restoring manual folds
**Task:** Load a previously saved view state for the current file.
**Solution:**
```vim
:loadview<CR>
```

### Exercise 27: Save a Numbered View
**Concept:** Managing multiple view states
**Task:** Save the current view state into the third view slot.
**Solution:**
```vim
:mkview 3<CR>
```

### Exercise 28: Load a Numbered View
**Concept:** Loading multiple view states
**Task:** Load the view state from the second view slot.
**Solution:**
```vim
:loadview 2<CR>
```

### Exercise 29: Use Indent Folding
**Concept:** Automated folding methods
**Task:** Change the folding method so that lines with the same indent level are grouped into folds.
**Solution:**
```vim
:set foldmethod=indent<CR>
```

### Exercise 30: Set the Global Fold Level
**Concept:** Configuring indent folding depth
**Task:** Set the global fold level to 3, so folds with an indent of three shiftwidths or more will be closed.
**Solution:**
```vim
:set foldlevel=3<CR>
```

### Exercise 31: Use Marker Folding
**Concept:** Folding based on text markers
**Task:** Change the folding method to use structural markers embedded in the text.
**Solution:**
```vim
:set foldmethod=marker<CR>
```

### Exercise 32: Use Syntax Folding
**Concept:** Language-aware folding
**Task:** Change the folding method to rely on the active syntax highlighting definitions.
**Solution:**
```vim
:set foldmethod=syntax<CR>
```

### Exercise 33: Use Expression Folding
**Concept:** Custom functional folding
**Task:** Change the folding method to allow a custom expression to compute the fold level of each line.
**Solution:**
```vim
:set foldmethod=expr<CR>
```

### Exercise 34: Diff Folding for Unchanged Lines
**Concept:** Folding context in diffs
**Task:** In a split window comparing two files, configure diff mode to fold unchanged lines (context level 1).
**Solution:**
```vim
:setlocal diff foldmethod=diff scrollbind nowrap foldlevel=1<CR>
```
