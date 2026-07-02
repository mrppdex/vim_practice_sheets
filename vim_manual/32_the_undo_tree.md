# Chapter 32: The undo tree — Practice Worksheet

## Introduction
Vim provides a powerful multi-level undo system that is actually an undo tree. When you undo changes and make new ones, Vim does not discard your previous undone changes; instead, it creates branches in the undo tree. This allows you to navigate back to any state your text was in. This worksheet contains exercises to help you master branching, time travelling, and navigating the undo tree in Vim.

## Quick Reference
| Command | Description |
|---|---|
| `u` | Undo a change (goes up the current branch). |
| `CTRL-R` | Redo a change (goes down the current branch). |
| `:earlier {count}f` | Undo up to a previous file write. |
| `:later {count}f` | Redo up to a later file write. |
| `:undolist` | List the leaves of all branches in the undo tree. |
| `:undo {N}` | Jump to a specific change number `N`. |
| `g-` | Move back in time (chronological undo, across branches). |
| `g+` | Move forward in time (chronological redo, across branches). |
| `:earlier {time}` | Go back in time (`s` for seconds, `m` for mins, `h` for hours, `d` for days). |
| `:later {time}` | Go forward in time (`s`, `m`, `h`, `d`). |
| `:echo undotree()` | Function that returns detailed information about the undo tree. |

## Exercises

### Exercise 1: Basic Undo
**Concept:** Single level undo
**Task:** Make a change in normal mode (e.g., delete a word) and then undo it.
**Solution:**
```vim
u
```

### Exercise 2: Basic Redo
**Concept:** Redoing an undone change
**Task:** After undoing a change, redo it.
**Solution:**
```vim
<C-R>
```

### Exercise 3: Multiple Undos
**Concept:** Multi-level undo
**Task:** Undo three consecutive changes at once.
**Solution:**
```vim
3u
```

### Exercise 4: Multiple Redos
**Concept:** Multi-level redo
**Task:** Redo two consecutive undone changes at once.
**Solution:**
```vim
2<C-R>
```

### Exercise 5: Creating a Branch
**Concept:** Branching the undo tree
**Task:** Make a change, undo it, and then make a *new* change. This implicitly creates an undo branch.
**Solution:**
```vim
cwnew_word<Esc>
u
cwanother_word<Esc>
```

### Exercise 6: Undoing to a File Write
**Concept:** File write navigation (`:earlier 1f`)
**Task:** You've made a mess since the last time you saved. Revert the buffer back to the state of the last file write.
**Solution:**
```vim
:earlier 1f<CR>
```

### Exercise 7: Going Back Multiple Writes
**Concept:** File write navigation with counts
**Task:** Revert the buffer back to the state it was in three file writes ago.
**Solution:**
```vim
:earlier 3f<CR>
```

### Exercise 8: Redoing to a File Write
**Concept:** Moving forward to file writes (`:later 1f`)
**Task:** You went back to a file write, but changed your mind. Move forward to the next file write state.
**Solution:**
```vim
:later 1f<CR>
```

### Exercise 9: Fast Forward Multiple Writes
**Concept:** Moving forward multiple writes
**Task:** Move forward across two file writes in the undo history.
**Solution:**
```vim
:later 2f<CR>
```

### Exercise 10: Viewing Undo Branches
**Concept:** Listing undo branches
**Task:** View the list of all leaves in your current undo tree to see where you can jump.
**Solution:**
```vim
:undolist<CR>
```

### Exercise 11: Jumping to a Specific Change
**Concept:** Numbered changes (`:undo`)
**Task:** Jump directly to the state below change number `2` in the undo tree.
**Solution:**
```vim
:undo 2<CR>
```

### Exercise 12: Jumping to a Later Change
**Concept:** Targeted redo using change numbers
**Task:** Assuming change number `5` is a leaf on another branch, jump directly to it.
**Solution:**
```vim
:undo 5<CR>
```

### Exercise 13: Chronological Undo
**Concept:** Moving back in time (`g-`)
**Task:** Undo to the state the text was in chronologically before the current one, ignoring branches.
**Solution:**
```vim
g-
```

### Exercise 14: Chronological Redo
**Concept:** Moving forward in time (`g+`)
**Task:** Move forward to the state the text was in chronologically after the current one, crossing branches if necessary.
**Solution:**
```vim
g+
```

