# Chapter 21: Go away and come back — Practice Worksheet

## Introduction
This worksheet provides exercises for Chapter 21 of the Vim User Manual, focusing on integrating external programs with Vim, remembering Vim's state using viminfo, and saving workflows through sessions, views, and modelines. By completing these exercises, you will learn how to transition seamlessly between Vim and the shell, and how to preserve your environment across multiple editing sessions.

## Quick Reference
- **Suspend/Resume:** `CTRL-Z`, `fg`, `:suspend`, `:shell`
- **Shell Commands:** `:!{command}`, `:r !{command}`, `:w !{command}`, `:[range]!{program}`
- **Viminfo:** `:set viminfo=...`, `'0`, `:marks`, `:oldfiles`, `:e #<2`, `:browse oldfiles`, `:wviminfo!`, `:rviminfo!`
- **Sessions:** `:mksession`, `:source`, `vim -S`, `sessionoptions`
- **Views:** `:mkview`, `:loadview`, `:mkview 1`
- **Modelines:** `vim:set {option}={value}:`, `modelines`, `nomodeline`

## Exercises

### Exercise 1
**Title:** Suspend Vim to the Shell
**Concept:** Suspending Vim to the background and returning to the parent shell.
**Task:** Use a keyboard shortcut to suspend Vim.
**Solution:**
```vim
CTRL-Z
```

### Exercise 2
**Title:** Bring Vim to Foreground
**Concept:** Resuming a suspended Vim process.
**Task:** From your system shell, bring the suspended Vim process back to the foreground.
**Solution:**
```bash
fg<CR>
```

### Exercise 3
**Title:** Suspend Using Command Mode
**Concept:** Suspending Vim using an Ex command instead of a keyboard shortcut.
**Task:** Suspend Vim to the shell using a command-line command.
**Solution:**
```vim
:suspend<CR>
```

### Exercise 4
**Title:** Execute a Shell Command
**Concept:** Running a single shell command from within Vim and viewing its output.
**Task:** Execute the `ls` command for Unix to see a directory listing.
**Solution:**
```vim
:!ls<CR>
```

### Exercise 5
**Title:** Execute a Windows Shell Command
**Concept:** Running a shell command specific to MS-Windows.
**Task:** Execute the `dir` command to see a directory listing on Windows.
**Solution:**
```vim
:!dir<CR>
```

### Exercise 6
**Title:** Read Shell Output
**Concept:** Executing a program and inserting its standard output into the current buffer.
**Task:** Execute the `ls` program and read its output into the current file.
**Solution:**
```vim
:r !ls<CR>
```

### Exercise 7
**Title:** Send Text to a Shell Command
**Concept:** Executing a program and passing the current buffer as standard input without altering the buffer.
**Task:** Execute the `wc` program and send the current text to its input.
**Solution:**
```vim
:w !wc<CR>
```

### Exercise 8
**Title:** Filter Text Through a Program
**Concept:** Taking a range of lines, passing them to an external command, and replacing the lines with the command's output.
**Task:** Filter lines 1 to 5 through the `sort` program.
**Solution:**
```vim
:1,5!sort<CR>
```

### Exercise 9
**Title:** Start a New Shell
**Concept:** Opening a completely new shell instance from within Vim.
**Task:** Start a new shell using a Vim command.
**Solution:**
```vim
:shell<CR>
```

### Exercise 10
**Title:** Toggle guipty Option
**Concept:** Adjusting how the GUI interacts with external shell commands.
**Task:** Toggle the `guipty` option if you have trouble with shell output in GUI Vim.
**Solution:**
```vim
:set guipty!<CR>
```

### Exercise 11
**Title:** Run an External Terminal
**Concept:** Launching a new terminal window asynchronously to run shell commands without blocking Vim.
**Task:** Start a new `xterm` window in the background.
**Solution:**
```vim
:!xterm&<CR>
```

