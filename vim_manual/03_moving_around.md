# INTERACTIVE VIM WORKSHEET: MOVING AROUND
Vim User Manual Reference: Chapter 3

> [!IMPORTANT]
> **Interactive Practice Worksheet:** This document is completely self-contained. Open it in Vim to practice the commands directly. 

## Overview
Before you can edit text efficiently, you need to be able to move your cursor to exactly where you want it, instantly. This chapter covers moving by words, characters, line numbers, scrolling, searching for text, and setting bookmarks (marks) to jump around your file with precision.

## Quick Reference
| Command / Option | Description |
| :--- | :--- |
| `w` / `b` / `e` / `ge` | Move forward a word, backward a word, to end of word, to end of previous word. |
| `W` / `B` / `E` / `gE` | Same as above, but for space-separated WORDs. |
| `^` / `0` / `$` | Move to the first non-blank character of the line / the absolute start / the end. |
| `fx` / `tx` | Find forward to character `x` / move To just before character `x`. |
| `Fx` / `Tx` | Find backward to character `x` / move To just before character `x` backwards. |
| `;` / `,` | Repeat the last `f`, `t`, `F`, or `T` command / repeat in opposite direction. |
| `%` | Jump to the matching parenthesis `()`, bracket `[]`, or brace `{}`. |
| `G` / `gg` / `33G` | Go to the end of the file / the top of the file / directly to line 33. |
| `H` / `M` / `L` | Move cursor to the Home (top), Middle, or Last (bottom) line of the visible screen. |
| `CTRL-G` | Display your current location and file status at the bottom. |
| `CTRL-U` / `CTRL-D` | Scroll Up / Down by half a screen. |
| `CTRL-E` / `CTRL-Y` | Scroll the screen up / down by one line (without moving the cursor if possible). |
| `zz` / `zt` / `zb` | Redraw screen with cursor line in the middle / at the top / at the bottom. |
| `/text` / `?text` | Search forward / backward for "text". Press `n` for next match, `N` for previous. |
| `*` / `#` | Search forward / backward for the exact word currently under the cursor. |
| `ma` / `` `a `` / `'a` | Set mark "a" / Jump to exact position of mark "a" / Jump to line of mark "a". |
| `CTRL-O` / `CTRL-I` | Jump to an Older position / jump to a newer (Inner) position. |

---

## Exercises

### Exercise 1: Basic Word Movement (w and b)
**Concept:** `w` moves the cursor forward to the start of the next word. `b` moves backward to the start of the previous word.

**Task:** Navigate to the word `middle` below, then jump back to `Start`.

```text
Start at the beginning and go to the middle of the sentence.
```

<details>
<summary>Solution</summary>

1. Place your cursor on the `S` in `Start`.
2. Press `w` 7 times to reach the `m` in `middle`.
3. Press `b` 7 times to return to `Start`.
</details>

---

### Exercise 2: End of Word Movement (e and ge)
**Concept:** While `w` goes to the *start* of the next word, `e` goes to the *end* of the current/next word. `ge` goes backwards to the end of the previous word.

**Task:** Move from the end of `first` to the end of `third`, then back.

```text
The first word, the second word, the third word.
```

<details>
<summary>Solution</summary>

1. Place your cursor on the `t` of `first`.
2. Press `e` repeatedly to jump to the `d` in `second`, then the `d` in `third`.
3. Press `ge` to jump backward to the `d` in `second`, then to the `t` in `first`.
</details>

---

### Exercise 3: Words vs WORDs (W, B, E)
**Concept:** A lowercase `w` considers punctuation as separate words (e.g., `word.` is two words: `word` and `.`). An uppercase `W` ignores punctuation and only breaks on whitespace.

**Task:** Notice the difference between `w` and `W` when navigating the URL below.

```text
Jump through this: https://www.example.com/path/to/file.html
```

<details>
<summary>Solution</summary>

1. Place your cursor on the `h` in `https`.
2. Press `w` repeatedly. Notice it stops on the colon, the slashes, the dots.
3. Move back to `h`.
4. Press `W`. It instantly jumps past the entire URL to the end of the line (or next word), because the URL contains no spaces.
</details>

---

### Exercise 4: Line Boundaries (^, 0, $)
**Concept:** `$` moves to the absolute end of a line. `0` moves to the absolute beginning (column 1). `^` moves to the first non-blank character (ignoring indentation).

**Task:** Practice jumping around the indented line below.

```text
    indented line of text right here.
```

<details>
<summary>Solution</summary>

1. Move your cursor anywhere on the text above.
2. Press `$`. The cursor jumps to the period.
3. Press `0`. The cursor jumps to the far left edge of the code block (the spaces).
4. Press `^`. The cursor jumps to the `i` in `indented`.
</details>

