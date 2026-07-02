# Chapter 43: Using filetypes — Practice Worksheet

## Introduction
This worksheet provides practical exercises for Vim's filetype plugins and filetype detection mechanisms, as described in Chapter 43 of the Vim user manual. You will learn how to configure settings and mappings specific to certain types of files (like C or Python), detect custom file extensions, and recognize files based on their content (like shebang lines).

## Quick Reference
- `~/.vim/ftplugin/{filetype}.vim`: File for filetype-specific settings (e.g., `c.vim`).
- `:setlocal {option}={value}`: Sets an option only for the current buffer.
- `:map <buffer> {lhs} {rhs}`: Creates a mapping local to the current buffer.
- `<LocalLeader>`: Used in mappings, evaluates to the `maplocalleader` variable.
- `filetype.vim`: Script placed in your runtime directory to detect filetypes by name.
- `augroup filetypedetect`: Autocommand group used for filetype detection rules.
- `setf {filetype}`: Sets the filetype only if it hasn't been set yet.
- `~/.vim/after/filetype.vim`: Evaluated after default scripts, useful for broad fallback patterns.
- `scripts.vim`: Script placed in your runtime directory to detect filetypes by file contents.
- `did_filetype()`: Function that returns true if the filetype is already known.
- `getline(1)`: Function that returns the first line of the current buffer.

## Exercises

### 1. Creating User Runtime Directory
**Concept:** Creating the personal vim directory.
**Task:** Create the `~/.vim` directory for your user runtime files from within Vim.
**Solution:**
```vim
:!mkdir ~/.vim<CR>
```

### 2. Creating ftplugin Directory
**Concept:** Filetype plugins are stored in the `ftplugin` directory.
**Task:** Create the `ftplugin` directory inside your user runtime directory from within Vim.
**Solution:**
```vim
:!mkdir ~/.vim/ftplugin<CR>
```

### 3. Checking Runtimepath
**Concept:** The `runtimepath` option determines where Vim looks for runtime files (including `ftplugin`).
**Task:** Check the current value of your runtimepath.
**Solution:**
```vim
:set runtimepath?<CR>
```

### 4. Creating a C Filetype Plugin
**Concept:** Creating a file named `{filetype}.vim` in the `ftplugin` directory automatically sources it for that filetype.
**Task:** Start editing a new filetype plugin for C files.
**Solution:**
```vim
:e ~/.vim/ftplugin/c.vim<CR>
```

### 5. Setting a Local Option
**Concept:** Using `setlocal` inside a filetype plugin ensures an option only applies to the buffer matching the filetype.
**Task:** In the C filetype plugin, insert the command to set `softtabstop` to 4 locally.
**Solution:**
```vim
i
setlocal softtabstop=4<Esc>
```

### 6. Creating a Local Mapping
**Concept:** `:map <buffer>` creates a mapping specific to the current buffer.
**Task:** Create a normal mode mapping for `_c` to insert a generic C comment block, local to the buffer.
**Solution:**
```vim
o
nnoremap <buffer> _c o/* */<Esc>hi<Esc>
```

### 7. Using LocalLeader in a Mapping
**Concept:** `<LocalLeader>` is often used as a prefix for filetype-specific mappings to avoid conflicts.
**Task:** Change the mapping from the previous exercise to use `<LocalLeader>c` instead of `_c`, inserting a 3-line comment.
**Solution:**
```vim
cc
nnoremap <buffer> <LocalLeader>c o/**************<CR><CR>/<Esc>
<Esc>
```

### 8. Saving the Filetype Plugin
**Concept:** Saving the `ftplugin` file makes it available for future files of that type.
**Task:** Save and close the C filetype plugin.
**Solution:**
```vim
:wq<CR>
```

### 9. Testing the Filetype Plugin
**Concept:** The settings in `ftplugin` are applied when editing a file of that type.
**Task:** Open a new C file and check if `softtabstop` was set to 4.
**Solution:**
```vim
:e test.c<CR>
:set softtabstop?<CR>
```

### 10. Viewing Default ftplugins
**Concept:** Vim provides default filetype plugins in `$VIMRUNTIME/ftplugin/`.
**Task:** Open a file explorer in the default ftplugin directory to see what is already there.
**Solution:**
```vim
:e $VIMRUNTIME/ftplugin/<CR>
```

### 11. Creating filetype.vim
**Concept:** A custom `filetype.vim` in your runtime directory is used to detect filetypes by file name or extension.
**Task:** Start editing a new `filetype.vim` in your user runtime directory.
**Solution:**
```vim
:e ~/.vim/filetype.vim<CR>
```

### 12. Defining the filetypedetect Group
**Concept:** Filetype detection autocommands must be placed in the `filetypedetect` group.
**Task:** Insert the start of the `filetypedetect` augroup.
**Solution:**
```vim
i
augroup filetypedetect<Esc>
```

### 13. Adding a Custom File Extension
**Concept:** Autocommands for `BufNewFile` and `BufRead` can detect extensions and assign a filetype.
**Task:** Add an autocommand to detect `.xyz` files and set their filetype to `xyz`.
**Solution:**
```vim
o
au BufNewFile,BufRead *.xyz setf xyz<Esc>
```

### 14. Closing the augroup
**Concept:** `augroup END` closes the autocommand group so subsequent autocommands don't fall into it accidentally.
**Task:** Close the `filetypedetect` augroup and save the file.
**Solution:**
```vim
o
augroup END<Esc>
:wq<CR>
```

