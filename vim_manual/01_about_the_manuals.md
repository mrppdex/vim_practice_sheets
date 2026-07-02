# Chapter 01: About the manuals — Practice Worksheet

## Introduction
This worksheet provides practical exercises to master the concepts introduced in Chapter 01 of the Vim user manual. By completing these exercises, you will become comfortable with navigating Vim's built-in help system, verifying your installation and configuration, and accessing the Vim tutor.

## Quick Reference
- `CTRL-]` : Jump to a subject under the cursor (follow link).
- `CTRL-O` : Jump back to the previous location.
- `:help` : Open the Vim help system.
- `:set compatible?` : Check if Vim is running in Vi-compatible mode.
- `:scriptnames` : List all sourced Vim script files.

## Exercises

### Exercise 1: Follow a Help Link
**Concept:** Navigating between manual pages using hyperlinks.
**Task:** With your cursor positioned on a hyperlinked word (such as a word enclosed in vertical bars), jump to that subject.
**Solution:**
```text
CTRL-]
```

### Exercise 2: Return from a Help Link
**Concept:** Returning to your previous position after following a link.
**Task:** After jumping to a new help subject, return to where you were before.
**Solution:**
```text
CTRL-O
```

### Exercise 3: Multiple Jumps Back
**Concept:** The jump list remembers multiple locations.
**Task:** If you have followed three links deep into the help system, jump back twice to return to the first link you followed.
**Solution:**
```text
CTRL-O
CTRL-O
```

### Exercise 4: Open General Help
**Concept:** Accessing the main help documentation.
**Task:** Open the main Vim help index.
**Solution:**
```text
:help<CR>
```

### Exercise 5: Search Help for Specific Link Text
**Concept:** Looking up a specific hyperlink directly.
**Task:** Open the help documentation specifically for the topic "bars".
**Solution:**
```text
:help bars<CR>
```

### Exercise 6: Disable Help Concealment
**Concept:** Vim can hide syntax characters like vertical bars and stars in help files.
**Task:** Change the setting so that hidden characters in help files become visible.
**Solution:**
```text
:set conceallevel=0<CR>
```

### Exercise 7: Show Help Bars
**Concept:** Help bars might use the same color as the background, making them invisible.
**Task:** Link the `HelpBar` highlight group to the `Normal` highlight group so they appear as regular text.
**Solution:**
```text
:hi link HelpBar Normal<CR>
```

### Exercise 8: Show Help Stars
**Concept:** Help stars (indicating targets) might also be invisible.
**Task:** Link the `HelpStar` highlight group to the `Normal` highlight group to make them visible.
**Solution:**
```text
:hi link HelpStar Normal<CR>
```

### Exercise 9: Unix Vim Configuration Copy
**Concept:** Setting up a proper vimrc file on Unix systems.
**Task:** Run an external shell command from inside Vim to copy the example vimrc file to your home directory on a Unix system.
**Solution:**
```text
:!cp -i $VIMRUNTIME/vimrc_example.vim ~/.vimrc<CR>
```

### Exercise 10: Windows Vim Configuration Copy
**Concept:** Setting up a proper vimrc file on Windows/DOS systems.
**Task:** Run an external command from inside Vim to copy the example vimrc file to your Vim installation directory on Windows.
**Solution:**
```text
:!copy $VIMRUNTIME/vimrc_example.vim $VIM/_vimrc<CR>
```

### Exercise 11: Amiga Vim Configuration Copy
**Concept:** Setting up a proper vimrc file on Amiga systems.
**Task:** Run an external command from inside Vim to copy the example vimrc file on Amiga.
**Solution:**
```text
:!copy $VIMRUNTIME/vimrc_example.vim $VIM/.vimrc<CR>
```

### Exercise 12: Check Compatibility Mode
**Concept:** Modern Vim features require Vi-compatibility to be switched off.
**Task:** Query the current value of the 'compatible' option.
**Solution:**
```text
:set compatible?<CR>
```

### Exercise 13: View Sourced Scripts
**Concept:** Troubleshooting configuration by seeing which scripts have loaded.
**Task:** List all the script files that have been sourced by Vim in the current session.
**Solution:**
```text
:scriptnames<CR>
```

### Exercise 14: Search Help for Vimrc
**Concept:** Finding more information about Vim configuration files.
**Task:** Look up the help documentation for "vimrc".
**Solution:**
```text
:help vimrc<CR>
```

### Exercise 15: Search Help for Compatibility Defaults
**Concept:** Understanding how the compatible option defaults behave.
**Task:** Look up the help documentation for "compatible-default".
**Solution:**
```text
:help compatible-default<CR>
```

