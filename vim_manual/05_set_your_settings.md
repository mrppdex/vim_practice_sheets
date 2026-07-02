# INTERACTIVE VIM WORKSHEET: SET YOUR SETTINGS
Vim User Manual Reference: Chapter 5

> [!IMPORTANT]
> **Interactive Practice Worksheet:** This document is completely self-contained. Open it in Vim to practice the commands directly. 

## Overview
Vim is incredibly customizable. This chapter covers how to change options, create keyboard shortcuts (mappings), install plugins, and make these settings permanent by saving them to your `vimrc` file.

## Quick Reference
| Command / Option | Description |
| :--- | :--- |
| `:edit $MYVIMRC` | Edit your personal Vim configuration file. |
| `:set {option}` | Turn a boolean option ON (e.g., `:set autoindent`). |
| `:set no{option}` | Turn a boolean option OFF (e.g., `:set noautoindent`). |
| `:set {option}&` | Reset an option to its default value (e.g., `:set wrap&`). |
| `:set {option}+={val}`| Append a value to a string option (e.g., `:set iskeyword+=-`). |
| `:set {option}-={val}`| Remove a value from a string option. |
| `:options` | Open an interactive window to view and change all options. |
| `:map {key} {commands}` | Create a custom keyboard shortcut for Normal mode. |
| `:filetype plugin on` | Enable filetype-specific plugins. |
| `:helptags {dir}` | Generate help tags after installing a new plugin's documentation. |

---

## Exercises

### Exercise 1: Finding Your vimrc
**Concept:** When Vim starts, it reads a configuration file called `vimrc`. On Unix/macOS, this is usually `~/.vimrc`. Vim provides a handy variable `$MYVIMRC` that points to it.

**Task:** How do you quickly open your vimrc file from inside Vim?

```text
Command: 
```

<details>
<summary>Solution</summary>

1. Type `a` to append.
2. Type `:edit $MYVIMRC`.
3. Press `<Esc>`. 
*(Note: If you actually execute this command now, it will open your vimrc. You can type `CTRL-O` to jump back here afterwards).*
</details>

---

### Exercise 2: Boolean Options
**Concept:** Boolean options are either on or off. You turn them on with `:set name` and off with `:set noname`.

**Task:** Turn on the `ruler` option (which shows line/col numbers at the bottom right), then turn it off.

<details>
<summary>Solution</summary>

1. Type `:set ruler` and press `<Enter>`. Check the bottom right of your screen.
2. Type `:set noruler` and press `<Enter>`. The coordinates disappear.
3. (Turn it back on with `:set ruler` if you like it!).
</details>

---

### Exercise 3: Value Options
**Concept:** Some options take a number or string. You use `=` to set them.

**Task:** The `history` option determines how many previous commands Vim remembers. Set your history to remember 1000 commands.

<details>
<summary>Solution</summary>

1. Type `:set history=1000` and press `<Enter>`.
2. To verify it worked, you can type `:set history?` (with a question mark) to ask Vim what the current value is.
</details>

---

### Exercise 4: Showing Incomplete Commands
**Concept:** The `showcmd` option displays the keys you are typing in the bottom right corner before the command is finished (e.g., if you type `d`, it waits for a motion and displays the `d`).

**Task:** Enable `showcmd`, then start typing a delete command.

<details>
<summary>Solution</summary>

1. Type `:set showcmd` and press `<Enter>`.
2. Type `d` and look at the bottom right of your screen (next to the ruler). You should see the `d` waiting there.
3. Press `<Esc>` to cancel the command.
</details>

---

### Exercise 5: Wrapping Long Lines
**Concept:** By default, Vim wraps long lines so they fit on the screen. If you deal with log files or wide tables, you might prefer the text to run off the edge of the screen.

**Task:** Turn off line wrapping. Notice how the long line below behaves.

```text
This is an incredibly long line that is designed to demonstrate what happens when text goes off the edge of the screen and you have wrapping turned off. You will have to scroll to read the end!
```