---

### Exercise 5: Finding Characters (f and F)
**Concept:** `f` stands for "find". Typing `fx` finds the next occurrence of the letter `x` on the current line. `F` finds backwards.

**Task:** Jump directly to the `z` in the line below.

```text
The quick brown fox jumps over the lazy dog.
```

<details>
<summary>Solution</summary>

1. Place your cursor on the `T` at the start of the line.
2. Type `fz`. The cursor instantly jumps to the `z` in `lazy`.
3. Type `Fq` to jump backward to the `q` in `quick`.
</details>

---

### Exercise 6: Moving "To" Characters (t and T)
**Concept:** `t` stands for "to". It is just like `f`, but it stops one character *before* the target. This is extremely useful for deleting or changing up to a specific character.

**Task:** Move your cursor to the character just before the comma.

```text
Hello world, how are you?
```

<details>
<summary>Solution</summary>

1. Place cursor on the `H` at the start.
2. Type `t,` (t followed by a comma).
3. The cursor lands on the `d` in `world` (right before the comma).
</details>

---

### Exercise 7: Repeating Character Searches (; and ,)
**Concept:** If you typed `fx` but it landed on the wrong `x`, you don't need to type `fx` again. Press `;` (semicolon) to repeat the last find, or `,` (comma) to repeat it in the opposite direction.

**Task:** Jump to the third `o` in the line below.

```text
Lots of cool stuff to look at.
```

<details>
<summary>Solution</summary>

1. Place cursor at the start of the line.
2. Type `fo` to jump to the first `o`.
3. Press `;` to jump to the next `o` (in `of`).
4. Press `;` again to jump to the first `o` in `cool`.
5. Press `,` to go backwards if you overshoot.
</details>

---

### Exercise 8: Matching Parentheses (%)
**Concept:** When editing code, you frequently need to find where a parenthesis `()`, bracket `[]`, or brace `{}` closes. The `%` command jumps to the matching pair.

**Task:** Jump from the opening brace to the closing brace.

```javascript
function hello() {
    if (true) {
        console.log("Hello");
    }
}
```

<details>
<summary>Solution</summary>

1. Move your cursor to the `{` on the `function hello() {` line.
2. Press `%`. The cursor instantly jumps to the final `}` on the last line.
3. Press `%` again to jump back to the top.
</details>

---

### Exercise 9: Go to Line (G and gg)
**Concept:** `gg` jumps to the very first line of the file. `G` jumps to the very last line of the file. You can also precede `G` with a line number to jump directly there.

**Task:** Jump to the top of this file, then jump back to this exercise.

<details>
<summary>Solution</summary>

1. Look at your current line number (you can see it in the status line, or temporarily turn on numbers with `:set number`). Remember it.
2. Type `gg`. You are at the top.
3. Type `G`. You are at the bottom.
4. Type your remembered line number followed by `G` (e.g., `150G`) to return here.
5. (Alternatively, you can just press `CTRL-O` to jump back to where you were!).
</details>

---

### Exercise 10: Screen Positioning (H, M, L)
**Concept:** Sometimes you want to move quickly within just the text you can currently see on your screen. `H` moves to the Highest (top) line on screen, `M` to the Middle, and `L` to the Lowest (bottom) line.

**Task:** Practice moving around your visible screen.

<details>
<summary>Solution</summary>

1. Press `H`. Notice the cursor goes to the very top line visible in your terminal.
2. Press `M`. Notice the cursor goes to the exact vertical middle of your screen.
3. Press `L`. Notice the cursor goes to the bottom visible line.
</details>

---

### Exercise 11: Where Am I? (CTRL-G)
**Concept:** If you get lost in a large file, you can ask Vim where you are.

**Task:** Display your current location status.

<details>
<summary>Solution</summary>

1. Press `CTRL-G`.
2. Look at the bottom left of your screen. It will show the filename, the line number, the total lines, and the percentage through the file you are.
</details>

---

### Exercise 12: Showing Line Numbers
**Concept:** It's often helpful to have line numbers always visible on the left side of the screen.

**Task:** Turn line numbers on, then turn them off.

<details>
<summary>Solution</summary>

1. Type `:set number` and press `<Enter>`. Line numbers appear.
2. Type `:set nonumber` and press `<Enter>`. Line numbers disappear.
</details>

---

### Exercise 13: Scrolling Half Screens (CTRL-U / CTRL-D)
**Concept:** Pressing `j` and `k` to move long distances is slow. You can scroll up (backwards) half a screen with `CTRL-U` and scroll down (forwards) half a screen with `CTRL-D`.

**Task:** Scroll down half a screen, then scroll back up.

<details>
<summary>Solution</summary>