### Exercise 16: Find Info on Easy Vim
**Concept:** Learning about "evim", the click-and-type editor mode.
**Task:** Look up the help documentation for "evim-keys".
**Solution:**
```text
:help evim-keys<CR>
```

### Exercise 17: Start Vim Tutor (Unix/Shell)
**Concept:** Accessing the interactive tutorial.
**Task:** From your system shell (not inside Vim), start the Vim tutor.
**Solution:**
```text
vimtutor<CR>
```

### Exercise 18: Start Vim Tutor in French (Unix/Shell)
**Concept:** Accessing translated versions of the Vim tutor.
**Task:** From your system shell, start the French version of the Vim tutor.
**Solution:**
```text
vimtutor fr<CR>
```

### Exercise 19: View Notation Explanation
**Concept:** Understanding how the manuals are formatted.
**Task:** Open the help section that explains the notation used in the manuals.
**Solution:**
```text
:help notation<CR>
```

### Exercise 20: Start GUI Vim Tutor (Unix/Shell Method 1)
**Concept:** Running the tutorial in a graphical Vim window.
**Task:** From your system shell on Unix, start the GUI version of the Vim tutor using the standalone command.
**Solution:**
```text
gvimtutor<CR>
```

### Exercise 21: Start GUI Vim Tutor (Unix/Shell Method 2)
**Concept:** Running the tutorial in a graphical Vim window via flag.
**Task:** From your system shell on Unix, start the GUI version of the Vim tutor using the standard command with a flag.
**Solution:**
```text
vimtutor -g<CR>
```

### Exercise 22: Start Vim Tutor (OpenVMS)
**Concept:** Accessing the tutorial on the OpenVMS operating system.
**Task:** From an OpenVMS prompt, start the Vim tutor.
**Solution:**
```text
@VIM:vimtutor<CR>
```

### Exercise 23: Start Vim Tutor in French (OpenVMS)
**Concept:** Accessing translated tutorials on OpenVMS.
**Task:** From an OpenVMS prompt, start the French Vim tutor.
**Solution:**
```text
@VIM:vimtutor fr<CR>
```

### Exercise 24: Manually Copy Tutor File
**Concept:** Duplicating the tutor file manually on unsupported systems.
**Task:** From the shell, run Vim with arguments to open the tutor file, save it as TUTORCOPY, and quit.
**Solution:**
```text
vim -u NONE -c 'e $VIMRUNTIME/tutor/tutor' -c 'w! TUTORCOPY' -c 'q'<CR>
```

### Exercise 25: Manually Copy Translated Tutor File
**Concept:** Duplicating a specific language tutor manually.
**Task:** From the shell, run Vim with arguments to open the French tutor file, save it as TUTORCOPY, and quit.
**Solution:**
```text
vim -u NONE -c 'e $VIMRUNTIME/tutor/tutor.fr' -c 'w! TUTORCOPY' -c 'q'<CR>
```

### Exercise 26: Edit Manually Copied Tutor
**Concept:** Opening the copied tutor in a clean environment.
**Task:** From the shell, edit TUTORCOPY with Vim, ensuring no plugins are loaded and compatibility is off.
**Solution:**
```text
vim -u NONE -c "set nocp" TUTORCOPY<CR>
```

### Exercise 27: Delete Manually Copied Tutor
**Concept:** Cleaning up after completing the manual tutorial on Windows/DOS.
**Task:** From the system shell (e.g., DOS prompt), delete the TUTORCOPY file.
**Solution:**
```text
del TUTORCOPY<CR>
```

### Exercise 28: View Copyright Information
**Concept:** Reading the legal terms of the Vim manuals.
**Task:** Open the help documentation for the manual's copyright.
**Solution:**
```text
:help manual-copyright<CR>
```

### Exercise 29: Read about Uganda Donation
**Concept:** Discovering the charityware nature of Vim.
**Task:** Open the help documentation regarding donations to AIDS victims in Uganda (iccf).
**Solution:**
```text
:help iccf<CR>
```

### Exercise 30: Find Info on Help Highlighting
**Concept:** Understanding how Vim colors hidden characters in help files.
**Task:** Open the help documentation for the "hl-Ignore" highlighting group.
**Solution:**
```text
:help hl-Ignore<CR>
```

### Exercise 31: Jump to Next Chapter
**Concept:** Proceeding to the next logical step in the manual.
**Task:** Open the help documentation for chapter 2 directly.
**Solution:**
```text
:help usr_02.txt<CR>
```

### Exercise 32: Learn About Conceal Feature
**Concept:** Understanding the feature that hides certain text characters.
**Task:** Look up the help documentation for "conceal".
**Solution:**
```text
:help conceal<CR>
```
