# INTERACTIVE VIM WORKSHEET: THE FIRST STEPS IN VIM
Vim User Manual Reference: Chapter 2

> [!IMPORTANT]
> **Interactive Practice Worksheet:** This document is completely self-contained. Open it in Vim to practice the commands directly. 

## Overview
This chapter provides the fundamental survival skills for Vim. You will learn how to switch between Normal and Insert modes, move your cursor without the arrow keys, delete text, undo mistakes, append text, and find help when you get stuck. These commands form the absolute foundation of your Vim journey.

## Quick Reference
| Command / Option | Description |
| :--- | :--- |
| `i` | Enter Insert mode before the cursor. |
| `<Esc>` | Return to Normal mode. |
| `:set showmode` | Display the current mode at the bottom of the window. |
| `h` `j` `k` `l` | Move left, down, up, right. |
| `x` | Delete the character under the cursor. |
| `dd` | Delete the entire line under the cursor. |
| `J` | Join the current line with the line below it. |
| `u` | Undo the last change. |
| `CTRL-R` | Redo the last undone change. |
| `U` | Undo all recent changes on the current line. |
| `a` | Enter Insert mode after the cursor (append). |
| `o` | Open a new line below the cursor and enter Insert mode. |
| `O` | Open a new line above the cursor and enter Insert mode. |
| `3x`, `9k` | Precede commands with a number (count) to multiply their effect. |
| `ZZ` | Save the file and exit Vim. |
| `:q!` | Quit without saving (discard changes). |
| `:e!` | Discard changes and reload the original file from disk. |
| `:help` | Open the main help window. |
| `CTRL-]` / `CTRL-T` | Jump to a help tag (link) / jump back to previous location. |

---

## Exercises

### Exercise 1: Entering Insert Mode
**Concept:** By default, Vim starts in Normal mode, where keys are commands. To type text, you must enter Insert mode by pressing `i`. 

**Task:** Insert the word "Hello" at the beginning of the blank line below.

```text
 
```

<details>
<summary>Solution</summary>

1. Move your cursor to the empty line inside the code block.
2. Press `i`. Notice `-- INSERT --` might appear at the bottom.
3. Type `Hello`.
4. Press `<Esc>` to return to Normal mode.
</details>

---

### Exercise 2: Getting Out of Trouble
**Concept:** Beginners often forget which mode they are in. Pressing `<Esc>` guarantees you return to Normal mode. If Vim beeps, you are already in Normal mode.

**Task:** Press `i` to enter Insert mode, then mash random keys, and finally use `<Esc>` to get back to safety.

<details>
<summary>Solution</summary>

1. Press `i`.
2. Type `adkfjalfkj`.
3. Press `<Esc>`. You are now safe in Normal mode.
4. Press `u` to undo the gibberish.
</details>

---

### Exercise 3: Showing the Current Mode
**Concept:** Sometimes Vim doesn't clearly display when you are in Insert mode. You can tell Vim to always display your current mode at the bottom of the screen.

**Task:** Enable the `showmode` setting.

<details>
<summary>Solution</summary>

1. Ensure you are in Normal mode (`<Esc>`).
2. Type `:set showmode` and press `<Enter>`.
3. Press `i` to enter Insert mode; you should see `-- INSERT --` at the bottom left.
4. Press `<Esc>`.
</details>

---

### Exercise 4: Basic Movement (h and l)
**Concept:** The fastest way to move is keeping your hands on the home row. `h` moves left, and `l` (lowercase L) moves right.

**Task:** Using only `h` and `l`, move the cursor from the `X` to the `Y` in the line below. Do not use arrow keys.

```text
X --------- Y
```

<details>
<summary>Solution</summary>

1. Place cursor on `X`.
2. Press `l` repeatedly to move right until you reach `Y`.
3. Press `h` repeatedly to move back to `X`.
</details>

---

### Exercise 5: Basic Movement (j and k)
**Concept:** For vertical movement on the home row, `j` moves down, and `k` moves up. A good mnemonic: 'j' points down like an arrow.

**Task:** Move from the top `A` to the bottom `B` and back up, using only `j` and `k`.

```text
A
|
|
B
```

<details>
<summary>Solution</summary>

