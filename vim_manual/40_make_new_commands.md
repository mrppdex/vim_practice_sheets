# Chapter 40: Make new commands — Practice Worksheet

## Introduction
Vim is highly extensible, allowing you to tailor the editor to your exact needs. This worksheet covers how to map keys to command sequences, define custom command-line commands, and set up autocommands to automate repetitive tasks based on events. Mastering these features transforms Vim from an editor into your personal text-processing environment.

## Quick Reference
- `:map {lhs} {rhs}`: Map a key sequence in Normal, Visual, and Operator-pending modes.
- `:imap`, `:vmap`, `:nmap`, `:omap`: Mode-specific mapping commands.
- `:noremap`, `:inoremap`: Non-recursive mapping commands.
- `:unmap`, `:mapclear`: Remove mappings.
- `<F1>`, `<Esc>`, `<CR>`, `<Bar>`, `<Space>`, `<Nop>`: Special keys in mappings.
- `:command {name} {action}`: Define a user command (must start with a capital letter).
- `-nargs`, `-range`, `-count`, `-bang`, `<args>`, `<q-args>`, `<f-args>`: Options and variables for user commands.
- `:delcommand {name}`, `:comclear`: Remove user commands.
- `:autocmd [group] {event} {pattern} [nested] {cmd}`: Define an autocommand.
- `:augroup {name}`: Group autocommands together.
- `:doautocmd {event}`: Manually trigger autocommands.
- `:set eventignore=all`: Ignore all autocommand events.

## Exercises

### Exercise 1: Basic Normal Mode Mapping
**Concept:** Mapping keys in Normal mode.
**Task:** Map the `<F2>` key to go to the end of the file (`G`), open a new line (`o`), insert the text "Date: ", and return to Normal mode.
**Solution:**
```vim
:map <F2> GoDate: <Esc>
```

### Exercise 2: Insert Mode Mapping
**Concept:** Mode-specific mapping (`:imap`).
**Task:** Map the `<F2>` key in Insert mode to insert a new line below (`<CR>`), type "Date: ", and exit Insert mode.
**Solution:**
```vim
:imap <F2> <CR>Date: <Esc>
```

### Exercise 3: Visual Mode Mapping
**Concept:** Mode-specific mapping (`:vmap`).
**Task:** Map the `<F3>` key in Visual mode to wrap the selection in HTML bold tags (`<b>` and `</b>`).
**Solution:**
```vim
:vmap <F3> c<b><C-R>"</b><Esc>
```

### Exercise 4: Operator-Pending Mode Mapping
**Concept:** Mapping a motion or text object in Operator-pending mode (`:omap`).
**Task:** Map `<F7>` in Operator-pending mode to select a C program block (`a{`).
**Solution:**
```vim
:omap <F7> a{
```

### Exercise 5: Listing All Mappings
**Concept:** Viewing existing mappings.
**Task:** List all currently defined mappings.
**Solution:**
```vim
:map
```

### Exercise 6: Listing Mode-Specific Mappings
**Concept:** Viewing mappings for a specific mode.
**Task:** List all mappings that apply specifically to Insert mode.
**Solution:**
```vim
:imap
```

### Exercise 7: Remapping Existing Keys
**Concept:** Recursive mappings calling other mappings.
**Task:** Map `<F2>` in Normal mode to jump to the last line (`G`) and then trigger the `<F3>` mapping.
**Solution:**
```vim
:map <F2> G<F3>
```

### Exercise 8: Non-Recursive Normal Mapping
**Concept:** Preventing mappings from triggering other mappings (`:nnoremap`).
**Task:** Map `gQ` to `Q` without triggering any existing mappings for `Q`.
**Solution:**
```vim
:nnoremap gQ Q
```

### Exercise 9: Non-Recursive Insert Mapping
**Concept:** Preventing mappings from triggering other mappings (`:inoremap`).
**Task:** Map `jj` to `<Esc>` in Insert mode without triggering other mappings.
**Solution:**
```vim
:inoremap jj <Esc>
```

