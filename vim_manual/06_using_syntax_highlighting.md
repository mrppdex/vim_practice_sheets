# INTERACTIVE VIM WORKSHEET: USING SYNTAX HIGHLIGHTING
Vim User Manual Reference: Chapter 6

> [!IMPORTANT]
> **Interactive Practice Worksheet:** This document is completely self-contained. Open it in Vim to practice the commands directly. 

## Overview
Black and white text can slow you down. Syntax highlighting brings files to life, making comments, keywords, and strings instantly recognizable. This chapter covers how to enable, configure, and troubleshoot syntax highlighting, as well as how to change color schemes and print colored text.

## Quick Reference
| Command / Option | Description |
| :--- | :--- |
| `:syntax enable` | Turn on syntax highlighting without overwriting custom colors. |
| `:syntax on` | Turn on syntax highlighting and overwrite custom colors with defaults. |
| `:syntax clear` | Temporarily clear syntax highlighting for the current buffer. |
| `:syntax off` | Completely disable syntax highlighting globally. |
| `:syntax manual` | Enable syntax highlighting but require manual activation per buffer. |
| `:set syntax=ON` | Activate syntax highlighting for the current buffer (when using manual mode). |
| `:set filetype` | Show the current filetype. |
| `:set filetype=python` | Manually set the filetype to Python (or any other language). |
| `:set background=dark` | Adjust default colors for a dark background. |
| `:set background=light` | Adjust default colors for a light background. |
| `CTRL-L` | Redraw the screen (useful if colors get messed up while scrolling). |
| `:colorscheme evening` | Change the active color scheme to "evening". |
| `:highlight Comment ctermfg=green` | Change the color of Comments to green in the terminal. |
| `:hardcopy` | Print the current file (with colors if supported). |
| `:TOhtml` | Convert the current file and its syntax highlighting into an HTML page. |

---

## Exercises

### Exercise 1: Enabling Syntax Highlighting
**Concept:** The most basic step to getting colors in Vim is enabling syntax. `syntax enable` turns on highlighting while keeping any custom color settings you may have already defined. 

**Task:** Enable syntax highlighting right now.

<details>
<summary>Solution</summary>

1. Ensure you are in Normal mode by pressing `<Esc>`.
2. Type `:syntax enable` and press `<Enter>`.
3. You should see the markdown formatting in this document become colored.
</details>

---

### Exercise 2: Permanently Enabling Syntax Highlighting
**Concept:** If you always want syntax highlighting, you shouldn't have to type `:syntax enable` every time you open Vim. You can add it to your configuration file (the `vimrc`).

**Task:** Write the command you would put in your `~/.vimrc` to enable syntax highlighting. Do not actually edit your `~/.vimrc` for this exercise, just type the command below.

```vim
" Type the command below this line:

```

<details>
<summary>Solution</summary>

1. Move your cursor below the comment line.
2. Press `o` to open a new line in Insert mode.
3. Type `syntax enable`.
4. Press `<Esc>` to return to Normal mode.
</details>

---

### Exercise 3: Conditional Syntax Highlighting (Terminal Colors)
**Concept:** Some older terminals don't support colors. If you only want Vim to attempt syntax highlighting when the terminal supports more than 1 color, you can use a conditional statement in your `vimrc` checking the `&t_Co` (terminal colors) option.

**Task:** Complete the Vimscript `if` statement below to enable syntax highlighting only if terminal colors are greater than 1.

```vim
" Complete the script:
if &t_Co > 1

endif
```

<details>
<summary>Solution</summary>

1. Move your cursor to the empty line inside the `if` block.
2. Press `S` to substitute the line (or `cc` to change it) and enter Insert mode with proper indentation.
3. Type `syntax enable`.
4. Press `<Esc>`.
</details>

---

### Exercise 4: Conditional Syntax Highlighting (GUI)
**Concept:** If you only want syntax highlighting when using the graphical version of Vim (GVim or MacVim), you don't put the command in `vimrc`. Instead, you put it in the GUI-specific configuration file.