1. Place cursor on `A`.
2. Press `j` three times to reach `B`.
3. Press `k` three times to reach `A`.
</details>

---

### Exercise 6: Deleting Characters (x)
**Concept:** The `x` command deletes the single character directly under your cursor. It's like the Delete key on a standard keyboard.

**Task:** Delete the extra X's in the word below so it spells "programming".

```text
proXgramXXming
```

<details>
<summary>Solution</summary>

1. Use `l` to move the cursor to the first `X`.
2. Press `x`. (Result: programXXming)
3. Move to the next `X`.
4. Press `x` twice.
</details>

---

### Exercise 7: Deleting Lines (dd)
**Concept:** The `dd` command deletes the entire line your cursor is currently on. The lines below it will shift up to fill the gap.

**Task:** Delete the bad line in the poem below.

```text
Roses are red,
Violets are blue,
THIS LINE IS TERRIBLE AND MUST BE DELETED,
Vim is awesome,
And so are you.
```

<details>
<summary>Solution</summary>

1. Move your cursor anywhere on the line `THIS LINE IS TERRIBLE AND MUST BE DELETED,`.
2. Press `d` twice quickly (`dd`).
</details>

---

### Exercise 8: Joining Lines (J)
**Concept:** Sometimes a line break is in the wrong place. The `J` (Shift+j) command joins the current line with the line below it, removing the line break and replacing it with a space.

**Task:** Join the two lines below into a single sentence.

```text
A young intelligent
turtle
```

<details>
<summary>Solution</summary>

1. Place your cursor anywhere on the line `A young intelligent`.
2. Press `J` (Shift+j). 
3. The result is `A young intelligent turtle`.
</details>

---

### Exercise 9: Undoing Changes (u)
**Concept:** If you make a mistake, `u` undoes the last change. 

**Task:** Delete the word "mistake" using `x`, then bring it back.

```text
This is a mistake.
```

<details>
<summary>Solution</summary>

1. Move your cursor to the `m` in mistake.
2. Press `x` 7 times to delete it.
3. Press `u` once to bring back the last deleted letter `e`.
4. Press `u` repeatedly until the whole word is back.
</details>

---

### Exercise 10: Redoing Changes (CTRL-R)
**Concept:** If you press `u` too many times and undo something you actually wanted to keep, you can redo it using `CTRL-R`.

**Task:** Undo the word "redo" out of existence, then bring it back using redo.

```text
We will redo this.
```

<details>
<summary>Solution</summary>

1. Move to the `r` in redo.
2. Press `x` 4 times.
3. Press `u` 4 times to bring it back.
4. Press `CTRL-R` 4 times to delete it again.
</details>

---

### Exercise 11: The Line Undo (U)
**Concept:** The capital `U` command is special: it undoes all recent changes made on the *current line*, resetting the line to the state it was in before you started messing with it.

**Task:** Destroy the line below by deleting random letters, then instantly restore it using `U`.

```text
A very intelligent turtle.
```

<details>
<summary>Solution</summary>

1. Move around the line and press `x` on random characters.
2. Ensure you haven't moved to a different line.
3. Press `U` (Shift+u). The line instantly reverts.
</details>

---

### Exercise 12: Appending Text (a)
**Concept:** While `i` inserts text *before* the cursor, `a` appends text *after* the cursor. This is critical when you want to add text to the very end of a line.

**Task:** Add three exclamation marks to the end of the line below.

```text
That's not saying much for the turtle
```

<details>
<summary>Solution</summary>

1. Move the cursor to the final letter `e`.
2. If you press `i`, you'll insert before the e. Instead, press `a`.
3. Type `!!!`.
4. Press `<Esc>`.
</details>

---

### Exercise 13: Opening a Line Below (o)
**Concept:** The `o` (lowercase o) command creates a new, empty line directly *below* your cursor and places you in Insert mode.

**Task:** Insert a new line reading "Line 2" between Line 1 and Line 3.

```text
Line 1
Line 3
```

<details>
<summary>Solution</summary>

1. Move your cursor anywhere on `Line 1`.
2. Press `o`.
3. Type `Line 2`.
4. Press `<Esc>`.
</details>

---

### Exercise 14: Opening a Line Above (O)
**Concept:** The `O` (uppercase O) command creates a new, empty line directly *above* your cursor and places you in Insert mode.

