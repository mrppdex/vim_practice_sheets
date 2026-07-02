# INTERACTIVE VIM WORKSHEET: MAKING SMALL CHANGES
Vim User Manual Reference: Chapter 4

> [!IMPORTANT]
> **Interactive Practice Worksheet:** This document is completely self-contained. Open it in Vim to practice the commands directly. 

## Overview
Vim's true power lies in its "grammar". By combining **Operators** (actions like delete, change, yank) with **Motions** (directions like word, end of line, find character) or **Text Objects** (structural parts like words, sentences), you can edit text at the speed of thought. 

## Quick Reference
| Command / Operator | Description |
| :--- | :--- |
| `d` / `c` / `y` | **Operators:** Delete, Change (delete & enter insert mode), Yank (copy). |
| `dw` / `cw` / `yw` | Apply operator to the next word. |
| `d$` / `D` | Delete from cursor to the end of the line. |
| `c$` / `C` | Change from cursor to the end of the line. |
| `cc` / `S` | Change the entire current line (preserves indentation). |
| `x` / `X` | Delete character under cursor / before cursor. |
| `r` / `R` | Replace a single character / Enter Replace mode to overwrite text. |
| `.` | Repeat the last change. |
| `v` / `V` / `CTRL-V` | Enter Visual mode (character, line, or block selection). |
| `o` / `O` | Move to the "other" end or corner of a Visual selection. |
| `p` / `P` | Put (paste) text after/below the cursor, or before/above the cursor. |
| `"*y` / `"*p` | Yank to system clipboard / Put from system clipboard. |
| `aw` / `iw` | **Text Objects:** "A word" (includes trailing space) / "Inner word". |
| `as` / `is` | **Text Objects:** "A sentence" / "Inner sentence". |
| `daw` / `cis` | Delete a word / Change an inner sentence. |
| `~` | Toggle uppercase/lowercase of the character under the cursor. |
| `I` / `A` | Insert at the first non-blank character / Append at the end of the line. |

---

## Exercises

### Exercise 1: Operator + Motion (Delete Word)
**Concept:** `d` is an operator. `w` is a motion. Together, `dw` deletes from the cursor to the start of the next word.

**Task:** Delete the three extra words in the sentence below using `dw`.

```text
To err is human. To really completely totally foul up you need a computer.
```

<details>
<summary>Solution</summary>

1. Place your cursor on the `r` in `really`.
2. Type `dw`. The word disappears.
3. Type `dw` two more times to delete `completely` and `totally`.
</details>

---

### Exercise 2: Operator + Motion + Count
**Concept:** You can add numbers to operators and motions. `d3w` means "delete 3 words". `3dw` means "do (delete 1 word) 3 times". The result is the same!

**Task:** Delete the three junk words in one stroke.

```text
Delete junk junk junk text.
```

<details>
<summary>Solution</summary>

1. Place cursor on the first `j` in `junk`.
2. Type `d3w` (or `3dw`).
</details>

---

### Exercise 3: Changing Text (cw)
**Concept:** The `c` operator works like `d`, but leaves you in Insert mode afterwards. Note: `cw` is a special historical exception; it deletes to the *end* of the word (like `ce`), leaving the trailing space intact!

**Task:** Change "wrong" to "right".

```text
This is the wrong word.
```

<details>
<summary>Solution</summary>

1. Place cursor on the `w` of `wrong`.
2. Type `cw`. 
3. Type `right`.
4. Press `<Esc>`.
</details>

---

### Exercise 4: Changing to the End of the Line (C or c$)
**Concept:** `c$` changes everything from the cursor to the end of the line. `C` is a built-in shortcut for `c$`.

**Task:** Fix the sentence by changing the end of it.

```text
Vim is an editor that is very difficult to use.
```

<details>
<summary>Solution</summary>

1. Place cursor on the `d` of `difficult`.
2. Type `C` (Shift+C).
3. Type `fast and powerful!`.
4. Press `<Esc>`.
</details>

---

### Exercise 5: Changing a Whole Line (S or cc)
**Concept:** `cc` changes the entire line regardless of where your cursor is, but keeps the indentation. `S` is a shortcut for `cc`.

**Task:** Completely rewrite the indented code line below.

```javascript
    console.log("Old code");
```

<details>
<summary>Solution</summary>

1. Place your cursor anywhere on the line above.
2. Type `S`. Notice how your cursor stays indented.
3. Type `console.log("New code");`.
4. Press `<Esc>`.
</details>