**Task:** Identify the name of the file where you should place `:syntax enable` for GUI-only highlighting. Write the filename below.

```text
File name: 
```

<details>
<summary>Solution</summary>

1. Move your cursor after "File name: ".
2. Press `A` to append at the end of the line.
3. Type `~/.gvimrc` (or just `gvimrc`).
4. Press `<Esc>`.
</details>

---

### Exercise 5: Checking the Current Filetype
**Concept:** Vim uses the file's extension and contents to guess its "filetype" (e.g., python, html, c). It uses this filetype to determine which syntax rules to apply. Sometimes Vim guesses wrong or doesn't know the filetype at all. You can check what Vim thinks the filetype is.

**Task:** Check the filetype of this current document.

<details>
<summary>Solution</summary>

1. Ensure you are in Normal mode.
2. Type `:set filetype?` (don't forget the question mark) and press `<Enter>`.
3. Look at the bottom of your screen. It should say `filetype=markdown`.
</details>

---

### Exercise 6: Fixing Unrecognized Filetypes
**Concept:** If Vim doesn't recognize a file, `:set filetype?` will return `filetype=`. You can manually tell Vim what the filetype is by setting the option directly without the question mark.

**Task:** Pretend the code block below is an unrecognized Fortran file. Manually set the filetype to `fortran` right now in your Vim session. Note how the highlighting changes. 

```fortran
PROGRAM hello
  PRINT *, "Hello, World!"
END PROGRAM hello
```

<details>
<summary>Solution</summary>

1. Type `:set filetype=fortran` and press `<Enter>`.
2. Notice how the entire document's highlighting might shift because Vim now thinks this whole file is Fortran.
3. *Important:* Revert back by typing `:set filetype=markdown` and pressing `<Enter>`.
</details>

---

### Exercise 7: Exploring Available Syntax Types
**Concept:** Vim comes with hundreds of pre-configured syntax files. If you aren't sure what the exact name of a filetype is (e.g., is it `javascript` or `js`?), you can look in Vim's runtime directory.

**Task:** Run the command to explore the `$VIMRUNTIME/syntax` directory to see available syntax files.

<details>
<summary>Solution</summary>

1. Type `:Explore $VIMRUNTIME/syntax` and press `<Enter>`. (Alternatively, `:edit $VIMRUNTIME/syntax`).
2. You will see a file explorer listing files like `python.vim`, `html.vim`, etc. The name before `.vim` is the filetype.
3. Type `:bwipeout` or press `CTRL-^` to return to this worksheet.
</details>

---

### Exercise 8: Using Modelines for Filetypes
**Concept:** Sometimes a file doesn't have a standard extension. For example, a Makefile might just be named `build_script`. You can embed a special comment inside the file called a "modeline" to tell Vim exactly what syntax to use every time it opens the file.

**Task:** Add a Vim modeline to the top or bottom of the following simulated Makefile content to enforce the `make` syntax. Use the format `# vim: syntax=make`.

```make
# build script
all:
	gcc main.c -o main
```

<details>
<summary>Solution</summary>

1. Move to the first line inside the code block (`# build script`).
2. Press `o` to start a new line below it in Insert mode.
3. Type `# vim: syntax=make`.
4. Press `<Esc>`.
</details>

---

### Exercise 9: Fixing Hard-to-Read Colors (Background)
**Concept:** Vim tries to guess your terminal's background color. If you have a dark terminal but Vim thinks it's light, it will use dark colors for text (like dark blue), making it impossible to read. You fix this by explicitly setting the background option.

**Task:** Tell Vim you are using a dark background.

<details>
<summary>Solution</summary>

1. Type `:set background=dark` and press `<Enter>`.
2. The colors will adjust to be brighter and more legible on a dark background.
</details>

---

### Exercise 10: Resetting Syntax After Background Changes
**Concept:** If you change the `background` option *after* syntax highlighting has already been enabled, some colors might not update correctly. You can force Vim to recalculate the default colors based on the new background setting.

**Task:** Force a syntax reset to recalculate colors.

<details>
<summary>Solution</summary>

1. Type `:syntax reset` and press `<Enter>`.
</details>

---

### Exercise 11: Fixing Colors When Scrolling
**Concept:** To save time, Vim doesn't parse the entire file for syntax from the very beginning. It starts parsing near where you are viewing. Sometimes, scrolling quickly from bottom to top can cause the syntax parser to get confused, resulting in wrong colors.

**Task:** What is the keyboard shortcut to force Vim to redraw the screen and recalculate syntax for the current view? Try it now.

<details>
<summary>Solution</summary>

1. Press `CTRL-L` (Control and L simultaneously).
2. The screen will blink slightly as Vim redraws the text and fixes any parsing artifacts.
</details>

---

### Exercise 12: Changing the Color Scheme
**Concept:** Vim comes with several built-in color schemes that change the entire palette of your editor. A popular default dark theme is `evening`.

**Task:** Change your current color scheme to `evening`.

<details>
<summary>Solution</summary>

1. Type `:colorscheme evening` and press `<Enter>`.
2. Notice how the overall colors of the text and background change.
</details>

---

### Exercise 13: Exploring Color Schemes
**Concept:** You aren't limited to `evening`. You can try others like `morning`, `desert`, `blue`, or `pablo`. 

**Task:** Change your color scheme to `desert`.

<details>
<summary>Solution</summary>

1. Type `:colorscheme desert` and press `<Enter>`.
2. If you want to return to the default, you can usually type `:colorscheme default`.
</details>

---

### Exercise 14: Creating a Custom Color Scheme (Setup)
**Concept:** If no built-in scheme is perfect, you can create your own by copying an existing one and modifying it. On Unix/Linux, custom schemes live in `~/.vim/colors/`.

**Task:** Write the two bash commands required to create the `~/.vim/colors` directory and copy the `morning.vim` scheme into it as `mine.vim`.

```bash
# Type commands here:

```

<details>
<summary>Solution</summary>

1. Move your cursor under the comment.
2. Press `o` to insert a new line.
3. Type `mkdir -p ~/.vim/colors`
4. Press `<Enter>` to start a new line.
5. Type `cp $VIMRUNTIME/colors/morning.vim ~/.vim/colors/mine.vim`
6. Press `<Esc>`.
</details>

---

### Exercise 15: The Highlight Command (ctermfg)
**Concept:** Inside a color scheme file, the `:highlight` command (or `:hi`) defines colors. `ctermfg` stands for "Color Terminal Foreground". You can use it to change the text color of specific syntax groups.

**Task:** Change the color of all `Comment` elements to `green` for color terminals right now.

<details>
<summary>Solution</summary>

1. Type `:highlight Comment ctermfg=green` and press `<Enter>`.
2. Look at the HTML/XML comment tags or Vimscript quotes in this document; they should now be green.
</details>

---

### Exercise 16: The Highlight Command (guifg)
**Concept:** If you are using the graphical version of Vim (GVim), `ctermfg` won't do anything. You need to use `guifg` (GUI Foreground) instead. You can chain these arguments together in a single command.

**Task:** Write a single highlight command that sets the `Comment` group to `green` for BOTH color terminals and the GUI. Write it below.

```vim
" Write highlight command here:

```

<details>
<summary>Solution</summary>

1. Move cursor below the comment.
2. Press `o` to insert.
3. Type `highlight Comment ctermfg=green guifg=green`
4. Press `<Esc>`.
</details>

---

### Exercise 17: Highlight Attributes (Bold/Underline)
**Concept:** You can also change text formatting using `cterm` or `gui` attributes, such as `bold`, `underline`, or `reverse`.

**Task:** Make all `String` elements (like text inside quotes) bold and underlined for color terminals.

<details>
<summary>Solution</summary>

1. Type `:highlight String cterm=bold,underline` and press `<Enter>`.
2. Look at this word: "test string". If your terminal supports it, the quotes and text should now be bold and underlined.
</details>

---

### Exercise 18: Testing Colors
**Concept:** Vim provides a built-in script to test all standard colors and highlight groups so you can see what they look like on your screen.

**Task:** Run the built-in color test script.

<details>
<summary>Solution</summary>

1. Type `:runtime syntax/colortest.vim` and press `<Enter>`.
2. A new window will split open showing various color combinations.
3. When you are done looking, type `:q` to close that window.
</details>

---

### Exercise 19: Temporarily Clearing Syntax
**Concept:** Syntax highlighting takes processing power. On very large or complex files, it might slow Vim down. You can temporarily clear the syntax highlighting to speed things up without disabling the feature globally.

**Task:** Clear the syntax highlighting for this buffer.

<details>
<summary>Solution</summary>

1. Type `:syntax clear` and press `<Enter>`.
2. The text will instantly turn black and white (or your terminal's default monochrome).
3. To get colors back, type `:set filetype=markdown`.
</details>

---

### Exercise 20: Completely Disabling Syntax Globally
**Concept:** If you want to turn off syntax highlighting entirely for all files and all buffers, `:syntax clear` isn't enough. You need to turn the engine off.

**Task:** Turn syntax highlighting completely off.

<details>
<summary>Solution</summary>

1. Type `:syntax off` and press `<Enter>`.
2. Highlighting is now disabled globally.
3. Turn it back on for the rest of the exercises by typing `:syntax enable`.
</details>

---

### Exercise 21: Manual Syntax Mode
**Concept:** If you want syntax highlighting available, but you don't want Vim to automatically highlight files when you open them (perhaps to save time on large files), you can use manual mode.

**Task:** Set syntax highlighting to manual mode.

<details>
<summary>Solution</summary>

1. Type `:syntax manual` and press `<Enter>`.
2. Now, when you open new files, they will be monochrome by default, but the syntax engine is still loaded in the background.
</details>

---

### Exercise 22: Activating Manual Syntax
**Concept:** When you are in manual mode (`:syntax manual`), opening a file doesn't highlight it. You must explicitly tell Vim to highlight the current buffer.

**Task:** Assuming you are in manual mode, what command do you type to turn on syntax for just the current buffer? Write it below.

```vim
" Turn on syntax for this buffer only:

```

<details>
<summary>Solution</summary>

1. Move cursor below the comment.
2. Press `o`.
3. Type `set syntax=ON`
4. Press `<Esc>`.
</details>

---

### Exercise 23: Printing the File
**Concept:** Vim can send the current file directly to a printer. If you have a color printer, it will print with the syntax highlighting colors. (Note: On Unix, this requires a PostScript printer).

**Task:** Execute the command to print the entire current file. (You can abort the print dialog if one pops up).

<details>
<summary>Solution</summary>

1. Type `:hardcopy` and press `<Enter>`.
2. A print dialog may appear depending on your operating system.
</details>

---

### Exercise 24: Printing a Range of Lines
**Concept:** You don't have to print the whole file. You can select a range of lines using Visual mode and print only those.

**Task:** Print only the text in the code block below.

```text
Print this line.
And this line.
But not the rest of the file.
```

<details>
<summary>Solution</summary>

1. Move your cursor to the line `Print this line.`.
2. Press `v` to enter Visual mode.
3. Press `j` twice to move down and highlight all three lines.
4. Type `:hardcopy`. (The command line will automatically show `:'<,'>hardcopy`).
5. Press `<Enter>`.
</details>

---

### Exercise 25: Converting to HTML
**Concept:** If you don't have a PostScript printer on Unix, or you just want to share your beautifully colored code on the web, Vim can convert the current buffer into an HTML file, preserving all the syntax highlighting.

**Task:** Convert this entire worksheet into an HTML document.

<details>
<summary>Solution</summary>

1. Type `:TOhtml` and press `<Enter>`.
2. Vim will split the window and generate a large HTML file containing the text and CSS to match your current color scheme.
</details>

---

### Exercise 26: Saving the HTML Output
**Concept:** After running `:TOhtml`, Vim creates the HTML in a new, unsaved buffer. You need to write it to disk.

**Task:** You are currently in the new HTML buffer created in Exercise 25. Save it to your current directory as `worksheet.html` and close the HTML buffer.

<details>
<summary>Solution</summary>

1. In the HTML split window, type `:write worksheet.html` and press `<Enter>`.
2. Type `:q` to close the HTML split window and return to this markdown file.
</details>

---

### Exercise 27: The Old Way to HTML
**Concept:** In older versions of Vim, or if `:TOhtml` fails for some reason, you can manually source the Vimscript that performs the HTML conversion.

**Task:** Run the source command to execute the HTML conversion script located in `$VIMRUNTIME`.

<details>
<summary>Solution</summary>

1. Type `:source $VIMRUNTIME/syntax/2html.vim` and press `<Enter>`.
2. It does the exact same thing as `:TOhtml`. Type `:q!` to close the newly generated window without saving.
</details>

---

### Exercise 28: Fixing Colors on White Paper
**Concept:** If you use a dark background (`:set background=dark`), your text colors are probably light (yellow, light blue, white). If you print this on white paper using `:hardcopy`, it will be unreadable. Vim normally adjusts this automatically, but you can test how it looks by temporarily switching backgrounds.

**Task:** Switch to a light background, notice how the colors change to darker variants, then switch back to dark.

<details>
<summary>Solution</summary>

1. Type `:set background=light` and press `<Enter>`.
2. Observe the darker text colors.
3. Type `:set background=dark` and press `<Enter>` to return to normal.
</details>

---

### Exercise 29: Identifying the Highlight Group
**Concept:** If you want to change the color of a specific piece of text (like a string or a keyword), you first need to know what "Highlight Group" Vim assigns to it. While advanced, you can usually guess (e.g., `String`, `Comment`, `Keyword`, `Function`).

**Task:** Look at the word `function` in the code block below. Guess the highlight group it belongs to and write it below.

```javascript
function hello() {
    console.log("world");
}
```

```text
Highlight Group: 
```

<details>
<summary>Solution</summary>

1. Move cursor after "Highlight Group: "
2. Press `A`.
3. Type `Keyword` (or `Function` or `Statement` — in JS, `function` is a Keyword or Statement).
4. Press `<Esc>`.
</details>

---

### Exercise 30: Customizing the Status Line Color
**Concept:** The `:highlight` command isn't just for code syntax; it also controls the colors of Vim's UI elements, like the StatusLine at the bottom of the screen.

**Task:** Change the `StatusLine` highlight group to have a white foreground (`ctermfg=white`) and a blue background (`ctermbg=blue`).

<details>
<summary>Solution</summary>

1. Type `:highlight StatusLine ctermfg=white ctermbg=blue` and press `<Enter>`.
2. If you have a status line visible (enable with `:set laststatus=2`), it will change to white text on a blue background.
</details>

---

### Exercise 31: Reverting All Custom Highlights
**Concept:** If you've been playing with the `:highlight` command and have made a mess of your colors, you can easily wipe out all custom highlights and restore the defaults for your current color scheme.

**Task:** Reload your color scheme to wipe out the custom green comments and blue status lines we made in previous exercises.

<details>
<summary>Solution</summary>

1. Type `:colorscheme default` (or `:colorscheme evening` if you were using that) and press `<Enter>`.
2. Re-applying a colorscheme resets all custom `:highlight` overrides back to the scheme's defaults.
</details>

---

## Summary
You now know how to toggle syntax highlighting, force Vim to recognize specific filetypes, adjust colors for dark/light backgrounds, switch color schemes, customize individual highlight groups, and export your colored code to print or HTML. These tools make Vim an incredibly vibrant and readable editor.