### Exercise 10: Recursive Mapping for Loops
**Concept:** Using recursive mapping to repeat an action indefinitely.
**Task:** Map `,,` to replace "5.1" with "5.2" on the first line, write the file, go to the next file, and call `,,` again.
**Solution:**
```vim
:map ,, :s/5.1/5.2/<CR>:wnext<CR>,,
```

### Exercise 11: Deleting a Normal Mapping
**Concept:** Removing a specific mapping (`:unmap`).
**Task:** Delete the mapping for the `<F2>` key in Normal, Visual, and Operator-pending modes.
**Solution:**
```vim
:unmap <F2>
```

### Exercise 12: Deleting an Insert Mapping
**Concept:** Removing a specific mode mapping (`:iunmap`).
**Task:** Delete the mapping for the `<F2>` key in Insert mode.
**Solution:**
```vim
:iunmap <F2>
```

### Exercise 13: Clearing All Mappings
**Concept:** Removing all mappings for specific modes (`:mapclear`).
**Task:** Clear all mappings in Normal, Visual, and Operator-pending modes (Warning: cannot be undone).
**Solution:**
```vim
:mapclear
```

### Exercise 14: Mapping Multiple Commands with Bar
**Concept:** Using the `<Bar>` special character to chain command-line commands in a mapping.
**Task:** Map `<F8>` to write the file and then execute an external script `!checkin %:S`.
**Solution:**
```vim
:map <F8> :write <Bar> !checkin %:S<CR>
```

### Exercise 15: Mapping the Spacebar
**Concept:** Using the `<Space>` special character.
**Task:** Map the spacebar in Normal mode to move forward a blank-separated word (`W`).
**Solution:**
```vim
:map <Space> W
```

### Exercise 16: Adding Comments to Mappings
**Concept:** Using `|"` to add comments after a mapping definition.
**Task:** Map the spacebar to `W` and add the comment "Use spacebar to move forward a word".
**Solution:**
```vim
:map <Space> W| " Use spacebar to move forward a word
```

### Exercise 17: Buffer-Local Mapping
**Concept:** Restricting a mapping to the current buffer (`<buffer>`).
**Task:** Map `<F5>` to run `make` only in the current buffer.
**Solution:**
```vim
:map <buffer> <F5> :make<CR>
```

### Exercise 18: Safe Mapping with Unique
**Concept:** Preventing accidental overwriting of existing mappings (`<unique>`).
**Task:** Map `<F6>` to `:echo "Hello"<CR>`, but fail if `<F6>` is already mapped.
**Solution:**
```vim
:map <unique> <F6> :echo "Hello"<CR>
```

### Exercise 19: Disabling a Key
**Concept:** Mapping a key to do nothing (`<Nop>`).
**Task:** Disable the `<F7>` key in Normal mode so it does nothing when pressed.
**Solution:**
```vim
:map <F7> <Nop>
```

### Exercise 20: Defining a Simple Command
**Concept:** Creating a user-defined command-line command (`:command`).
**Task:** Define a command `DeleteFirst` that deletes the first line of the file.
**Solution:**
```vim
:command DeleteFirst 1delete
```

### Exercise 21: Command with One Argument
**Concept:** Defining a command that requires an argument (`-nargs=1`).
**Task:** Define a command `Say` that takes exactly one argument and echoes it.
**Solution:**
```vim
:command -nargs=1 Say :echo "<args>"
```

### Exercise 22: Command with Multiple Arguments
**Concept:** Defining a command taking one or more arguments (`-nargs=+`).
**Task:** Define a command `Shout` that takes one or more arguments and echoes them.
**Solution:**
```vim
:command -nargs=+ Shout :echo "<args>"
```

### Exercise 23: Escaping String Arguments
**Concept:** Using `<q-args>` to properly escape arguments as a single string.
**Task:** Define a command `SafeSay` that echoes its arguments as an escaped string.
**Solution:**
```vim
:command -nargs=+ SafeSay :echo <q-args>
```

### Exercise 24: Passing Arguments to a Function
**Concept:** Using `<f-args>` to pass arguments into a function call.
**Task:** Define a command `DoIt` taking any number of arguments (`-nargs=*`) and passing them to `AFunction`.
**Solution:**
```vim
:command -nargs=* DoIt :call AFunction(<f-args>)
```