<details>
<summary>Solution</summary>

1. Type `:set nowrap` and press `<Enter>`. 
2. Move your cursor down to the long line and press `$` to jump to the end. The screen will scroll horizontally!
3. Type `:set wrap` to return things to normal.
</details>

---

### Exercise 6: Wrapping Movement Keys
**Concept:** By default, pressing `l` (right) or `<Right>` at the end of a line stops there. You can configure Vim so that moving right at the end of a line wraps around to the start of the next line using the `whichwrap` option.

**Task:** Allow the `<Right>` and `<Left>` keys to wrap to the next/previous line.

<details>
<summary>Solution</summary>

1. Type `:set whichwrap=<,>` and press `<Enter>`.
2. Go to the end of a line and press the Right Arrow key. You will wrap to the next line!
</details>

---

### Exercise 7: Viewing Invisible Characters (Tabs and Spaces)
**Concept:** The `list` option makes invisible characters (like tabs and trailing spaces) visible.

**Task:** Turn on `list` to inspect the hidden characters in the box below.

```text
Here is a tab:	And a trailing space: 
```

<details>
<summary>Solution</summary>

1. Type `:set list` and press `<Enter>`.
2. Notice the tab becomes `^I` and a `$` appears at the absolute end of the line, showing you exactly where the trailing space is.
3. Type `:set nolist` to turn it off.
</details>

---

### Exercise 8: Customizing Invisible Characters
**Concept:** You can make `list` look much prettier by changing the `listchars` option.

**Task:** Set tabs to look like `>---` and trailing spaces to look like `-`.

<details>
<summary>Solution</summary>

1. Type `:set listchars=tab:>-,trail:-` and press `<Enter>`.
2. Type `:set list` to turn it on.
3. Look at the box in the previous exercise again. It looks much better!
4. Type `:set nolist` to turn it off.
</details>

---

### Exercise 9: What is a Word? (iskeyword)
**Concept:** The `iskeyword` option defines which characters belong to a "word" when using the `w` or `e` commands. By default, a dash (`-`) is punctuation, not part of a word.

**Task:** Add the dash (`-`) to `iskeyword` so that `kebab-case-variable` is treated as a single word.

```text
kebab-case-variable
```

<details>
<summary>Solution</summary>

1. Place cursor on `k` in `kebab`. Press `w`. Notice it stops at the dash.
2. Type `:set iskeyword+=-` (plus equals dash) and press `<Enter>`.
3. Go back to `k`. Press `w`. Notice it now skips the entire `kebab-case-variable` because the dashes are considered word characters!
</details>

---

### Exercise 10: Removing from an Option
**Concept:** You can use `-=` to remove a value from a string option.

**Task:** Remove the underscore (`_`) from `iskeyword` so `snake_case` variables are treated as three separate words.

```text
snake_case_variable
```

<details>
<summary>Solution</summary>

1. Type `:set iskeyword-=_` (minus equals underscore) and press `<Enter>`.
2. Place cursor on `s`. Press `w`. Notice it stops at the underscore!
</details>

---

### Exercise 11: Resetting Options to Default
**Concept:** If you mess up an option and want to restore its factory default, append an `&` to the option name.

**Task:** Reset `iskeyword` back to its default value.

<details>
<summary>Solution</summary>

1. Type `:set iskeyword&` and press `<Enter>`.
2. Dashes and underscores will return to their normal behavior.
</details>

---

### Exercise 12: The Interactive Options Window
**Concept:** You don't have to memorize all options. You can browse and edit them interactively.

**Task:** Open the options window.

<details>
<summary>Solution</summary>

1. Type `:options` and press `<Enter>`.
2. A new window opens. You can scroll through it. Pressing `<Enter>` on an option toggles it or lets you edit its value!
3. Type `:q` to close the options window.
</details>

---

