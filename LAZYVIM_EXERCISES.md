# Master LazyVim: 100 Interactive Exercises

Welcome to the ultimate LazyVim interactive training manual! 

This document contains **100 exercises** divided into 10 key categories. It is designed to be opened directly inside Neovim (`nvim LAZYVIM_EXERCISES.md`) so you can execute the commands right inside the **Practice Blocks** provided.

---

## How to Use This Workbook
1. Open this file in Neovim: `nvim LAZYVIM_EXERCISES.md`
2. Turn on relative line numbers to help with vertical motions: `:set relativenumber`
3. Navigate to each exercise, position your cursor in the **Practice Block**, and perform the action listed in **Keystrokes**.
4. Check the **Expected Outcome** to see if your text matches.
5. If you make a mistake, just hit `u` (undo) and try again!

---

## Table of Contents
1. [Classic Vim Navigation (1-10)](#1-classic-vim-navigation-1-10)
2. [Precise Navigation & Search (11-20)](#2-precise-navigation--search-11-20)
3. [Core Editing & Insert Mode (21-30)](#3-core-editing--insert-mode-21-30)
4. [Deleting & Changing (31-40)](#4-deleting--changing-31-40)
5. [Text Objects: The Magic of Vim (41-50)](#5-text-objects-the-magic-of-vim-41-50)
6. [Visual Mode & Block Editing (51-60)](#6-visual-mode--block-editing-51-60)
7. [Registers, Macros, and Marks (61-70)](#7-registers-macros-and-marks-61-70)
8. [Search and Replace with Regex (71-80)](#8-search-and-replace-with-regex-71-80)
9. [LazyVim Splits, Windows, & UI (81-90)](#9-lazyvim-splits-windows--ui-81-90)
10. [LazyVim Buffers, Telescope, & LSP (91-100)](#10-lazyvim-buffers-telescope--lsp-91-100)

---

## 1. Classic Vim Navigation (1-10)

### Exercise 1: Home Row Navigation
* **Goal**: Move the cursor using `h` (left), `j` (down), `k` (up), `l` (right).
* **Keystrokes**: Move down three lines, right ten characters, up two lines, and left five characters.
* **Practice Block**:
  ```text
  Line 1: Keep your hands on the home row.
  Line 2: J moves down, K moves up.
  Line 3: H moves left, L moves right.
  Line 4: Avoid arrow keys at all costs.
  ```

### Exercise 2: Jump by Word (Forward)
* **Goal**: Move forward word-by-word with `w`.
* **Keystrokes**: Put your cursor at the start of the line and press `w` repeatedly to reach the word `target`.
* **Practice Block**:
  ```text
  Start -> jump, skip, hop, and land on the target word here.
  ```

### Exercise 3: Jump by Word (Backward)
* **Goal**: Move backward word-by-word with `b`.
* **Keystrokes**: Put your cursor on the word `End` and press `b` repeatedly to reach the word `Start`.
* **Practice Block**:
  ```text
  Start <- left, back, reverse, previous <- End
  ```

### Exercise 4: End of Word Jumps
* **Goal**: Move to the end of words using `e`.
* **Keystrokes**: Put your cursor at the start and press `e` repeatedly. Notice how it stops at the last character of each word.
* **Practice Block**:
  ```text
  Quick brown fox jumps.
  ```

### Exercise 5: Jump to Start/End of Line
* **Goal**: Jump instantly to the start (`0`) and end (`$`) of a line.
* **Keystrokes**: Press `$` to go to the end of the line, then `0` to return to the beginning.
* **Practice Block**:
  ```text
  Start of the line ------------------------------------> End of the line
  ```

### Exercise 6: First Non-blank Character
* **Goal**: Move to the first non-space character using `^`.
* **Keystrokes**: Press `^` to jump past the leading whitespace.
* **Practice Block**:
  ```text
      <- Spaces here. Cursor starts at line start, jumps to 'c'.
  ```

### Exercise 7: Top and Bottom of File
* **Goal**: Jump to the absolute top (`gg`) and bottom (`G`) of the file.
* **Keystrokes**: Press `G` to teleport to the end of this document, then `gg` to return to the top, then return to this page.

### Exercise 8: Navigation by Line Number
* **Goal**: Jump to a specific line number.
* **Keystrokes**: Type `:80` then `<Enter>` to jump to line 80, then return.

### Exercise 9: Inline Character Search (Forward)
* **Goal**: Jump directly to a character in the current line using `f`.
* **Keystrokes**: Put your cursor at the start of the line, type `fz` to jump directly to the letter `z`.
* **Practice Block**:
  ```text
  Searching for the hidden zebra in this sentence.
  ```

### Exercise 10: Inline Character Search (Backward)
* **Goal**: Search backward for a character using `F`.
* **Keystrokes**: Move cursor to the end of the line, type `Fm` to jump backward to the letter `m`.
* **Practice Block**:
  ```text
  My monkey made a massive mess.
  ```

---

## 2. Precise Navigation & Search (11-20)

### Exercise 11: Inline Till Search (Forward)
* **Goal**: Jump just before a character using `t`.
* **Keystrokes**: Put your cursor at the start, type `t;` to jump to the character right before the semicolon.
* **Practice Block**:
  ```text
  const config = { debug: true };
  ```

### Exercise 12: Inline Till Search (Backward)
* **Goal**: Jump just after a character backward using `T`.
* **Keystrokes**: Put cursor at the end of the line, type `T"` to jump to the space right after the first double quote.
* **Practice Block**:
  ```text
  message = "Hello, world!"
  ```

### Exercise 13: Repeating Inline Searches
* **Goal**: Repeat character searches using `;` (same direction) and `,` (opposite direction).
* **Keystrokes**: Type `fa` to find the first `a`, then press `;` repeatedly to find subsequent `a`'s, and `,` to go back.
* **Practice Block**:
  ```text
  banana papaya apple apricot avocado
  ```

### Exercise 14: Match Bracket Navigation
* **Goal**: Jump between matching brackets using `%`.
* **Keystrokes**: Place your cursor on the opening `{` and press `%` to jump to the closing `}`. Press `%` again to go back.
* **Practice Block**:
  ```javascript
  function test() {
    if (true) {
      console.log("Match me!");
    }
  }
  ```

### Exercise 15: Jump by Paragraph
* **Goal**: Jump forward/backward across blank lines using `}` and `{`.
* **Keystrokes**: Place cursor at the top block, press `}` to skip the entire block to the next one.
* **Practice Block**:
  ```text
  Paragraph 1: This is block one of text.
  It spans multiple lines.

  Paragraph 2: This is block two.
  ```

### Exercise 16: Screen Scrolling
* **Goal**: Scroll down (`Ctrl+d`) and up (`Ctrl+u`) by half screens.
* **Keystrokes**: Press `Ctrl+d` to scroll down, then `Ctrl+u` to scroll up.

### Exercise 17: Search Forward
* **Goal**: Search for a term using `/`.
* **Keystrokes**: Type `/searchterm` and press `<Enter>`.
* **Practice Block**:
  ```text
  Nothing here... searchterm is located right here!
  ```

### Exercise 18: Search Backward
* **Goal**: Search backward using `?`.
* **Keystrokes**: Type `?previous_match` and press `<Enter>`.
* **Practice Block**:
  ```text
  Here is the previous_match.
  [Cursor starts here]
  ```

### Exercise 19: Cycle Search Results
* **Goal**: Cycle through search results with `n` (next) and `N` (previous).
* **Keystrokes**: Type `/find` and `<Enter>`, then press `n` repeatedly to cycle down, and `N` to cycle up.
* **Practice Block**:
  ```text
  find one, find two, find three, find four.
  ```

### Exercise 20: Search Word Under Cursor
* **Goal**: Jump to other occurrences of the word under the cursor using `*` (forward) or `#` (backward).
* **Keystrokes**: Put cursor on the word `apple` and press `*`.
* **Practice Block**:
  ```text
  I like apple pies, apple juice, and fresh apple cider.
  ```

---

## 3. Core Editing & Insert Mode (21-30)

### Exercise 21: Insert Mode Before Cursor
* **Goal**: Enter insert mode before the cursor with `i`.
* **Keystrokes**: Put cursor on `w` in `world`, type `i`, write `brave new `, press `<Esc>`.
* **Practice Block**:
  ```text
  Hello world!
  ```
* **Expected Outcome**: `Hello brave new world!`

### Exercise 22: Append Mode After Cursor
* **Goal**: Enter insert mode after the cursor with `a`.
* **Keystrokes**: Put cursor on `o` in `auto`, type `a`, write `matic`, press `<Esc>`.
* **Practice Block**:
  ```text
  This is auto coding.
  ```
* **Expected Outcome**: `This is automatic coding.`

### Exercise 23: Insert at Start of Line
* **Goal**: Jump to start of line and insert with `I`.
* **Keystrokes**: Put cursor anywhere on the line, type `I`, write `TODO: `, press `<Esc>`.
* **Practice Block**:
  ```text
  fix this broken function.
  ```
* **Expected Outcome**: `TODO: fix this broken function.`

### Exercise 24: Append at End of Line
* **Goal**: Jump to end of line and insert with `A`.
* **Keystrokes**: Put cursor anywhere on the line, type `A`, write `;`, press `<Esc>`.
* **Practice Block**:
  ```javascript
  const count = 42
  ```
* **Expected Outcome**: `const count = 42;`

### Exercise 25: Open New Line Below
* **Goal**: Open a new line below with `o`.
* **Keystrokes**: Put cursor on the line, type `o`, write `Line Two`, press `<Esc>`.
* **Practice Block**:
  ```text
  Line One
  ```
* **Expected Outcome**:
  ```text
  Line One
  Line Two
  ```

### Exercise 26: Open New Line Above
* **Goal**: Open a new line above with `O`.
* **Keystrokes**: Put cursor on the line, type `O`, write `Header`, press `<Esc>`.
* **Practice Block**:
  ```text
  Body Paragraph.
  ```
* **Expected Outcome**:
  ```text
  Header
  Body Paragraph.
  ```

### Exercise 27: Delete Single Character
* **Goal**: Delete characters under cursor using `x`.
* **Keystrokes**: Place cursor on the extra `e` in `errror` and press `x`.
* **Practice Block**:
  ```text
  This is a spelling errror.
  ```
* **Expected Outcome**: `This is a spelling error.`

### Exercise 28: Replace Single Character
* **Goal**: Replace character under cursor with `r`.
* **Keystrokes**: Place cursor on `x` in `cxt`, type `ra`.
* **Practice Block**:
  ```text
  I love my cxt.
  ```
* **Expected Outcome**: `I love my cat.`

### Exercise 29: Undo and Redo
* **Goal**: Undo changes with `u` and redo with `Ctrl+r`.
* **Keystrokes**: Delete the word `Mistake` with `dw`, then press `u` to restore it, then press `Ctrl+r` to delete it again.
* **Practice Block**:
  ```text
  Clear this Mistake now.
  ```

### Exercise 30: The Repeat Dot Command
* **Goal**: Repeat the last modification using `.`.
* **Keystrokes**: Place cursor on `x` in `xone`, type `rx`, then go to `xtwo` and press `.`, then `xthree` and press `.`.
* **Practice Block**:
  ```text
  replace: xone xtwo xthree
  ```
* **Expected Outcome**: `replace: xone xone xone` (or `xone` replaced with `x` on all).

---

## 4. Deleting & Changing (31-40)

### Exercise 31: Delete Word
* **Goal**: Delete word from cursor to end using `dw`.
* **Keystrokes**: Put cursor on `b` in `bad`, press `dw`.
* **Practice Block**:
  ```text
  Keep the good stuff bad and delete bad things.
  ```
* **Expected Outcome**: `Keep the good stuff and delete bad things.`

### Exercise 32: Delete to End of Line
* **Goal**: Delete to end of line using `D` or `d$`.
* **Keystrokes**: Put cursor after `clean`, press `D`.
* **Practice Block**:
  ```text
  Keep this line clean. Remove everything after this point.
  ```
* **Expected Outcome**: `Keep this line clean.`

### Exercise 33: Change Word
* **Goal**: Change a word using `cw`.
* **Keystrokes**: Put cursor on `slow`, type `cw`, write `fast`, press `<Esc>`.
* **Practice Block**:
  ```text
  We want slow code execution.
  ```
* **Expected Outcome**: `We want fast code execution.`

### Exercise 34: Change to End of Line
* **Goal**: Change to end of line using `C`.
* **Keystrokes**: Put cursor on the space after `is`, type `C`, write `great!`, press `<Esc>`.
* **Practice Block**:
  ```text
  LazyVim is old and slow.
  ```
* **Expected Outcome**: `LazyVim is great!`

### Exercise 35: Delete Entire Line
* **Goal**: Delete entire lines using `dd`.
* **Keystrokes**: Place cursor on the second line and press `dd`.
* **Practice Block**:
  ```text
  Line A
  Delete this entire line!
  Line B
  ```
* **Expected Outcome**:
  ```text
  Line A
  Line B
  ```

### Exercise 36: Change Entire Line
* **Goal**: Change entire line using `cc`.
* **Keystrokes**: Place cursor on the middle line, type `cc`, write `Success!`, press `<Esc>`.
* **Practice Block**:
  ```text
  Start
  This line is garbage.
  Done
  ```
* **Expected Outcome**:
  ```text
  Start
  Success!
  Done
  ```

### Exercise 37: Yank (Copy) and Paste Line
* **Goal**: Copy lines with `yy` and paste below with `p`.
* **Keystrokes**: Put cursor on the first line, press `yy`, move cursor down, press `p`.
* **Practice Block**:
  ```text
  Clone this line.
  [Cursor here]
  ```
* **Expected Outcome**:
  ```text
  Clone this line.
  Clone this line.
  ```

### Exercise 38: Paste Before Cursor
* **Goal**: Paste above with `P`.
* **Keystrokes**: Delete line 2 using `dd`, move cursor to line 1, press `P`.
* **Practice Block**:
  ```text
  Line 1: I should be first.
  Line 2: Put me on top!
  ```
* **Expected Outcome**:
  ```text
  Line 2: Put me on top!
  Line 1: I should be first.
  ```

### Exercise 39: Join Lines
* **Goal**: Join lines using `J`.
* **Keystrokes**: Put cursor on line 1, press `J`.
* **Practice Block**:
  ```text
  Join me with
  the next line.
  ```
* **Expected Outcome**: `Join me with the next line.`

### Exercise 40: Delete to Character
* **Goal**: Delete up to a specific character with `df`.
* **Keystrokes**: Place cursor on the first parenthesis `(`, press `df)`.
* **Practice Block**:
  ```text
  Keep this. (Delete everything inside and the parens) Leave this.
  ```
* **Expected Outcome**: `Keep this.  Leave this.`

---

## 5. Text Objects: The Magic of Vim (41-50)

### Exercise 41: Delete Inside Word
* **Goal**: Delete current word without deleting surrounding spaces with `diw`.
* **Keystrokes**: Place cursor inside `obnoxious`, press `diw`.
* **Practice Block**:
  ```text
  Remove the obnoxious word here.
  ```
* **Expected Outcome**: `Remove the  word here.`

### Exercise 42: Delete Around Word
* **Goal**: Delete current word and one surrounding space with `daw`.
* **Keystrokes**: Place cursor inside `obnoxious`, press `daw`.
* **Practice Block**:
  ```text
  Remove the obnoxious word here.
  ```
* **Expected Outcome**: `Remove the word here.`

### Exercise 43: Change Inside Quotes
* **Goal**: Change the contents of double quotes using `ci"`.
* **Keystrokes**: Place cursor inside `"bad config"`, type `ci"`, write `good config`, press `<Esc>`.
* **Practice Block**:
  ```javascript
  const status = "bad config";
  ```
* **Expected Outcome**: `const status = "good config";`

### Exercise 44: Change Around Quotes
* **Goal**: Change content and the quotes using `ca"`.
* **Keystrokes**: Place cursor inside `"string"`, type `ca"`, write `42`, press `<Esc>`.
* **Practice Block**:
  ```javascript
  let val = "string";
  ```
* **Expected Outcome**: `let val = 42;`

### Exercise 45: Delete Inside Parentheses
* **Goal**: Delete inside parentheses using `di(`.
* **Keystrokes**: Place cursor inside `(some_params, more_params)`, press `di(`.
* **Practice Block**:
  ```javascript
  calculate_total(some_params, more_params);
  ```
* **Expected Outcome**: `calculate_total();`

### Exercise 46: Delete Around Braces
* **Goal**: Delete braces and content using `da{`.
* **Keystrokes**: Place cursor inside `{ code block }`, press `da{`.
* **Practice Block**:
  ```javascript
  if (debug) { code block } else { keep_me }
  ```
* **Expected Outcome**: `if (debug)  else { keep_me }`

### Exercise 47: Change Inside Tag
* **Goal**: Edit HTML tag content using `cit`.
* **Keystrokes**: Place cursor inside `Old Header`, type `cit`, write `New Title`, press `<Esc>`.
* **Practice Block**:
  ```html
  <h1>Old Header</h1>
  ```
* **Expected Outcome**: `<h1>New Title</h1>`

### Exercise 48: Yank Around Paragraph
* **Goal**: Yank entire paragraph using `yap`.
* **Keystrokes**: Place cursor on line 1, type `yap`, move to the bottom line, press `p`.
* **Practice Block**:
  ```text
  Paragraph block line 1.
  Paragraph block line 2.

  [Paste below this line]
  ```

### Exercise 49: Change Inside Single Quotes
* **Goal**: Change inside single quotes using `ci'`.
* **Keystrokes**: Place cursor on `unstable`, type `ci'`, write `stable`, press `<Esc>`.
* **Practice Block**:
  ```python
  version = 'unstable'
  ```
* **Expected Outcome**: `version = 'stable'`

### Exercise 50: Delete Inside Backticks
* **Goal**: Delete inside backticks using `di``.
* **Keystrokes**: Place cursor inside backticks, press `di``.
* **Practice Block**:
  ```javascript
  const msg = `Delete all of this dynamic text`;
  ```
* **Expected Outcome**: `const msg = ``;`

---

## 6. Visual Mode & Block Editing (51-60)

### Exercise 51: Character Visual Selection
* **Goal**: Select character-wise with `v`.
* **Keystrokes**: Place cursor on `S` in `Select`, press `v`, move cursor right with `l` or `w` to highlight the phrase, press `d` to delete it.
* **Practice Block**:
  ```text
  Please Select this exact phrase and delete it.
  ```
* **Expected Outcome**: `Please  and delete it.`

### Exercise 52: Line Visual Selection
* **Goal**: Select entire lines with `V`.
* **Keystrokes**: Place cursor on line 1, press `V`, move down one line, press `d`.
* **Practice Block**:
  ```text
  Remove this line.
  Remove this line too.
  Keep this line.
  ```
* **Expected Outcome**: `Keep this line.`

### Exercise 53: Visual Block Selection
* **Goal**: Select block-wise with `Ctrl+v`.
* **Keystrokes**: Place cursor on the first `X`, press `Ctrl+v`, press `j` two times, press `l` two times, press `d`.
* **Practice Block**:
  ```text
  XXX-One
  XXX-Two
  XXX-Three
  ```
* **Expected Outcome**:
  ```text
  -One
  -Two
  -Three
  ```

### Exercise 54: Visual Block Multi-line Insert
* **Goal**: Insert text on multiple lines simultaneously using block visual mode.
* **Keystrokes**: Put cursor on the first `[` of `[item]`, press `Ctrl+v`, press `j` two times, press `I` (capital i), type `* `, press `<Esc>`. Wait 1 second for Neovim to apply.
* **Practice Block**:
  ```text
  [item] apples
  [item] oranges
  [item] bananas
  ```
* **Expected Outcome**:
  ```text
  * [item] apples
  * [item] oranges
  * [item] bananas
  ```

### Exercise 55: Visual Block Multi-line Append
* **Goal**: Append text to multiple lines using block visual mode.
* **Keystrokes**: Put cursor on the first `1` in `item1`, press `Ctrl+v`, press `j` two times, press `$`, press `A`, type ` - DONE`, press `<Esc>`.
* **Practice Block**:
  ```text
  item1
  item2
  item3
  ```
* **Expected Outcome**:
  ```text
  item1 - DONE
  item2 - DONE
  item3 - DONE
  ```

### Exercise 56: Indent Multiple Lines
* **Goal**: Indent lines in Visual Line mode.
* **Keystrokes**: Highlight lines 2 and 3 with `V`, press `>`.
* **Practice Block**:
  ```javascript
  function loop() {
  console.log("indent me");
  console.log("indent me too");
  }
  ```
* **Expected Outcome**:
  ```javascript
  function loop() {
    console.log("indent me");
    console.log("indent me too");
  }
  ```

### Exercise 57: Toggle Case
* **Goal**: Toggle uppercase/lowercase in visual mode using `~`.
* **Keystrokes**: Place cursor on `loud`, press `viw`, then press `~`.
* **Practice Block**:
  ```text
  this is loud typing.
  ```
* **Expected Outcome**: `this is LOUD typing.`

### Exercise 58: Visual Block Delete & Replace
* **Goal**: Replace a block of characters with a single character.
* **Keystrokes**: Put cursor on the first `0`, press `Ctrl+v`, press `j` two times, press `l` two times, press `r`, type `x`.
* **Practice Block**:
  ```text
  000-A
  000-B
  000-C
  ```
* **Expected Outcome**:
  ```text
  xxx-A
  xxx-B
  xxx-C
  ```

### Exercise 59: Visual Range Sorting
* **Goal**: Sort list lines using `:sort`.
* **Keystrokes**: Highlight all fruit lines with `V`, type `:sort` and press `<Enter>`.
* **Practice Block**:
  ```text
  Cherry
  Banana
  Apple
  ```
* **Expected Outcome**:
  ```text
  Apple
  Banana
  Cherry
  ```

### Exercise 60: Replace within Visual Selection
* **Goal**: Run search and replace restricted to visual selection.
* **Keystrokes**: Highlight the text block with `V`, type `:s/foo/bar/g` and press `<Enter>`.
* **Practice Block**:
  ```text
  foo test foo
  foo other foo
  ```
* **Expected Outcome**:
  ```text
  bar test bar
  bar other bar
  ```

---

## 7. Registers, Macros, and Marks (61-70)

### Exercise 61: Copy to Named Register
* **Goal**: Yank into a specific register with `"ay`.
* **Keystrokes**: Put cursor on `SecretToken`, type `"ayiw`.
* **Practice Block**:
  ```text
  SecretToken
  ```

### Exercise 62: Paste from Named Register
* **Goal**: Paste from register `a` with `"ap`.
* **Keystrokes**: Go to the destination block and type `"ap`.
* **Practice Block**:
  ```text
  Paste here: 
  ```
* **Expected Outcome**: `Paste here: SecretToken`

### Exercise 63: Append to Named Register
* **Goal**: Append to register `a` using `"Ay`.
* **Keystrokes**: Go to `SecondPart` and type `"Ayiw`. This appends `SecondPart` to the existing `SecretToken` in register `a`.
* **Practice Block**:
  ```text
  SecondPart
  ```

### Exercise 64: Copy to System Clipboard
* **Goal**: Copy text to system clipboard with `"+y`.
* **Keystrokes**: Highlight the text with `viw`, type `"+y`. Try pasting it outside Neovim.
* **Practice Block**:
  ```text
  CopyMeToSystemClipboard
  ```

### Exercise 65: Paste from System Clipboard
* **Goal**: Paste system clipboard content with `"+p`.
* **Keystrokes**: Copy some text from another application, then type `"+p` in the practice block.
* **Practice Block**:
  ```text
  Clipboard content goes here: 
  ```

### Exercise 66: Record a Macro
* **Goal**: Record a series of keystrokes with `qa`.
* **Keystrokes**: Put cursor on `user1`, type `qa`, press `I`, type `prefix_`, press `<Esc>`, press `q` (to stop recording).
* **Practice Block**:
  ```text
  user1
  ```
* **Expected Outcome**: `prefix_user1`

### Exercise 67: Play back a Macro
* **Goal**: Play back macro `a` with `@a`.
* **Keystrokes**: Put cursor on `user2`, type `@a`.
* **Practice Block**:
  ```text
  user2
  ```
* **Expected Outcome**: `prefix_user2`

### Exercise 68: Run Macro on Multiple Lines
* **Goal**: Run a macro on a range of lines.
* **Keystrokes**: Highlight lines with `V`, type `:normal @a` and press `<Enter>`.
* **Practice Block**:
  ```text
  user3
  user4
  user5
  ```
* **Expected Outcome**:
  ```text
  prefix_user3
  prefix_user4
  prefix_user5
  ```

### Exercise 69: Local Marks
* **Goal**: Place and jump to a mark using `m` and `'`.
* **Keystrokes**: Position cursor on line below, press `ma`. Navigate somewhere else in the document, then press `'a` to teleport back.
* **Practice Block**:
  ```text
  Mark this exact line.
  ```

### Exercise 70: Jump to Last Change
* **Goal**: Teleport back to the location of your last edit using `` `.` ``.
* **Keystrokes**: Edit the word `change` to `edited`, scroll away, then type `` `.` ``.
* **Practice Block**:
  ```text
  Make a change here.
  ```

---

## 8. Search and Replace with Regex (71-80)

### Exercise 71: Substitute on Current Line
* **Goal**: Replace first match on current line with `:s/old/new/`.
* **Keystrokes**: Put cursor on the line, type `:s/bad/good/` and press `<Enter>`.
* **Practice Block**:
  ```text
  This is a bad bad line.
  ```
* **Expected Outcome**: `This is a good bad line.`

### Exercise 72: Replace All on Current Line
* **Goal**: Replace all matches on current line with `:s/old/new/g`.
* **Keystrokes**: Put cursor on the line, type `:s/bad/good/g` and press `<Enter>`.
* **Practice Block**:
  ```text
  This is a bad bad line.
  ```
* **Expected Outcome**: `This is a good good line.`

### Exercise 73: Global Substitute in File
* **Goal**: Replace all matches globally with `:%s/old/new/g`.
* **Keystrokes**: Type `:%s/PlaceholderVar/activeValue/g` and press `<Enter>`.
* **Practice Block**:
  ```text
  let key = PlaceholderVar;
  let secret = PlaceholderVar;
  ```
* **Expected Outcome**:
  ```text
  let key = activeValue;
  let secret = activeValue;
  ```

### Exercise 74: Global Substitute with Confirmation
* **Goal**: Confirm each replacement using the `c` flag.
* **Keystrokes**: Type `:%s/ConfirmMe/Done/gc`, then press `y` for yes, `n` for no.
* **Practice Block**:
  ```text
  ConfirmMe (Replace)
  ConfirmMe (Replace)
  ```

### Exercise 75: Case Insensitive Search/Replace
* **Goal**: Ignore case in search/replace with the `i` flag.
* **Keystrokes**: Type `:%s/lowercase/MATCH/gi`.
* **Practice Block**:
  ```text
  LOWERCASE and lowercase
  ```
* **Expected Outcome**: `MATCH and MATCH`

### Exercise 76: Match Start of Word Regex
* **Goal**: Replace words starting with a pattern using `\<`.
* **Keystrokes**: Type `:%s/\<in/out/g` (replaces `in` in `inside` but not `pin`).
* **Practice Block**:
  ```text
  inside a pin
  ```
* **Expected Outcome**: `outside a pin`

### Exercise 77: Regex Group Capture Swapping
* **Goal**: Swap two words using regex capture groups.
* **Keystrokes**: Type `:%s/\(\w\+\), \(\w\+\)/\2 \1/g` and press `<Enter>`.
* **Practice Block**:
  ```text
  Lastname, Firstname
  ```
* **Expected Outcome**: `Firstname Lastname`

### Exercise 78: Global Delete Matching Lines
* **Goal**: Delete all lines matching a pattern with `:g/pattern/d`.
* **Keystrokes**: Type `:g/DELETE/d` and press `<Enter>`.
* **Practice Block**:
  ```text
  Line 1: KEEP
  Line 2: DELETE me
  Line 3: KEEP
  Line 4: DELETE me too
  ```
* **Expected Outcome**:
  ```text
  Line 1: KEEP
  Line 3: KEEP
  ```

### Exercise 79: Inverse Global Delete
* **Goal**: Delete all lines that DO NOT match a pattern with `:v/pattern/d` or `:g!/pattern/d`.
* **Keystrokes**: Type `:v/KEEP/d` and press `<Enter>`.
* **Practice Block**:
  ```text
  Discard
  KEEP this line
  Trash
  ```
* **Expected Outcome**: `KEEP this line`

### Exercise 80: Run Normal Command on Matching Lines
* **Goal**: Run a normal mode command globally on lines matching a pattern.
* **Keystrokes**: Type `:g/comment/norm! I// ` and press `<Enter>`.
* **Practice Block**:
  ```text
  comment line one
  other line
  comment line two
  ```
* **Expected Outcome**:
  ```text
  // comment line one
  other line
  // comment line two
  ```

---

## 9. LazyVim Splits, Windows, & UI (81-90)

*Note: For the next sections, we will use LazyVim's default keymaps (with `<Space>` as Leader).*

### Exercise 81: Vertical Split
* **Goal**: Split your active workspace vertically.
* **Keystrokes**: Press `<Space> |` (space, then pipe/vertical bar key).
* **Verify**: A new vertical pane opens on the right.

### Exercise 82: Horizontal Split
* **Goal**: Split your active workspace horizontally.
* **Keystrokes**: Press `<Space> -` (space, then minus/hyphen key).
* **Verify**: A new horizontal split pane opens.

### Exercise 83: Navigate Between Windows
* **Goal**: Move cursor across split windows without mouse.
* **Keystrokes**: Press `Ctrl+w` followed by `h` (left), `j` (down), `k` (up), or `l` (right).
* **Alternative**: LazyVim binds this to `Ctrl+h`, `Ctrl+j`, `Ctrl+k`, `Ctrl+l` directly! Try both.

### Exercise 84: Close Current Window
* **Goal**: Close the current split window.
* **Keystrokes**: Press `<C-w>q` or type `:q` and press `<Enter>`.

### Exercise 85: Equalize Split Sizes
* **Goal**: Reset window layout to equal sizes.
* **Keystrokes**: Press `Ctrl+w` followed by `=`.

### Exercise 86: Neo-tree Toggle
* **Goal**: Open and close the directory file explorer.
* **Keystrokes**: Press `<Space> e`.
* **Verify**: Neo-tree side panel toggles on the left.

### Exercise 87: Navigate & Edit files in Neo-tree
* **Goal**: Add a file from Neo-tree.
* **Keystrokes**: Press `<Space> e` to open Neo-tree, press `l` or `j` to hover a folder, press `a` to create a file. Type `practice.txt` and press `<Enter>`. Close it with `<Space> e`.

### Exercise 88: Manage Tabs
* **Goal**: Open a new tab page.
* **Keystrokes**: Type `:tabnew` and press `<Enter>`.

### Exercise 89: Switch Tabs
* **Goal**: Cycle tab pages.
* **Keystrokes**: Press `gt` to go to the next tab, and `gT` to go to the previous tab. Close the current tab with `:q`.

### Exercise 90: Toggle Floating Terminal
* **Goal**: Open LazyVim's built-in floating terminal.
* **Keystrokes**: Press `<Space> ft`. Type `exit` or press `<Space> ft` again to close it.

---

## 10. LazyVim Buffers, Telescope, & LSP (91-100)

### Exercise 91: Find Files with Telescope
* **Goal**: Quickly open files in your project.
* **Keystrokes**: Press `<Space> <Space>` (or `<Space> ff`). Type `VIM_TUTORIAL.md` and press `<Enter>` to open it.

### Exercise 92: Live Grep (Search Text)
* **Goal**: Find occurrences of text project-wide.
* **Keystrokes**: Press `<Space> fg` (or `<Space> /`). Type `Zen of Modes` and select the result in `VIM_TUTORIAL.md`.

### Exercise 93: Cycle Buffers
* **Goal**: Switch between open files in bufferline.
* **Keystrokes**: Press `Shift+l` (or `]b`) to move to the next buffer, and `Shift+h` (or `[b`) to move to the previous buffer.

### Exercise 94: Delete Buffer
* **Goal**: Close the current file buffer without closing your split window.
* **Keystrokes**: Press `<Space> bd`.

### Exercise 95: Pin Buffer
* **Goal**: Pin a buffer so it stays in the buffer tabline.
* **Keystrokes**: Press `<Space> bp`.

### Exercise 96: Go to Definition (LSP)
* **Goal**: Jump directly to a function or variable's code definition.
* **Keystrokes**: In a supported codebase, hover a symbol and press `gd`. Press `Ctrl+o` to jump back to your starting point.

### Exercise 97: Go to References (LSP)
* **Goal**: View all references of a function or class.
* **Keystrokes**: Hover a symbol and press `gr`. A list will pop up in Telescope. Press `Esc` to close.

### Exercise 98: Code Actions & Quick Fixes (LSP)
* **Goal**: Use LSP quick fixes for errors or warnings.
* **Keystrokes**: Position cursor on a syntax error/warning and press `<Space> ca`.

### Exercise 99: Rename Symbol (LSP)
* **Goal**: Rename a symbol project-wide.
* **Keystrokes**: Hover a variable/function and press `<Space> cr`. Type the new name and press `<Enter>`.

### Exercise 100: Open LazyGit
* **Goal**: Open the fully featured Git client inside Neovim.
* **Keystrokes**: Press `<Space> gg`. Press `q` to exit LazyGit.

---
## Summary Checklist

Keep practicing! Complete these 100 exercises multiple times until they become muscle memory.
- [ ] Navigation (1-20)
- [ ] Basic Editing (21-40)
- [ ] Text Objects & Visual Block (41-60)
- [ ] Macros & Search (61-80)
- [ ] Splits & IDE Features (81-100)
