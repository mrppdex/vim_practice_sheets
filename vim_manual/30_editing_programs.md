# Chapter 30: Editing programs — Practice Worksheet

## Introduction
Vim provides powerful features to support programming tasks directly within the editor. From compiling your code and navigating error lists to automatically managing indentation and formatting complex comments, these tools are designed to streamline the coding experience. This worksheet will guide you through mastering Vim's quickfix compilation tools, indentation settings (for C, C++, and other languages), tab/space handling, and comment formatting options.

## Quick Reference
- **Compiling & Quickfix:** `:make` (compile), `:cnext` (next error), `:cprevious` (previous error), `:cc` (current error details), `:clist` (list all errors), `:colder`/`:cnewer` (navigate error lists).
- **Compiler Settings:** `:set makeprg=...` (set make command), `:compiler {name}` (load compiler settings).
- **Indenting:** `:set cindent shiftwidth=4` (enable C indent), `==` (indent line), `=a{` (indent block), `>i{` (shift inner block), `<C-T>`/`<C-D>` (add/remove indent in Insert mode).
- **Tabs/Spaces:** `'tabstop'` (hardware tab size), `'softtabstop'` (simulated tab size), `'expandtab'` (use spaces for tabs), `:%retab` (convert tabs).
- **Comments:** `gq]/` (format to end of comment), `:set comments=...` (define comment structure).

## Exercises

### Exercise 1: Run Make
**Concept**: Compiling code from Vim
**Task**: Run the compiler using the make program.
**Solution**: 
```vim
:make<Enter>
```

### Exercise 2: Go to next error
**Concept**: Quickfix quick navigation
**Task**: Jump to the next compilation error in the quickfix list.
**Solution**: 
```vim
:cnext<Enter>
```

### Exercise 3: View full error message
**Concept**: Shortened quickfix errors
**Task**: View the complete error message for the current error when Vim has shortened it due to screen size limits.
**Solution**: 
```vim
:cc<Enter>
```

### Exercise 4: List all file-related errors
**Concept**: Quickfix error overview
**Task**: Display a list of all errors for which Vim successfully recognized a file name and line number.
**Solution**: 
```vim
:clist<Enter>
```

### Exercise 5: List all output messages
**Concept**: Raw compiler output
**Task**: Display all messages from the compiler, including output where a file name and line number were not recognized (such as linker errors).
**Solution**: 
```vim
:clist!<Enter>
```

### Exercise 6: Go to previous error
**Concept**: Quickfix quick navigation
**Task**: Jump back to the previous compilation error in the quickfix list.
**Solution**: 
```vim
:cprevious<Enter>
```

### Exercise 7: Go to first error
**Concept**: Quickfix navigation
**Task**: Jump to the very first error in the current quickfix list.
**Solution**: 
```vim
:cfirst<Enter>
```

### Exercise 8: Go to last error
**Concept**: Quickfix navigation
**Task**: Jump to the very last error in the current quickfix list.
**Solution**: 
```vim
:clast<Enter>
```

### Exercise 9: Go to specific error
**Concept**: Quickfix absolute navigation
**Task**: Jump directly to the 3rd error in the current quickfix list.
**Solution**: 
```vim
:cc 3<Enter>
```

### Exercise 10: Change Make program
**Concept**: Custom compiler
**Task**: Set the program used by the `:make` command to `nmake` (useful for Visual C++ users).
**Solution**: 
```vim
:set makeprg=nmake<Enter>
```

### Exercise 11: Set Make program with arguments
**Concept**: Compiler arguments
**Task**: Set the makeprg to `nmake -f project.mak`. Remember to escape the spaces!
**Solution**: 
```vim
:set makeprg=nmake\ -f\ project.mak<Enter>
```

### Exercise 12: Set Make for current file
**Concept**: Vim keywords in makeprg
**Task**: Set the makeprg to run `make` followed by the current file name (using `%:S` for proper escaping).
**Solution**: 
```vim
:set makeprg=make\ %:S<Enter>
```

### Exercise 13: Set Make for current file object
**Concept**: Filename modifiers in makeprg
**Task**: Set the makeprg to run `make` on the current file's root name (`:r`) with an `.o` extension appended.
**Solution**: 
```vim
:set makeprg=make\ %:r:S.o<Enter>
```

### Exercise 14: Older error list
**Concept**: Quickfix history
**Task**: Go back to the previous (older) error list after running `:make` multiple times.
**Solution**: 
```vim
:colder<Enter>
```

### Exercise 15: Newer error list
**Concept**: Quickfix history
**Task**: Go forward to the next (newer) error list.
**Solution**: 
```vim
:cnewer<Enter>
```

### Exercise 16: Switch compiler plugin
**Concept**: Compiler options
**Task**: Switch the compiler settings (makeprg and errorformat) to use Microsoft Visual C++ (`msvc`).
**Solution**: 
```vim
:compiler msvc<Enter>
```