1. Press `CTRL-D`. The screen shifts down smoothly.
2. Press `CTRL-U`. The screen shifts back up to where you were.
</details>

---

### Exercise 14: Scrolling One Line (CTRL-E / CTRL-Y)
**Concept:** If you just need to reveal one more line of text at the top or bottom of your screen without moving your cursor much, use `CTRL-E` (scroll view Extra line down) or `CTRL-Y` (scroll view up).

**Task:** Nudge the screen view up and down by single lines.

<details>
<summary>Solution</summary>

1. Press `CTRL-E` three times. Notice the text moves up on the screen, revealing more at the bottom.
2. Press `CTRL-Y` three times to push the text back down.
</details>

---

### Exercise 15: Centering the Screen (zz)
**Concept:** If you find something but it's at the very bottom of your screen, making it hard to read in context, you can redraw the screen so your cursor line is dead center.

**Task:** Move the line below to the top of your screen, the bottom of your screen, and then the center.

```text
Center this line.
```

<details>
<summary>Solution</summary>

1. Place your cursor on the line above.
2. Type `zt`. The screen scrolls so that line is at the Top.
3. Type `zb`. The screen scrolls so that line is at the Bottom.
4. Type `zz`. The screen scrolls so that line is perfectly in the Center.
</details>

---

### Exercise 16: Basic Searching (/)
**Concept:** The `/` command searches forward for text. 

**Task:** Search for the word "needle" in this document.

<details>
<summary>Solution</summary>

1. Type `/needle`. Notice your cursor drops to the command line at the bottom.
2. Press `<Enter>`. 
3. The cursor will jump to the first occurrence of the word (which is in the sentence you just read).
</details>

---

### Exercise 17: Next and Previous Search Matches (n and N)
**Concept:** After searching for something, you can find the *next* match by pressing `n`. You can find the *previous* match by pressing `N`.

**Task:** Search for the word "the" and cycle through the matches.

<details>
<summary>Solution</summary>

1. Type `/the` and press `<Enter>`.
2. Press `n` repeatedly to jump forward through every "the" in the document.
3. Press `N` repeatedly to jump backwards.
</details>

---

### Exercise 18: Searching Backwards (?)
**Concept:** While `/` searches forwards (down the file), `?` searches backwards (up the file).

**Task:** Search backwards for the word "Overview".

<details>
<summary>Solution</summary>

1. Type `?Overview` and press `<Enter>`.
2. The cursor will jump up the file to the Overview header.
3. Jump back down here using `CTRL-O` (or just search `/Overview` again and press `n` until you return).
</details>

---

### Exercise 19: Case Insensitive Searching
**Concept:** By default, searching for "word" will not find "WORD". You can tell Vim to ignore case.

**Task:** Turn on case insensitivity, search for "VIM", then turn it back off.

<details>
<summary>Solution</summary>

1. Type `:set ignorecase` and press `<Enter>`.
2. Type `/vim` and press `<Enter>`. Notice it finds "Vim", "VIM", etc.
3. Type `:set noignorecase` and press `<Enter>` to revert to normal behavior.
</details>

---

### Exercise 20: Searching for the Word Under Cursor (*)
**Concept:** If you see a variable name like `LongVariableName` and want to find where else it's used, you don't have to type `/LongVariableName`. Just put your cursor on it and press `*`. 

**Task:** Use `*` to find the next occurrence of the word `highlighting`.

```text
Syntax highlighting is cool. Let's find more highlighting!
```

<details>
<summary>Solution</summary>

1. Move your cursor over the first `highlighting`.
2. Press `*`. The cursor instantly jumps to the second `highlighting`.
3. (Note: You can press `#` to do the exact same thing, but searching backwards).
</details>

---

### Exercise 21: Highlighting All Search Matches
**Concept:** It's often helpful to see *every* match for a search term highlighted on the screen at once. 

**Task:** Turn on search highlighting, search for "the", then turn it off.

<details>
<summary>Solution</summary>