### Exercise 25: Command with a Line Range
**Concept:** Defining a command that accepts a line range (`-range=%`).
**Task:** Define a command `SaveIt` that writes the specified range (defaulting to the whole file) to `save_file`.
**Solution:**
```vim
:command -range=% SaveIt :<line1>,<line2>write! save_file
```

### Exercise 26: Redefining an Existing Command
**Concept:** Overwriting a user command with `!`.
**Task:** Redefine the `Say` command to take one or more arguments and safely echo them using `<q-args>`.
**Solution:**
```vim
:command! -nargs=+ Say :echo <q-args>
```

### Exercise 27: Deleting a User Command
**Concept:** Removing a specific user command (`:delcommand`).
**Task:** Delete the user-defined command `SaveIt`.
**Solution:**
```vim
:delcommand SaveIt
```

### Exercise 28: Clearing All User Commands
**Concept:** Removing all user-defined commands at once (`:comclear`).
**Task:** Clear all user-defined commands.
**Solution:**
```vim
:comclear
```

### Exercise 29: Basic Autocommand
**Concept:** Automating actions based on events (`:autocmd`).
**Task:** Define an autocommand that calls the `DateInsert()` function just before writing any file (`BufWritePre *`).
**Solution:**
```vim
:autocmd BufWritePre * call DateInsert()
```

### Exercise 30: Autocommand for Filetype
**Concept:** Running an action when a specific filetype is detected.
**Task:** Define an autocommand that sources `~/.vim/abbrevs.vim` whenever a `text` filetype is loaded.
**Solution:**
```vim
:autocmd Filetype text source ~/.vim/abbrevs.vim
```

### Exercise 31: Autocommand with File Patterns
**Concept:** Using file patterns to target specific files.
**Task:** Define an autocommand that reads the skeleton file `~/skeletons/skel.c` when a new `.c` or `.h` file is created.
**Solution:**
```vim
:autocmd BufNewFile *.[ch] 0read ~/skeletons/skel.c
```

### Exercise 32: Deleting an Autocommand
**Concept:** Removing specific autocommands using `!`.
**Task:** Delete all autocommands for the `FileWritePre` event targeting all files (`*`).
**Solution:**
```vim
:autocmd! FileWritePre *
```

### Exercise 33: Listing Autocommands by Event
**Concept:** Viewing active autocommands.
**Task:** List all active autocommands tied to the `BufNewFile` event.
**Solution:**
```vim
:autocmd BufNewFile
```

### Exercise 34: Grouping Autocommands
**Concept:** Organizing related autocommands into an `augroup`.
**Task:** Create an augroup named `cprograms` and set `sw=4` and `sts=4` when reading `.c` and `.h` files.
**Solution:**
```vim
:augroup cprograms
:  autocmd BufReadPost *.c,*.h :set sw=4 sts=4
:augroup END
```

### Exercise 35: Nesting Autocommands
**Concept:** Allowing commands in an autocommand to trigger other autocommands (`nested`).
**Task:** Define an autocommand that edits a file upon a `FileChangedShell` event and allows nested events to run.
**Solution:**
```vim
:autocmd FileChangedShell * nested edit
```

### Exercise 36: Simulating an Event
**Concept:** Manually triggering an autocommand event (`:doautocmd`).
**Task:** Trigger the `BufReadPost` autocommand for the file `tryout.c`.
**Solution:**
```vim
:doautocmd BufReadPost tryout.c
```

### Exercise 37: Autocommands with Normal Mode Commands
**Concept:** Using `:normal` in autocommands to run Normal mode keystrokes.
**Task:** Define an autocommand that jumps to the end of the file (`G`) when opening any `*.log` file.
**Solution:**
```vim
:autocmd BufReadPost *.log normal G
```

### Exercise 38: Ignoring Events
**Concept:** Temporarily disabling autocommands.
**Task:** Set Vim to ignore the `WinEnter` and `WinLeave` events.
**Solution:**
```vim
:set eventignore=WinEnter,WinLeave
```