---

### Exercise 6: Replacing a Single Character (r)
**Concept:** `s` deletes a character and enters Insert mode. If you only want to change one character, `r` replaces it instantly without leaving Normal mode.

**Task:** Fix the three typos by replacing the capital letters.

```text
TheTe is somerhing grong here.
```

<details>
<summary>Solution</summary>

1. Place cursor on the `T` in `TheTe`.
2. Type `rr` (replace with r).
3. Move to the `r` in `somerhing`. Type `rt`.
4. Move to the `g` in `grong`. Type `rw`.
</details>

---

### Exercise 7: Replacing with a Line Break
**Concept:** You can replace a character with a newline by typing `r<Enter>`.

**Task:** Split the sentence below at the comma.

```text
First line,Second line.
```

<details>
<summary>Solution</summary>

1. Move cursor to the `,` (comma).
2. Type `r` then press `<Enter>`.
</details>

---

### Exercise 8: The Magic Dot (.)
**Concept:** The `.` command repeats your last change. This is arguably the most powerful keystroke in Vim.

**Task:** Delete the word "BAD" the first time, then use `.` to delete it the other two times.

```text
Good BAD Good BAD Good BAD
```

<details>
<summary>Solution</summary>

1. Move cursor to the first `B` in `BAD`.
2. Type `dw` (deletes BAD).
3. Move to the next `B`.
4. Type `.` (instantly deletes BAD).
5. Move to the last `B`. Type `.`.
</details>

---

### Exercise 9: Dot Command with Changes
**Concept:** `.` repeats entire changes, including the text you inserted!

**Task:** Change the first "four" to "five" using `cw`, then jump to the next ones and press `.`.

```text
Count to four. Look at four. I said four.
```

<details>
<summary>Solution</summary>

1. Move cursor to the first `f` in `four`.
2. Type `cwfive<Esc>`.
3. Type `/four<Enter>` (or just press `w` repeatedly) to move to the next "four".
4. Type `.`. It instantly changes to "five"!
5. Press `n` (next search match). Type `.`.
</details>

---

### Exercise 10: Visual Mode (v)
**Concept:** If you aren't sure which motion to use, press `v` to enter Visual mode, highlight the text using movement keys, and then press an operator (like `d` or `c`).

**Task:** Delete the phrase "highlighted and " using visual mode.

```text
This text is highlighted and then deleted.
```

<details>
<summary>Solution</summary>

1. Place cursor on the `h` of `highlighted`.
2. Press `v`.
3. Press `e` three times (or `l` repeatedly) until the space after "and" is highlighted.
4. Press `d`.
</details>

---

### Exercise 11: Visual Line Mode (V)
**Concept:** `V` (Shift+V) highlights entire lines at once.

**Task:** Delete the two middle lines.

```text
Line 1
Line 2
Line 3
Line 4
```

<details>
<summary>Solution</summary>

1. Place cursor anywhere on `Line 2`.
2. Press `V`.
3. Press `j` to highlight `Line 3` as well.
4. Press `d`.
</details>

---

### Exercise 12: Visual Block Mode (CTRL-V)
**Concept:** `CTRL-V` allows you to select a rectangular block of text. Great for columns and tables!

**Task:** Delete the `Middle` column.

```text
Left    Middle  Right
A       1       X
B       2       Y
C       3       Z
```

<details>
<summary>Solution</summary>

1. Move cursor to the `M` in `Middle`.
2. Press `CTRL-V`.
3. Press `3j` to move down to the `3`.
4. Press `e` to move right to the end of the column.
5. Press `d`.
</details>

---

### Exercise 13: Adjusting Visual Selections (o)
**Concept:** If you highlight too much in visual mode, press `o` to swap your cursor to the "other" end of the highlighted selection, allowing you to shrink or grow it from the opposite side.

**Task:** Highlight from "Start" to "End", press `o`, and shrink the selection so it doesn't include "Start". Then delete it.

```text
Start Middle End
```

<details>
<summary>Solution</summary>

1. Cursor on `S` in `Start`.
2. Press `v`, then `e` twice to highlight up to `End`.
3. Oh wait, you only wanted to delete `Middle End`! Press `o`. Your cursor jumps back to `S`.
4. Press `w` so the selection shrinks to start at `M`.
5. Press `d`.
</details>

---

