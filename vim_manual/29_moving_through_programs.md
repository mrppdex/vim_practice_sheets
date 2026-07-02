# Chapter 29: Moving through programs — Practice Worksheet
## Introduction
This worksheet provides practical exercises to master Vim's capabilities for moving through programs. It covers using tags to jump to definitions, utilizing the preview window, navigating through structured code blocks, and finding global or local identifiers.

## Quick Reference
- `ctags` : Generate a tags file
- `CTRL-]` : Jump to tag under cursor
- `CTRL-T` : Go to preceding tag in tag stack
- `:tags` : Show tag stack
- `:stag` / `CTRL-W ]` : Split window and jump to tag
- `:tnext` / `:tselect` : Manage multiple tag matches
- `:ptag` / `CTRL-W }` : Open preview window
- `:pclose` : Close preview window
- `%` : Jump between `#if`, `#else`, `#endif`
- `[[`, `][`, `[{`, `]}` : Move through `{}` blocks
- `[m`, `]m` : Move through methods
- `[(`, `])` : Move through `()` blocks
- `[/`, `]/` : Move through `/* */` comments
- `[I`, `[D` : Find global identifiers and macros
- `gD`, `gd` : Find global and local identifiers in the file

## Exercises

### Exercise 1: Generate Tags File
**Concept:** `ctags` is an external program used to generate a list of tags for a project, which Vim can use to jump to definitions.
**Task:** Generate a tags file for all C files in the current directory.
**Solution:**
```vim
!ctags *.c
```

### Exercise 2: Jump to a Specific Tag
**Concept:** The `:tag` command jumps directly to the definition of a specified identifier.
**Task:** Jump to the definition of the function `startlist`.
**Solution:**
```vim
:tag startlist<CR>
```

### Exercise 3: Jump to Tag Under Cursor
**Concept:** `CTRL-]` jumps to the tag of the word that is currently under the cursor.
**Task:** Place your cursor on a function call and jump to its definition.
**Solution:**
```vim
<C-]>
```

### Exercise 4: View the Tag Stack
**Concept:** Vim keeps track of the tags you have traversed. You can view this list using the `:tags` command.
**Task:** Display the list of tags you have jumped through.
**Solution:**
```vim
:tags<CR>
```

### Exercise 5: Jump Back in Tag Stack
**Concept:** `CTRL-T` takes you back to the preceding tag in the tag stack.
**Task:** After jumping to a tag, jump back to where you came from.
**Solution:**
```vim
<C-T>
```

### Exercise 6: Jump Forward in Tag Stack
**Concept:** The `:tag` command (without arguments) moves you forward in the tag stack.
**Task:** Move forward to the next tag in the stack.
**Solution:**
```vim
:tag<CR>
```

### Exercise 7: Jump Back Multiple Tags
**Concept:** `CTRL-T` accepts a count argument to jump back multiple steps at once.
**Task:** Jump back 3 steps in the tag stack.
**Solution:**
```vim
3<C-T>
```

### Exercise 8: Split Window and Jump to Tag
**Concept:** The `:stag` command splits the window and jumps to the specified tag in the new window.
**Task:** Split the window and jump to the tag `write_line`.
**Solution:**
```vim
:stag write_line<CR>
```

### Exercise 9: Split Window and Jump to Tag Under Cursor
**Concept:** `CTRL-W ]` splits the current window and jumps to the tag of the word under the cursor.
**Task:** Place your cursor on a function call, split the window, and jump to its definition.
**Solution:**
```vim
<C-W>]
```

### Exercise 10: Configure Tags Search Path
**Concept:** The `tags` option determines where Vim looks for tags files.
**Task:** Set Vim to search for tags in the current directory and all subdirectories.
**Solution:**
```vim
:set tags=./tags,./**/tags<CR>
```

### Exercise 11: Jump to Next Matching Tag
**Concept:** When a tag has multiple matches, `:tnext` jumps to the next match.
**Task:** Jump to the next match for the current tag.
**Solution:**
```vim
:tnext<CR>
```