### Exercise 12
**Title:** Configure Viminfo File Marks
**Concept:** Changing the number of files for which Vim remembers marks across sessions.
**Task:** Set the `viminfo` option to save marks for 1000 files.
**Solution:**
```vim
:set viminfo='1000<CR>
```

### Exercise 13
**Title:** Enable Global Marks in Viminfo
**Concept:** Telling viminfo to store global marks (A-Z and 0-9).
**Task:** Update the `viminfo` option to save 1000 file marks and enable saving global marks.
**Solution:**
```vim
:set viminfo='1000,f1<CR>
```

### Exercise 14
**Title:** Limit Register Lines in Viminfo
**Concept:** Restricting the number of text lines saved per register to avoid bloating the viminfo file.
**Task:** Update `viminfo` to save 1000 file marks, enable global marks, and restrict saved register lines to a maximum of 500 lines.
**Solution:**
```vim
:set viminfo='1000,f1,<500<CR>
```

### Exercise 15
**Title:** Disable Highlight Search on Start
**Concept:** Preventing previous search highlighting from lingering when starting a new Vim instance.
**Task:** Add the parameter to disable `hlsearch` highlighting when starting Vim to your `viminfo` string.
**Solution:**
```vim
:set viminfo='1000,h<CR>
```

### Exercise 16
**Title:** Jump to Last Session Position
**Concept:** Returning to the exact location where you were editing when you last exited Vim.
**Task:** Jump to the mark Vim automatically creates when you exit.
**Solution:**
```vim
'0
```

### Exercise 17
**Title:** Check Saved Marks
**Concept:** Viewing the list of active marks, including historical marks '0 through '9.
**Task:** Open the list of all marks to find out where '0 to '9 will take you.
**Solution:**
```vim
:marks<CR>
```

### Exercise 18
**Title:** List Old Files
**Concept:** Viewing a list of recently edited files stored in viminfo.
**Task:** Display the numbered list of recently edited files.
**Solution:**
```vim
:oldfiles<CR>
```

### Exercise 19
**Title:** Edit a Specific Old File
**Concept:** Opening a file directly from the oldfiles list by referencing its index number.
**Task:** Edit the second file in the oldfiles list.
**Solution:**
```vim
:e #<2<CR>
```

### Exercise 20
**Title:** Split Window with an Old File
**Concept:** Opening a recently edited file in a new split window.
**Task:** Split the window and edit the third file in the oldfiles list.
**Solution:**
```vim
:split #<3<CR>
```

### Exercise 21
**Title:** Browse Old Files Interactively
**Concept:** Using an interactive prompt to select and open a file from the oldfiles list.
**Task:** Browse the oldfiles list interactively.
**Solution:**
```vim
:browse oldfiles<CR>
```

### Exercise 22
**Title:** Force Save Viminfo
**Concept:** Writing current session information to a specific viminfo file, overwriting it if it exists.
**Task:** Forcefully write viminfo data to `~/tmp/viminfo`.
**Solution:**
```vim
:wviminfo! ~/tmp/viminfo<CR>
```

### Exercise 23
**Title:** Force Read Viminfo
**Concept:** Importing viminfo data from a specific file and overwriting current session info.
**Task:** Forcefully read viminfo data from `~/tmp/viminfo`.
**Solution:**
```vim
:rviminfo! ~/tmp/viminfo<CR>
```

### Exercise 24
**Title:** Create a Session File
**Concept:** Saving the current window layout, buffers, and options to a session file.
**Task:** Create a session file named `vimbook.vim`.
**Solution:**
```vim
:mksession vimbook.vim<CR>
```

### Exercise 25
**Title:** Source a Session File
**Concept:** Loading a saved session file from within a running Vim instance.
**Task:** Restore the session from `vimbook.vim`.
**Solution:**
```vim
:source vimbook.vim<CR>
```