### 15. Understanding setf
**Concept:** The `:setf` command sets the filetype only if it hasn't been set yet (prevents double-setting).
**Task:** Manually use `:setf` to set the current buffer's filetype to `html`.
**Solution:**
```vim
:setf html<CR>
```

### 16. Adding Filetype by Directory
**Concept:** You can match file paths in autocommands to assign filetypes based on location.
**Task:** Open `~/.vim/filetype.vim` and add a rule to set files in `/usr/share/scripts/*` to `ruby`.
**Solution:**
```vim
:e ~/.vim/filetype.vim<CR>
/augroup filetypedetect<CR>
o
au BufNewFile,BufRead /usr/share/scripts/* setf ruby<Esc>
:w<CR>
```

### 17. Creating the After Directory
**Concept:** The `after` directory in `runtimepath` is evaluated last, making it ideal for broad fallback rules.
**Task:** Create the `~/.vim/after` directory using an external command.
**Solution:**
```vim
:!mkdir ~/.vim/after<CR>
```

### 18. Creating filetype.vim in the After Directory
**Concept:** A `filetype.vim` in the `after` directory is useful for rules that shouldn't override standard Vim detection.
**Task:** Start editing `~/.vim/after/filetype.vim`.
**Solution:**
```vim
:e ~/.vim/after/filetype.vim<CR>
```

### 19. Moving Broad Rules to After Directory
**Concept:** Broad patterns (like `*` for an entire directory) should go in the `after` directory to prevent matching too broadly early on.
**Task:** Insert the `filetypedetect` augroup with the `/usr/share/scripts/*` rule to set the filetype to `ruby`, then save.
**Solution:**
```vim
i
augroup filetypedetect<CR>au BufNewFile,BufRead /usr/share/scripts/* setf ruby<CR>augroup END<Esc>
:wq<CR>
```

### 20. Disabling Filetype Detection
**Concept:** `:filetype off` removes all autocommands in the `filetypedetect` group.
**Task:** Turn off filetype detection.
**Solution:**
```vim
:filetype off<CR>
```

### 21. Re-enabling Filetype Detection
**Concept:** `:filetype on` re-enables filetype detection by sourcing the `filetype.vim` files again.
**Task:** Turn filetype detection back on.
**Solution:**
```vim
:filetype on<CR>
```

### 22. Creating scripts.vim
**Concept:** `scripts.vim` is used to detect filetypes by reading file contents (like shebangs), evaluated after name-based detection.
**Task:** Start editing `~/.vim/scripts.vim`.
**Solution:**
```vim
:e ~/.vim/scripts.vim<CR>
```

### 23. Guarding scripts.vim with did_filetype()
**Concept:** If the filetype is already known from the filename, we shouldn't waste time reading the contents.
**Task:** Insert a check for `did_filetype()` to exit the script early if true.
**Solution:**
```vim
i
if did_filetype()<CR>finish<CR>endif<Esc>
```

### 24. Checking the First Line
**Concept:** The `getline(1)` function returns the first line of the file, useful for regex matching.
**Task:** Add an `if` statement to check if the first line matches a bash shebang (using `^#!.*/bin/bash`) and use `setf sh` if it does.
**Solution:**
```vim
o
if getline(1) =~ '^#!.*/bin/bash'<CR>setf sh<CR>endif<Esc>
```

### 25. Saving scripts.vim
**Concept:** Once saved, Vim will source this file when attempting to detect files by content.
**Task:** Save and close `scripts.vim`.
**Solution:**
```vim
:wq<CR>
```

### 26. Setting maplocalleader
**Concept:** `<LocalLeader>` defaults to `\` if `maplocalleader` isn't set, but can be customized in your vimrc.
**Task:** Set the `maplocalleader` variable to a comma (`,`).
**Solution:**
```vim
:let maplocalleader = ","<CR>
```

### 27. Using vmap with buffer
**Concept:** Visual mode mappings can also be buffer-local, just like normal mode mappings.
**Task:** Create a visual mode buffer-local mapping for `<LocalLeader>u` to uppercase text (`U`).
**Solution:**
```vim
:vmap <buffer> <LocalLeader>u U<CR>
```

### 28. Defining a Python Filetype Plugin
**Concept:** You can configure ftplugins for any filetype, not just C.
**Task:** Start editing `~/.vim/ftplugin/python.vim`.
**Solution:**
```vim
:e ~/.vim/ftplugin/python.vim<CR>
```

### 29. Buffer-local abbreviate
**Concept:** Abbreviations can also be buffer-local, which is very useful for expanding keywords specific to a filetype.
**Task:** Create a buffer-local insert mode abbreviation replacing `def` with `define` in Python files, then save.
**Solution:**
```vim
i
iabbrev <buffer> def define<Esc>
:w<CR>
```

### 30. Reloading a file to test scripts.vim
**Concept:** Using `:e` without arguments on an already open file will trigger filetype detection again, allowing you to test `scripts.vim`.
**Task:** Edit the current buffer to trigger content detection.
**Solution:**
```vim
:e<CR>
```

### 31. Checking Detected Filetype
**Concept:** Checking the current 'filetype' option verifies that detection worked.
**Task:** See what Vim detected the filetype as for the current buffer.
**Solution:**
```vim
:set filetype?<CR>
```

### 32. Matching Exact Filename
**Concept:** Autocommands can match an exact filename instead of an extension.
**Task:** Add an autocommand to `~/.vim/filetype.vim` that sets `filetype` to `make` for a file exactly named `Buildfile`.
**Solution:**
```vim
:e ~/.vim/filetype.vim<CR>
G
O
au BufNewFile,BufRead Buildfile setf make<Esc>
:w<CR>
```