### Exercise 13: Creating a Simple Mapping
**Concept:** A mapping binds a sequence of Vim keystrokes to a single key trigger. You use `:map {trigger} {commands}`.

**Task:** Create a mapping so that pressing `F5` wraps the current word in curly braces `{}`.

<details>
<summary>Solution</summary>

1. Type `:map <F5> i{<Esc>ea}<Esc>` and press `<Enter>`. 
*(Breakdown: insert '{', exit insert, go to end of word, append '}', exit insert).*
2. Place your cursor on the word `test` below.
3. Press `F5`. It becomes `{test}`!
</details>

```text
test
```

---

### Exercise 14: The Leader Key (Mapping with Backslash)
**Concept:** You shouldn't map over existing useful keys (like `w` or `d`). Instead, Vim users often use a prefix key for custom commands. By default, `\` (backslash) is a great prefix.

**Task:** Map `\p` to wrap a word in parentheses `()`.

<details>
<summary>Solution</summary>

1. Type `:map \p i(<Esc>ea)<Esc>` and press `<Enter>`.
2. Place cursor on `test` below.
3. Quickly type `\p`. It becomes `(test)`!
</details>

```text
test
```

---

### Exercise 15: Viewing Active Mappings
**Concept:** If you type `:map` without arguments, Vim lists all currently active mappings.

**Task:** View your mappings to see the F5 and \p mappings you just created.

<details>
<summary>Solution</summary>

1. Type `:map` and press `<Enter>`.
2. You will see a list of shortcuts. Press `q` to exit the list.
</details>

---

### Exercise 16: More Room for Messages
**Concept:** If Vim commands output a lot of text, you get the annoying `Press ENTER or type command to continue` prompt. You can give the command line more vertical space.

**Task:** Increase the command line height to 3 lines.

<details>
<summary>Solution</summary>

1. Type `:set cmdheight=3` and press `<Enter>`.
2. Notice the space at the bottom of the screen expands.
3. Type `:set cmdheight=1` to return it to normal.
</details>

---

### Exercise 17: Where do Plugins Live?
**Concept:** Plugins are simply Vim script files ending in `.vim` that you drop into a specific folder. 

**Task:** What is the standard folder path for global plugins on Unix/macOS systems?

```text
Answer: 
```

<details>
<summary>Solution</summary>

1. Append text to the line above.
2. The answer is `~/.vim/plugin/`.
</details>

---

### Exercise 18: Filetype Plugins
**Concept:** Some plugins should only run for specific file types (e.g., a Python indentation script shouldn't run in an HTML file). These go in `~/.vim/ftplugin/`.

**Task:** What command enables Vim's built-in filetype detection and filetype plugins?

```text
Command: 
```

<details>
<summary>Solution</summary>

1. Append text to the line above.
2. The command is `:filetype plugin on`.
</details>

---

### Exercise 19: Installing Plugin Help Documentation
**Concept:** When you download a plugin, it often comes with a `.txt` help file. You place this file in `~/.vim/doc/`. However, Vim won't know about it until you generate the help index tags.

**Task:** What command tells Vim to scan the doc folder and update the help index?

```text
Command: 
```

<details>
<summary>Solution</summary>

1. Append text to the line above.
2. The command is `:helptags ~/.vim/doc`.
</details>

---

### Exercise 20: Finding Help for Options
**Concept:** You can find the official documentation for any option using `:help`. You must wrap the option name in single quotes!

**Task:** Open the help documentation for the `history` option.

<details>
<summary>Solution</summary>

1. Type `:help 'history'` and press `<Enter>`.
2. Type `:q` to close the help window.
</details>

---

## Summary
You now know how to bend Vim to your will. You can tweak how it looks (`list`, `ruler`), how it behaves (`wrap`, `iskeyword`), and create powerful keyboard shortcuts (`:map`). Best of all, by putting these commands in your `~/.vimrc`, they will be automatically applied every time you open Vim!