### Exercise 14: Putting Text (p and P)
**Concept:** Whenever you delete or yank text, it goes into a register. `p` (put) pastes it *after* the cursor (or below, for lines). `P` pastes it *before* the cursor (or above).

**Task:** Delete `line 2` and put it back below `line 1`.

```text
line 1
line 3
line 2
```

<details>
<summary>Solution</summary>

1. Move to `line 2`.
2. Type `dd` to delete it.
3. Move up to `line 1`.
4. Type `p` (lowercase p) to put it below the current line.
</details>

---

### Exercise 15: Putting Words
**Concept:** If you delete a word instead of a line, `p` puts it after your cursor.

**Task:** Move "word" to the end of the sentence.

```text
Put this word at the end.
```

<details>
<summary>Solution</summary>

1. Cursor on `w` in `word`.
2. Type `dw`.
3. Move cursor to the `.` at the end of the sentence.
4. Type `p`. 
</details>

---

### Exercise 16: Swapping Characters (xp)
**Concept:** Because `x` deletes a character and `p` pastes it after the cursor, typing `xp` instantly swaps two adjacent characters!

**Task:** Fix the typo "teh" by swapping the `e` and `h`.

```text
This is teh way.
```

<details>
<summary>Solution</summary>

1. Move cursor to the `e` in `teh`.
2. Type `xp`.
</details>

---