**Task:** Insert a new line reading "Line 1" above Line 2.

```text
Line 2
Line 3
```

<details>
<summary>Solution</summary>

1. Move your cursor anywhere on `Line 2`.
2. Press `O` (Shift+o).
3. Type `Line 1`.
4. Press `<Esc>`.
</details>

---

### Exercise 15: Using Counts for Movement (9k)
**Concept:** Almost all Vim commands can be multiplied by typing a number (a "count") before them. Instead of pressing `k` nine times, you can type `9k`.

**Task:** Move from the bottom line to the top line using a count and the `k` key.

```text
Top Line
Filler
Filler
Filler
Bottom Line
```

<details>
<summary>Solution</summary>

1. Place cursor on `Bottom Line`.
2. Type `4k`. The cursor will instantly jump up 4 lines to `Top Line`.
</details>

---

### Exercise 16: Using Counts for Deletion (3x)
**Concept:** You can use counts with editing commands too. `3x` deletes three characters at once.

**Task:** Delete the three X's in one command.

```text
helloXXXworld
```

<details>
<summary>Solution</summary>

1. Move the cursor to the first `X`.
2. Type `3x`.
</details>

---

### Exercise 17: Using Counts for Insertion (3a!)
**Concept:** You can even use counts with Insert mode commands. `3a!<Esc>` will append an exclamation mark, and then replicate that insertion 3 times.

**Task:** Add a line of 20 dashes (`-`) below this text using a count.

<details>
<summary>Solution</summary>

1. Move your cursor below this text.
2. Press `o` to open a new line, then `<Esc>`.
3. Type `20i-<Esc>`. 
4. Vim inserts 20 dashes instantly.
</details>

---

### Exercise 18: Saving and Exiting (ZZ)
**Concept:** The fastest way to save your file and quit Vim is the `ZZ` command. 

**Task:** What mode must you be in to use `ZZ`, and what does it do? Write your answer below.

```text
Answer: 
```

<details>
<summary>Solution</summary>

1. Move cursor to the space after `Answer:`.
2. Press `a`.
3. Type `Normal mode. It writes (saves) the file and exits.`
4. Press `<Esc>`.
5. (Do not actually press `ZZ` right now unless you want to close this worksheet!)
</details>

---

### Exercise 19: Discarding Changes (:q!)
**Concept:** If you make a horrible mistake and want to quit without saving, Vim will normally stop you with an error (`E37: No write since last change`). You override this by appending `!` to the quit command.

**Task:** What command do you type to force Vim to quit without saving?

```text
Command: 
```

<details>
<summary>Solution</summary>

1. `a` to append.
2. Type `:q!` (followed by Enter).
3. `<Esc>`.
</details>

---

### Exercise 20: Reloading the File (:e!)
**Concept:** If you ruin the file but don't want to quit Vim, you can use `:e!` to discard all your unsaved changes and reload the last saved version from the disk.

**Task:** Delete the line below, then reload the file to bring it back. (Ensure you have saved this file recently before doing this!)

```text
This line is important.
```

<details>
<summary>Solution</summary>

1. Move to the line and press `dd`.
2. Type `:e!` and press `<Enter>`.
3. Vim reloads the file, restoring the deleted line.
</details>

---

### Exercise 21: Opening the Help Manual
**Concept:** Vim's documentation is incredibly thorough and built right into the editor. 

**Task:** Open the main help window.

<details>
<summary>Solution</summary>

1. Type `:help` and press `<Enter>`.
2. A new window will split open at the top of your screen showing `help.txt`.
3. Type `:q` to close it.
</details>

---

### Exercise 22: Navigating the Help Window
**Concept:** The help window is just a regular Vim buffer. You can use `h`, `j`, `k`, `l` to read it.

**Task:** Open help, scroll down 10 lines, then close it.

<details>
<summary>Solution</summary>