1. Type `:set hlsearch` and press `<Enter>`.
2. Type `/the` and press `<Enter>`. Notice every "the" turns yellow (or your theme's search color).
3. The highlighting stays on forever, which is annoying. To temporarily clear it, type `:nohlsearch` and press `<Enter>`.
</details>

---

### Exercise 22: Incremental Searching
**Concept:** Usually, Vim waits until you press `<Enter>` to jump to a search match. If you enable `incsearch`, Vim jumps to matches *as you type them*.

**Task:** Enable incremental search and try searching for something.

<details>
<summary>Solution</summary>

1. Type `:set incsearch` and press `<Enter>`.
2. Type `/` and slowly type the word `Exer` but don't press Enter. Notice how the cursor jumps to the first match immediately while you type.
3. Press `<Esc>` to cancel the search and return to where you were.
</details>

---

### Exercise 23: Searching at the Start of a Line (^)
**Concept:** In search patterns, `^` means "only match at the absolute beginning of a line".

**Task:** Search for lines that start with the word "The".

```text
The first line starts with The.
But the second line has The in the middle.
The third line is like the first.
```

<details>
<summary>Solution</summary>

1. Type `/^The` and press `<Enter>`.
2. Press `n`. Notice it skips the second line because `The` is not at the start of that line.
</details>

---

### Exercise 24: Searching at the End of a Line ($)
**Concept:** In search patterns, `$` means "only match at the absolute end of a line".

**Task:** Search for lines that end with a period. (Note: period is a special regex character, so we have to escape it with `\`).

```text
This line ends with a comma,
This line ends with a period.
This line ends with a space. 
```

<details>
<summary>Solution</summary>

1. Type `/\.$` and press `<Enter>`.
2. It will only highlight the period at the end of the second line.
</details>

---

### Exercise 25: Searching for Whole Words
**Concept:** Searching for `the` also finds `there` and `other`. To search for whole words only, wrap the word in `\<` and `\>`.

**Task:** Search for the exact word `the`.

```text
The other person went there with the dog.
```

<details>
<summary>Solution</summary>

1. Type `/\<the\>` and press `<Enter>`.
2. It will only highlight the standalone `the`, ignoring `other` and `there`.
</details>

---

### Exercise 26: Using the Jump List (CTRL-O / CTRL-I)
**Concept:** Every time you make a large movement (a "jump" — like searching, or `G`), Vim remembers where you were. You can jump back to older locations with `CTRL-O` (Older) and forward to newer locations with `CTRL-I` / `Tab`.

**Task:** Jump to the top of the file, search for something, then jump back to exactly where you are reading this.

<details>
<summary>Solution</summary>

1. Type `gg` to jump to the top.
2. Type `/Overview` and press `<Enter>` to jump to the Overview section.
3. Now press `CTRL-O`. You jump back to the top (`gg` location).
4. Press `CTRL-O` again. You jump back to this exact exercise.
5. (Try pressing `CTRL-I` to jump forward again!).
</details>

---

### Exercise 27: Setting a Mark (ma)
**Concept:** You can drop an invisible bookmark anywhere in your file. Type `m` followed by any lowercase letter (a-z) to set a mark.

**Task:** Set a mark named `a` on the line below.

```text
Bookmark this line right here.
```

<details>
<summary>Solution</summary>

1. Move your cursor to the line above.
2. Type `ma`. Nothing visible happens, but Vim has remembered the spot.
</details>

---

### Exercise 28: Jumping to a Mark's Exact Position
**Concept:** To return to a mark, type a backtick `` ` `` followed by the mark letter.

**Task:** Jump back to mark `a`.

<details>
<summary>Solution</summary>

1. Move your cursor far away (e.g., `gg`).
2. Type `` `a `` (backtick, then a).
3. The cursor instantly jumps to the exact line and column where you placed the bookmark.
</details>

---

### Exercise 29: Jumping to a Mark's Line
**Concept:** If you type a single quote `'` followed by the mark letter, Vim jumps to the *first non-blank character* of the line containing the mark.

**Task:** Jump to the line of mark `a`.

<details>
<summary>Solution</summary>

1. Move far away again.
2. Type `'a` (single quote, then a).
3. The cursor jumps to the beginning of the bookmarked line.
</details>

---

### Exercise 30: Viewing Your Marks
**Concept:** If you set a lot of marks (`ma`, `mb`, `mc`) and forget where they are, you can list them.

**Task:** View all currently active marks.

<details>
<summary>Solution</summary>

1. Type `:marks` and press `<Enter>`.
2. You will see a list containing your `a` mark, along with some special automatic marks like `"` and `^`.
3. Press `q` or `<Enter>` to close the list.
</details>

---

### Exercise 31: The Backtick Jump (``)
**Concept:** Vim has a special mark: the position you were in *before* your last jump. You can access it using `` `` `` (two backticks).

**Task:** Jump to the bottom of the file, then jump back.

<details>
<summary>Solution</summary>

1. Type `G` to jump to the bottom.
2. Type `` `` `` (backtick twice). You jump back here.
3. Type `` `` `` again. You jump to the bottom. It acts as a toggle between two distant locations!
</details>

---

## Summary
You can now navigate files with incredible speed. You know how to traverse lines efficiently (`w`, `b`, `e`, `^`, `$`, `f`, `t`), jump globally (`gg`, `G`), scroll the viewport (`CTRL-U`, `CTRL-D`, `zz`), search for complex patterns, and set bookmarks to manage large codebases. Movement is the core of Vim mastery!