### Exercise 12: Select from Multiple Tag Matches
**Concept:** `:tselect` presents a list of all matches for a tag, allowing you to choose which one to jump to.
**Task:** Display a list of all matches for the tag `mch_init` and prompt for a selection.
**Solution:**
```vim
:tselect mch_init<CR>
```

### Exercise 13: Go to First Matching Tag
**Concept:** `:tfirst` goes to the first match in a list of multiple tag matches.
**Task:** Jump to the first match for the current tag.
**Solution:**
```vim
:tfirst<CR>
```

### Exercise 14: Go to Last Matching Tag
**Concept:** `:tlast` goes to the last match in a list of multiple tag matches.
**Task:** Jump to the last match for the current tag.
**Solution:**
```vim
:tlast<CR>
```

### Exercise 15: Tag Name Completion
**Concept:** You can use `<Tab>` to autocomplete tag names in the command line.
**Task:** Start typing a tag name `:tag write_` and use completion to find the full name.
**Solution:**
```vim
:tag write_<Tab>
```

### Exercise 16: Use Pattern to Find a Tag
**Concept:** Prefixing a tag search with `/` tells Vim to use a pattern rather than a literal tag name.
**Task:** Search for any tag containing the word `block`.
**Solution:**
```vim
:tag /block<CR>
```

### Exercise 17: Open Preview Window for a Tag
**Concept:** The preview window lets you see a function definition without leaving your current context using `:ptag`.
**Task:** Open a preview window showing the definition of `write_char`.
**Solution:**
```vim
:ptag write_char<CR>
```

### Exercise 18: Preview Tag Under Cursor
**Concept:** `CTRL-W }` opens the tag for the word under the cursor in the preview window.
**Task:** Place your cursor on a function call and view its definition in the preview window.
**Solution:**
```vim
<C-W>}
```

### Exercise 19: Close the Preview Window
**Concept:** The `:pclose` command closes the preview window.
**Task:** Close the currently open preview window.
**Solution:**
```vim
:pclose<CR>
```

### Exercise 20: Edit a File in the Preview Window
**Concept:** `:pedit` edits a specific file in the preview window.
**Task:** Open the header file `defs.h` in the preview window.
**Solution:**
```vim
:pedit defs.h<CR>
```

### Exercise 21: Search and Preview Included Files
**Concept:** `:psearch` finds a word in the current and included files, displaying the match in the preview window.
**Task:** Search for the `popen` function prototype in included files and preview it.
**Solution:**
```vim
:psearch popen<CR>
```

### Exercise 22: Jump Between Preprocessor Directives
**Concept:** The `%` command jumps between matching `#ifdef`, `#else`, and `#endif` constructs.
**Task:** Place your cursor on an `#ifdef` and jump to its corresponding `#else` or `#endif`.
**Solution:**
```vim
%
```

### Exercise 23: Jump to Start of `#if` Block
**Concept:** The `[#` command moves backwards to the start of the current `#if` or `#ifdef` block.
**Task:** From inside a preprocessor block, jump back to the `#if` that started it.
**Solution:**
```vim
[#
```

### Exercise 24: Jump to Next `#else` or `#endif`
**Concept:** The `]#` command moves forward to the next `#else` or `#endif`.
**Task:** From inside an `#if` block, skip ahead to the `#else` or `#endif`.
**Solution:**
```vim
]#
```

### Exercise 25: Move to Start of Outer Block
**Concept:** The `[[` command moves to the start of the outer `{}` block (assuming `{` is in the first column).
**Task:** Jump back to the opening brace of the current function.
**Solution:**
```vim
[[
```

### Exercise 26: Move to End of Outer Block
**Concept:** The `][` command moves to the end of the outer `{}` block.
**Task:** Jump forward to the closing brace of the current function.
**Solution:**
```vim
][
```

### Exercise 27: Move to Start of Current Block
**Concept:** The `[{` command moves backward to the start of the current, possibly nested `{}` block.
**Task:** From inside a `for` loop, jump back to the opening `{` of the loop block.
**Solution:**
```vim
[{
```

### Exercise 28: Move to End of Current Block
**Concept:** The `]}` command moves forward to the end of the current `{}` block.
**Task:** Jump forward to the closing `}` of the current nested block.
**Solution:**
```vim
]}
```