### Exercise 17: Load errors from file
**Concept**: Manual error list creation
**Task**: Read compiler output from a file named `errors.txt` into the quickfix list.
**Solution**: 
```vim
:cfile errors.txt<Enter>
```

### Exercise 18: Enable C Indenting
**Concept**: C style indenting
**Task**: Enable C-style indenting and set the indent size to 4 spaces in a single command.
**Solution**: 
```vim
:set cindent shiftwidth=4<Enter>
```

### Exercise 19: Indent current line
**Concept**: Manual re-indenting
**Task**: Re-indent the current line according to the active indent rules.
**Solution**: 
```vim
==
```

### Exercise 20: Indent code block
**Concept**: Re-indenting text objects
**Task**: Re-indent the entire `{}` block the cursor is currently inside, including the braces themselves.
**Solution**: 
```vim
=a{
```

### Exercise 21: Re-indent whole file
**Concept**: Re-indenting everything
**Task**: Re-indent every single line in the file from top to bottom.
**Solution**: 
```vim
gg=G
```

### Exercise 22: Change indent options
**Concept**: Customizing cindent
**Task**: Add `{2` to the `cinoptions` setting to customize how curly braces are indented.
**Solution**: 
```vim
:set cinoptions+={2<Enter>
```

### Exercise 23: Enable Filetype indenting
**Concept**: Automatic indenting by filetype
**Task**: Turn on automatic filetype detection and load the specific indent rules for that filetype.
**Solution**: 
```vim
:filetype indent on<Enter>
```

### Exercise 24: Disable Filetype indenting
**Concept**: Automatic indenting by filetype
**Task**: Turn off automatic filetype indenting globally.
**Solution**: 
```vim
:filetype indent off<Enter>
```

### Exercise 25: Check detected filetype
**Concept**: Filetype inspection
**Task**: Check what filetype Vim has detected for the current buffer.
**Solution**: 
```vim
:set filetype<Enter>
```

### Exercise 26: Add indent in Insert mode
**Concept**: Insert mode indenting
**Task**: While in Insert mode, add one `shiftwidth` of indent to the current line, regardless of where the cursor is.
**Solution**: 
```vim
<C-T>
```

### Exercise 27: Remove indent in Insert mode
**Concept**: Insert mode indenting
**Task**: While in Insert mode, delete one `shiftwidth` of indent from the current line, regardless of where the cursor is.
**Solution**: 
```vim
<C-D>
```

### Exercise 28: Shift line right
**Concept**: Normal mode shifting
**Task**: Indent (shift right) the current line in Normal mode.
**Solution**: 
```vim
>>
```

### Exercise 29: Shift line left
**Concept**: Normal mode shifting
**Task**: Un-indent (shift left) the current line in Normal mode.
**Solution**: 
```vim
<<
```

### Exercise 30: Shift inner block
**Concept**: Text object shifting
**Task**: Indent the lines *inside* the current `{}` block, leaving the `{` and `}` braces themselves unmodified.
**Solution**: 
```vim
>i{
```

### Exercise 31: Set Soft Tabstop
**Concept**: Tabs and spaces mixture
**Task**: Tell Vim to simulate a 4-column tab stop, seamlessly using a mixture of actual tabs and spaces when you press `<Tab>` or `<BS>`.
**Solution**: 
```vim
:set softtabstop=4<Enter>
```

### Exercise 32: Use Spaces for Tabs
**Concept**: Just spaces
**Task**: Make Vim insert a series of spaces instead of an actual tab character when you press the `<Tab>` key.
**Solution**: 
```vim
:set expandtab<Enter>
```

### Exercise 33: Convert indent tabs to spaces
**Concept**: Retab
**Task**: Convert all existing tab indents in the document to spaces (assuming `expandtab` is set).
**Solution**: 
```vim
:%retab<Enter>
```

### Exercise 34: Convert ALL tabs to spaces
**Concept**: Retab!
**Task**: Convert ALL tabs in the document (including tabs after non-blank characters) to spaces.
**Solution**: 
```vim
:%retab!<Enter>
```

### Exercise 35: Format comment to end
**Concept**: Formatting comments
**Task**: Format the comment block from the cursor's current position to the end of the comment.
**Solution**: 
```vim
gq]/
```

### Exercise 36: Define simple comment
**Concept**: 'comments' option
**Task**: Tell Vim that single-line comments start with `//` (for C++ style).
**Solution**: 
```vim
:set comments=://<Enter>
```

### Exercise 37: Define nested comments
**Concept**: 'comments' option
**Task**: Tell Vim that comments start with `>` or `!` and that these comments can be nested inside one another (like in email replies).
**Solution**: 
```vim
:set comments=n:>,n:!<Enter>
```

### Exercise 38: Define three-part comment
**Concept**: 'comments' option
**Task**: Tell Vim that a C-style comment starts with `/*` (start of 3-piece), has `*` in the middle (middle part, blank must follow, offset 1), and ends with `*/` (end part, x flag).
**Solution**: 
```vim
:set comments=s1:/*,mb:*,ex:*/<Enter>
```