### Exercise 15: Repeated Chronological Undo
**Concept:** Moving back in time with counts
**Task:** Move back chronologically across 4 text states.
**Solution:**
```vim
4g-
```

### Exercise 16: Repeated Chronological Redo
**Concept:** Moving forward in time with counts
**Task:** Move forward chronologically across 3 text states.
**Solution:**
```vim
3g+
```

### Exercise 17: Time Travel (Seconds)
**Concept:** Time-based undo (`:earlier`)
**Task:** Revert the text to how it looked exactly 15 seconds ago.
**Solution:**
```vim
:earlier 15s<CR>
```

### Exercise 18: Time Travel Forward (Seconds)
**Concept:** Time-based redo (`:later`)
**Task:** Move forward in time by 30 seconds.
**Solution:**
```vim
:later 30s<CR>
```

### Exercise 19: Time Travel (Minutes)
**Concept:** Time-based undo using minutes
**Task:** Revert the text to how it looked 5 minutes ago.
**Solution:**
```vim
:earlier 5m<CR>
```

### Exercise 20: Time Travel Forward (Minutes)
**Concept:** Time-based redo using minutes
**Task:** Move forward in time by 2 minutes.
**Solution:**
```vim
:later 2m<CR>
```

### Exercise 21: Time Travel (Hours)
**Concept:** Time-based undo using hours
**Task:** You realize a refactor from this morning was bad. Revert the file to how it looked 3 hours ago.
**Solution:**
```vim
:earlier 3h<CR>
```

### Exercise 22: Time Travel Forward (Hours)
**Concept:** Time-based redo using hours
**Task:** Move forward in time by 1 hour.
**Solution:**
```vim
:later 1h<CR>
```

### Exercise 23: Time Travel (Days)
**Concept:** Time-based undo using days
**Task:** Revert the text to how it looked 2 days ago (requires persistent undo to be enabled).
**Solution:**
```vim
:earlier 2d<CR>
```

### Exercise 24: Time Travel Forward (Days)
**Concept:** Time-based redo using days
**Task:** Move forward in time by 1 day.
**Solution:**
```vim
:later 1d<CR>
```

### Exercise 25: The Ultimate Revert
**Concept:** Going all the way back
**Task:** Use a time-based command to go as far back into the past as possible (e.g., 100 days).
**Solution:**
```vim
:earlier 100d<CR>
```

### Exercise 26: Exploring the Undo Tree Function
**Concept:** Using `undotree()`
**Task:** Echo the raw dictionary returned by the `undotree()` function to see detailed branch data.
**Solution:**
```vim
:echo undotree()<CR>
```

### Exercise 27: Finding a Lost Branch
**Concept:** Combining `:undolist` and `:undo`
**Task:** List the branches using `:undolist`, find the leaf with change number 4, and jump to it.
**Solution:**
```vim
:undolist<CR>
:undo 4<CR>
```

### Exercise 28: Differentiating `u` and `g-`
**Concept:** Branch logic vs Chronological logic
**Task:** You have made a change, undone it, and made a new change. Now, go back to the *undone* change state using the chronological command.
**Solution:**
```vim
g-
```

### Exercise 29: Differentiating `<C-R>` and `g+`
**Concept:** Redo vs Chronological Redo
**Task:** You are deep in the past chronologically and want to step forward through every single change you made, even the ones in alternate branches. What command do you spam?
**Solution:**
```vim
g+
```

### Exercise 30: Read Undo Persistence Documentation
**Concept:** Persistent undo
**Task:** Open the help file explaining how to save undo information to a file so it survives restarting Vim.
**Solution:**
```vim
:help undo-persistence<CR>
```

### Exercise 31: Fast Forward to Present
**Concept:** Return to the newest state
**Task:** You travelled back 10 days using `:earlier 10d`. Now, travel all the way back to the present moment using a large time jump.
**Solution:**
```vim
:later 100d<CR>
```

### Exercise 32: Precise Undo Navigation
**Concept:** Explicit change jumps
**Task:** After looking at `:undolist`, you see change `14`. Execute the command to jump to the state of change 14.
**Solution:**
```vim
:undo 14<CR>
```