### Exercise 26
**Title:** Start Vim with a Session
**Concept:** Launching Vim directly into a previously saved session state.
**Task:** From the shell, start Vim and instruct it to read and restore the session file `vimbook.vim`.
**Solution:**
```bash
vim -S vimbook.vim<CR>
```

### Exercise 27
**Title:** Include Resize in Session Options
**Concept:** Ensuring that session files also restore the physical dimensions of the Vim window.
**Task:** Add the `resize` option to the `sessionoptions` setting.
**Solution:**
```vim
:set sessionoptions+=resize<CR>
```

### Exercise 28
**Title:** Cross-Platform Session Options
**Concept:** Making session files compatible across both Unix and MS-Windows systems.
**Task:** Add the `unix` and `slash` flags to `sessionoptions`.
**Solution:**
```vim
:set sessionoptions+=unix,slash<CR>
```

### Exercise 29
**Title:** Overwrite an Existing Session
**Concept:** Updating an existing session file with the current environment's state.
**Task:** Save the current session and forcefully overwrite the existing `~/.vim/secret.vim` session file.
**Solution:**
```vim
:mksession! ~/.vim/secret.vim<CR>
```

### Exercise 30
**Title:** Save Window View Automatically
**Concept:** Storing the view (like folds and line numbers) of a single window without providing a filename.
**Task:** Store the view for the current window and let Vim decide where to save it.
**Solution:**
```vim
:mkview<CR>
```

### Exercise 31
**Title:** Load Automatic Window View
**Concept:** Restoring a window view that was saved automatically.
**Task:** Load the default view for the current file.
**Solution:**
```vim
:loadview<CR>
```

### Exercise 32
**Title:** Save Numbered Window View
**Concept:** Saving up to 9 alternative numbered views for a single file.
**Task:** Store the current window's view as view number 1.
**Solution:**
```vim
:mkview 1<CR>
```

### Exercise 33
**Title:** Load Numbered Window View
**Concept:** Restoring a specific numbered view for the current file.
**Task:** Load the window view stored in slot 1.
**Solution:**
```vim
:loadview 1<CR>
```

### Exercise 34
**Title:** Save View to a Named File
**Concept:** Explicitly saving a window's view to a specific custom file path.
**Task:** Save the view of the current file to `~/.vim/main.vim`.
**Solution:**
```vim
:mkview ~/.vim/main.vim<CR>
```

### Exercise 35
**Title:** Restore View from a Named File
**Concept:** Sourcing a specific custom view file to restore the window state.
**Task:** Restore the view from `~/.vim/main.vim`.
**Solution:**
```vim
:source ~/.vim/main.vim<CR>
```

### Exercise 36
**Title:** Add a Modeline for C Code
**Concept:** Using a comment at the top or bottom of a file to specify Vim options uniquely for that file.
**Task:** Write a modeline formatted as a C comment `/* ... */` to set `shiftwidth` to 4.
**Solution:**
```vim
/* vim:set shiftwidth=4: */
```

### Exercise 37
**Title:** Configure Modeline Search Depth
**Concept:** Controlling how many lines at the top and bottom of a file Vim checks for modelines.
**Task:** Set Vim to inspect only the first and last 10 lines for modelines.
**Solution:**
```vim
:set modelines=10<CR>
```

### Exercise 38
**Title:** Disable Modelines
**Concept:** Turning off modeline processing for security when editing untrusted files.
**Task:** Switch off the `modeline` option.
**Solution:**
```vim
:set nomodeline<CR>
```

### Exercise 39
**Title:** Add a Modeline with an Escaped Colon
**Concept:** Using a backslash to escape colons inside the option values of a modeline.
**Task:** Write a modeline formatted as a C++ comment `// ...` setting `textwidth` to 72 and `dir` to `c:\tmp`. (Don't forget to escape the colon in the path!)
**Solution:**
```vim
// vim:set textwidth=72 dir=c\:\tmp:
```