### Exercise 29: Move to Previous Method Start
**Concept:** For object-oriented languages like C++ or Java, `[m` finds the previous start of a method.
**Task:** Jump backwards to the start of the current or previous method.
**Solution:**
```vim
[m
```

### Exercise 30: Move to Next Method Start
**Concept:** The `]m` command finds the next start of a method.
**Task:** Jump forward to the start of the next method.
**Solution:**
```vim
]m
```

### Exercise 31: Move Backwards to End of Function
**Concept:** The `[]` command moves backward to the end of a function (a `}` in the first column).
**Task:** Jump backward to the closing brace of the previous function.
**Solution:**
```vim
[]
```

### Exercise 32: Move Forward to Start of Next Function
**Concept:** The `]]` command moves forward to the start of the next function.
**Task:** Jump forward to the start of the next function.
**Solution:**
```vim
]]
```

### Exercise 33: Move to Start of Parentheses Block
**Concept:** The `[(` command moves backward to the start of the current `()` pair.
**Task:** From inside a complex conditional statement, jump back to the opening `(`.
**Solution:**
```vim
[(
```

### Exercise 34: Move to End of Parentheses Block
**Concept:** The `])` command moves forward to the end of the current `()` pair.
**Task:** Jump forward to the closing `)` of the current conditional statement.
**Solution:**
```vim
])
```

### Exercise 35: Move to Start of C Comment
**Concept:** The `[/` command moves back to the start of a `/* ... */` comment.
**Task:** From inside a multi-line C comment, jump back to the opening `/*`.
**Solution:**
```vim
[/
```

### Exercise 36: Move to End of C Comment
**Concept:** The `]/` command moves forward to the end of a `/* ... */` comment.
**Task:** From inside a multi-line C comment, jump forward to the closing `*/`.
**Solution:**
```vim
]/
```

### Exercise 37: Find Global Identifiers
**Concept:** The `[I` command lists all matching lines for the word under the cursor in the current file and all included files.
**Task:** Place your cursor on a variable name and list every place it appears in current and included files.
**Solution:**
```vim
[I
```

### Exercise 38: Check Missing Included Files
**Concept:** The `:checkpath` command lists include files that could not be found in the current 'path'.
**Task:** Verify if Vim can find all files included by the current file.
**Solution:**
```vim
:checkpath<CR>
```

### Exercise 39: Jump to First Global Identifier Match
**Concept:** The `[<Tab>` or `[ CTRL-I` command jumps to the first match found by `[I`.
**Task:** After finding matches for an identifier, jump directly to the first match.
**Solution:**
```vim
[<Tab>
```

### Exercise 40: Jump to Specific Global Match
**Concept:** You can prefix `[<Tab>` with a count to jump to a specific item in the `[I` list.
**Task:** Jump to the third match found in the global identifier list.
**Solution:**
```vim
3[<Tab>
```

### Exercise 41: List First Global Match Only
**Concept:** The `[i` command only lists the very first match it finds, saving time.
**Task:** Quickly view just the first definition or usage of the word under the cursor.
**Solution:**
```vim
[i
```

### Exercise 42: List Global Matches Below Cursor
**Concept:** The `]I` command lists matching items that appear *after* the cursor position.
**Task:** List occurrences of the current word from the cursor position downwards.
**Solution:**
```vim
]I
```

### Exercise 43: Find Macro Definitions
**Concept:** The `[D` command is like `[I`, but it specifically finds macros defined with `#define`.
**Task:** List all `#define` macros for the word under the cursor.
**Solution:**
```vim
[D
```

### Exercise 44: Find Global Definition in Current File
**Concept:** The `gD` (Goto Definition) command searches the current file and jumps to the first place the word under the cursor is used.
**Task:** Jump to the global declaration of a variable in the current file.
**Solution:**
```vim
gD
```

### Exercise 45: Find Local Definition in Current Function
**Concept:** The `gd` command searches backwards to the start of the current function, then forwards to find the local definition of a variable.
**Task:** Jump to the local declaration of a variable inside the current function.
**Solution:**
```vim
gd
```