### Exercise 17: Yanking (Copying) Words (yw)
**Concept:** `y` is the Yank operator (Vim's word for Copy). `yw` yanks a word. 

**Task:** Copy the word "Apple" and paste it twice at the end.

```text
Apple Banana 
```

<details>
<summary>Solution</summary>

1. Cursor on `A` in `Apple`.
2. Type `yw` (yanks "Apple ").
3. Move to the space after `Banana`.
4. Type `p` twice.
</details>

---

### Exercise 18: Yanking Lines (yy or Y)
**Concept:** `yy` yanks a whole line. `Y` also yanks a whole line (unlike `D` and `C` which operate to the end of the line. This is an old inconsistency!).

**Task:** Copy the line below and paste it twice.

```text
Copy me!
```

<details>
<summary>Solution</summary>

1. Cursor anywhere on `Copy me!`.
2. Type `yy`.
3. Type `p` twice.
</details>

---

### Exercise 19: Yanking to the Clipboard ("*y)
**Concept:** By default, Vim's yanks and deletes go to an internal register. If you want to paste into a web browser, you must yank to the system clipboard register, which is named `*`. You access registers by pressing `"` (double quote).

**Task:** Yank the word "System" to your OS clipboard.

```text
System
```

<details>
<summary>Solution</summary>

1. Cursor on `S` in `System`.
2. Type `"*yw` (Quote, Star, y, w).
3. Try pressing `Ctrl+V` (or `Cmd+V`) in another application to see if it worked!
</details>

---

### Exercise 20: Pasting from the Clipboard ("*p)
**Concept:** Similarly, if you copy text from your browser, you paste it into Vim using `"*p`.

**Task:** Copy some text from outside Vim, and paste it below.

<details>
<summary>Solution</summary>

1. Go copy something from a web page.
2. Move your cursor below.
3. Type `"*p`.
</details>

---

### Exercise 21: Inner Text Objects (iw)
**Concept:** If you want to delete a word, but your cursor is in the *middle* of it, `dw` will only delete the second half. To delete the whole word from anywhere inside it, use the `iw` (Inner Word) text object: `diw`.

**Task:** Delete the word "terrible" while your cursor is on the 'r'.

```text
This is a terrible mistake.
```

<details>
<summary>Solution</summary>

1. Place cursor on the first `r` in `terrible`.
2. Type `diw` (delete inner word). Notice it leaves two spaces.
</details>

---

### Exercise 22: "A" Text Objects (aw)
**Concept:** `iw` only deletes the letters. `aw` (A Word) deletes the word *and* the trailing whitespace, keeping your sentence clean.

**Task:** Delete the word "bad" cleanly from the middle.

```text
This is a bad mistake.
```

<details>
<summary>Solution</summary>

1. Place cursor on the `a` in `bad`.
2. Type `daw` (delete a word). Notice the extra space is deleted too.
</details>

---

### Exercise 23: Changing a Sentence (cis)
**Concept:** Vim understands sentences (text ending in `.`, `!`, or `?`). You can change an entire sentence from anywhere inside it using `cis` (Change Inner Sentence).

**Task:** Put your cursor anywhere in the middle sentence and rewrite it completely.

```text
First sentence. This is the middle sentence. Last sentence.
```

<details>
<summary>Solution</summary>

1. Place cursor on `m` in `middle`.
2. Type `cis`. The sentence disappears and you enter Insert mode.
3. Type `I changed it!`.
4. Press `<Esc>`.
</details>

---

### Exercise 24: Visual Text Objects (vas)
**Concept:** You can use text objects in visual mode to select structural blocks of text instantly.

**Task:** Highlight the whole sentence using `vas`.

```text
Highlight this sentence. It is very cool.
```

<details>
<summary>Solution</summary>

1. Cursor anywhere on `Highlight this sentence.`
2. Press `v`.
3. Type `as`. The whole sentence is highlighted. 
4. Press `<Esc>`.
</details>

---

### Exercise 25: Replace Mode (R)
**Concept:** Sometimes you want to type over existing text without inserting and pushing the old text forward. Press `R` (Shift+R) to enter Replace Mode.

**Task:** Overwrite "boring" with "fun!!!".

```text
Vim is boring.
```

<details>
<summary>Solution</summary>

1. Place cursor on the `b` in `boring`.
2. Type `R`. (Bottom left says `-- REPLACE --`).
3. Type `fun!!!`. Notice it overwrites the letters.
4. Press `<Esc>`.
</details>

---

### Exercise 26: Replace Mode Backspace
**Concept:** In Replace mode, if you press `<BS>` (Backspace), it doesn't just move left; it restores the original character that was there before you overwrote it!

**Task:** Overwrite the word, then backspace to restore it.

```text
Restore
```

<details>
<summary>Solution</summary>

1. Cursor on `R`.
2. Type `R`.
3. Type `XXXXXXX`.
4. Press `<Backspace>` 7 times. The original word is restored!
5. Press `<Esc>`.
</details>

---

### Exercise 27: Changing Case (~)
**Concept:** To toggle the capitalization of the character under the cursor, press `~` (tilde).

**Task:** Fix the capitalization.

```text
hELLO wORLD
```

<details>
<summary>Solution</summary>

1. Cursor on `h`.
2. Press `~` repeatedly. It changes case and moves right automatically!
3. Move to the `w` and do the same.
</details>

---

### Exercise 28: Visual Case Change
**Concept:** `~` works on entire Visual selections.

**Task:** Make the text below shout (uppercase).

```text
make me uppercase
```

<details>
<summary>Solution</summary>

1. Cursor on `m`.
2. Press `v`.
3. Press `e` repeatedly to highlight all the words (or type `v$`).
4. Press `~`.
</details>

---

### Exercise 29: Insert at Start of Line (I)
**Concept:** `^` goes to the start of the line, and `i` inserts. `I` (Shift+I) does both at once!

**Task:** Add a comment `// ` to the start of the indented code line.

```javascript
    console.log("Comment me out");
```

<details>
<summary>Solution</summary>

1. Place cursor anywhere on the `console.log` line.
2. Type `I`. You jump to the `c` and enter Insert mode.
3. Type `// `.
4. Press `<Esc>`.
</details>

---

### Exercise 30: Append at End of Line (A)
**Concept:** `$` goes to the end of the line, and `a` appends. `A` (Shift+A) does both at once!

**Task:** Add a semicolon to the end of the line.

```javascript
let x = 5
```

<details>
<summary>Solution</summary>

1. Cursor anywhere on the line.
2. Type `A`. You jump to the end of the line and enter Insert mode.
3. Type `;`.
4. Press `<Esc>`.
</details>

---

### Exercise 31: Combining Operators and Motions (d/)
**Concept:** Remember, you can combine an operator (`d`) with *any* motion. Even a search (`/`) is a motion!

**Task:** Delete everything from the cursor up to the word "STOP".

```text
Keep this. Delete all of this garbage text STOP Keep this too.
```

<details>
<summary>Solution</summary>

1. Place cursor on the `D` in `Delete`.
2. Type `d/STOP<Enter>`. (Delete until you search and find STOP).
3. The garbage is gone!
</details>

---

## Summary
You have unlocked the language of Vim: `Operator + Motion`. You can combine `d`, `c`, `y` with `w`, `$`, `t`, `/` or text objects like `aw`, `is`. Mastering visual mode (`v`, `V`, `CTRL-V`) helps when motions are too complex. Using the dot command (`.`) allows you to automate repetitive edits.