1. Type `:help` and press `<Enter>`.
2. Type `10j` to move down 10 lines.
3. Type `ZZ` to close the help window (this only closes the help window, it doesn't quit Vim).
</details>

---

### Exercise 23: Following Help Tags (CTRL-])
**Concept:** Text surrounded by vertical bars (like `|user-manual|`) is a hyperlink called a "tag". You jump to the link using `CTRL-]`.

**Task:** Jump to the `user-manual` tag below.

|user-manual|

<details>
<summary>Solution</summary>

1. Move your cursor so it is resting anywhere on the word `user-manual` inside the bars.
2. Press `CTRL-]`.
3. You will be instantly transported to the user manual index.
4. Type `:q` to close that window.
</details>

---

### Exercise 24: Popping the Tag Stack (CTRL-T)
**Concept:** After jumping to a tag with `CTRL-]`, you want to go back to where you were. You do this by "popping the tag stack" with `CTRL-T`.

**Task:** Jump to the tag below, then immediately jump back using `CTRL-T`.

|help-summary|

<details>
<summary>Solution</summary>

1. Cursor on `help-summary`.
2. Press `CTRL-]`.
3. In the help window, press `CTRL-T`. You are transported back to this exercise.
4. Type `:q` to close the leftover help window.
</details>

---

### Exercise 25: Help for Specific Commands
**Concept:** You don't have to read the manual from the start. You can ask for help on specific keys.

**Task:** Open the help documentation specifically for the `dd` command.

<details>
<summary>Solution</summary>

1. Type `:help dd` and press `<Enter>`.
2. Read the description.
3. Type `:q` to close it.
</details>

---

### Exercise 26: Help for Control Keys
**Concept:** If you need help on a command that requires the Control key (like CTRL-R), prefix it with `CTRL-`.

**Task:** Find the documentation for the `CTRL-R` redo command.

<details>
<summary>Solution</summary>

1. Type `:help CTRL-R` and press `<Enter>`.
2. Type `:q` to close.
</details>

---

### Exercise 27: Help for Insert Mode Commands
**Concept:** By default, `:help` looks up Normal mode commands. If you want help for an Insert mode shortcut, prefix it with `i_`.

**Task:** Find the help for pressing `CTRL-H` while in Insert mode.

<details>
<summary>Solution</summary>

1. Type `:help i_CTRL-H` and press `<Enter>`.
2. Notice it explains that it deletes the character before the cursor (like Backspace).
3. Type `:q` to close.
</details>

---

### Exercise 28: Help for Command-Line Arguments
**Concept:** Vim can be started from the terminal with various arguments (like `vim -t`). Prefix arguments with `-` in the help system.

**Task:** Find out what the `-t` startup argument does.

<details>
<summary>Solution</summary>

1. Type `:help -t` and press `<Enter>`.
2. Read how it jumps to a tag on startup.
3. Type `:q` to close.
</details>

---

### Exercise 29: Help for Options
**Concept:** Vim has hundreds of options you can configure with `:set` (like `showmode`). To look up an option in the help system, enclose it in single quotes.

**Task:** Find the documentation for the `number` option.

<details>
<summary>Solution</summary>

1. Type `:help 'number'` and press `<Enter>`. (Make sure you type the single quotes).
2. Type `:q` to close.
</details>

---

### Exercise 30: Help for Error Messages
**Concept:** When Vim throws an error at the bottom of the screen, it usually prefixes it with an error code, like `E37: No write since last change`. You can search for that exact error code.

**Task:** Look up the cause of error E37.

<details>
<summary>Solution</summary>

1. Type `:help E37` and press `<Enter>`.
2. Type `:q` to close.
</details>

---

### Exercise 31: Searching Help Files (helpgrep)
**Concept:** If you don't know the exact command or tag, you can search the full text of all help files for a keyword using `:helpgrep`.

**Task:** Search the help system for the word "limerick". 

<details>
<summary>Solution</summary>

1. Type `:helpgrep limerick` and press `<Enter>`.
2. Vim will jump to the first occurrence in the manual (which happens to be in Chapter 2, talking about the intelligent turtle!).
3. Type `:copen` to see a list of all matches in the quickfix window at the bottom.
4. Type `:q` to close the quickfix window.
</details>

---

## Summary
You now possess the essential Vim survival toolkit. You can enter text (`i`, `a`, `o`, `O`), move around efficiently (`h`, `j`, `k`, `l`), make corrections (`x`, `dd`, `u`, `CTRL-R`), multiply commands with counts (`3x`), safely exit the editor (`ZZ`, `:q!`), and leverage Vim's comprehensive built-in help system to learn anything else you need.
