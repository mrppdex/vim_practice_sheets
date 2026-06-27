# Neovim Advanced & Expert Mastery Tutorial

Welcome to the **Advanced & Expert Neovim Mastery Tutorial**. This document is designed to be opened directly inside Neovim (`nvim ADVANCED_EXPERT_PRACTICE.md`). 

Each section contains a theoretical explanation, a specific goal, the required keystrokes, and an interactive **Practice Block** where you can run the commands directly in this file.

---

## Table of Contents
1. [Advanced Registers: Yank Registers and the Black Hole (Advanced)](#1-advanced-registers-yank-registers-and-the-black-hole)
2. [Macro Sorcery: Running in Parallel and Direct Editing (Expert)](#2-macro-sorcery-running-in-parallel-and-direct-editing)
3. [The Power of Global Commands (`:g` and `:v`) (Expert)](#3-the-power-of-global-commands-g-and-v)
4. [External Shell Integration: Piping Text through CLI tools (Advanced)](#4-external-shell-integration-piping-text-through-cli-tools)
5. [Quickfix Project-Wide Refactoring (`:cdo` and `:cfdo`) (Expert)](#5-quickfix-project-wide-refactoring-cdo-and-cfdo)
6. [The Change List and Alternate File Navigation (Advanced)](#6-the-change-list-and-alternate-file-navigation-advanced)
7. [Manual and Automatic Text Folding (Advanced)](#7-manual-and-automatic-text-folding-advanced)

---

## 1. Advanced Registers: Yank Registers and the Black Hole

### The Problem
When you yank text with `y` and then delete a word with `dw` or `dd` before pasting, your yanked text is lost because Vim's unnamed register `"` is overwritten by the deletion.

### The Solution
* **The Yank Register (`"0`)**: When you copy text, Vim always saves it in register `0` (the yank register). Deletions *never* overwrite register `0`.
* **The Black Hole Register (`"_`)**: Deleting text using `"_d` discards it completely without modifying *any* registers, keeping your clipboard clean.

---

### Exercise 1.1: Pasting from the Yank Register
* **Goal**: Copy the word `yanked_secret`, delete the word `delete_me`, and paste `yanked_secret` in its place.
* **Keystrokes**:
  1. Place cursor on `yanked_secret`, copy it: `yiw`
  2. Move to `delete_me`, delete it: `diw`
  3. Paste from register `0`: `"0p`
* **Practice Block**:
  ```text
  Source: yanked_secret
  Target: Replace yanked_secret here.
  ```
* **Expected Outcome**:
  ```text
  Source: yanked_secret
  Target: Replace yanked_secret here.
  ```

---

### Exercise 1.2: Using the Black Hole Register
* **Goal**: Copy `keep_this_safe`, delete `trash_word` using the black hole register, and paste `keep_this_safe` using the standard `p`.
* **Keystrokes**:
  1. Copy `keep_this_safe`: `yiw`
  2. Move to `trash_word`, delete it into black hole: `"_diw`
  3. Paste the original yanked word: `p`
* **Practice Block**:
  ```text
  Safe: keep_this_safe
  Trash: Replace  keep_this_safe here.
  ```
* **Expected Outcome**:
  ```text
  Safe: keep_this_safe
  Trash: Replace keep_this_safe here.
  ```

---

## 2. Macro Sorcery: Running in Parallel and Direct Editing

### Parallel Macro Execution
Normally, you run a macro with `@a`. But if a macro fails or hits a line boundary, running it over 50 lines sequentially will stop early. Instead, we can select lines in **Visual Mode** and run the macro on all lines in **parallel** using:
```vim
:normal @a
```
*(Or `:norm @a`)*

### Direct Macro Editing
If your macro has a typo, you don't need to re-record the whole thing. You can paste the macro contents as text into your buffer, edit it, and yank it back into the register:
* Paste macro `a`: `"ap`
* Edit the keystrokes in the buffer.
* Yank back to register `a`: `"ay$`

---

### Exercise 2.1: Parallel Macro Execution
* **Goal**: Format the lines below to have double quotes and trailing commas. We will record the macro on the first line, then run it on the others at once.
* **Keystrokes**:
  1. Position cursor on the start of `apple`.
  2. Record in register `q`: `qq`
  3. Insert quote at start: `i"` then `Esc`
  4. Append quote and comma at end: `A",` then `Esc`
  5. Stop recording: `q`
  6. Select lines `banana` to `date` in Visual Line mode: `V` and move down.
  7. Run macro on the selection: Type `:norm @q` and press `Enter`.
* **Practice Block**:
  ```text
  'apple'
  'banana'
  'cherry'
  'date'
  ```
* **Expected Outcome**:
  ```text
  "apple",
  "banana",
  "cherry",
  "date",
  ```

---

### Exercise 2.2: Editing an Existing Macro
* **Goal**: Correct the macro in register `m` to append a semicolon `;` instead of a colon `:`.
* **Setup**: Register `m` is pre-loaded with the keystrokes `A:` (Appends colon).
* **Keystrokes**:
  1. Load the macro into `m` first: Clear register `m` and record `A:` (Press `qm`, then `A`, type `:`, hit `Esc`, then `q`).
  2. Paste it on a new line: `"mp`
  3. Edit the `:` in the text to `;`.
  4. Yank the text back into register `m`: `"my$`
  5. Move to the test line and play it back: `@m`
* **Practice Block**:
  ```text
  Macro value will be pasted below:

  Test line to append semicolon;
  ```
* **Expected Outcome**:
  ```text
  Test line to append semicolon;
  ```

---

## 3. The Power of Global Commands (`:g` and `:v`)

The `:g` (global) command runs a normal mode command on all lines matching a pattern. The `:v` command does the inverse (runs on lines that *do not* match).

* **Syntax**: `:[range]g/pattern/command`
* **Delete lines matching pattern**: `:g/pattern/d`
* **Run normal keys on matching lines**: `:g/pattern/norm I// `

---

### Exercise 3.1: Deleting All Comment Lines
* **Goal**: Delete all comment lines starting with `#` in the configuration block.
* **Keystrokes**:
  1. Move your cursor inside the practice block.
  2. Run:
     ```vim
     :.,+5g/^#/d
     ```
     *(Note: `.,+5` restricts the command to the current line and the next 5 lines so you don't delete comments in the rest of this file).*
* **Practice Block**:
  ```text
  port = 8080
  ssl = true
  log = "info"
  ```
* **Expected Outcome**:
  ```text
  port = 8082
  ssl = true
  log = "INFO"
  ```

---

### Exercise 3.2: Inverse Commenting with `:v`
* **Goal**: Comment out all lines that *do not* have the word `keep` by appending `# ` to the start.
* **Keystrokes**:
  1. Place your cursor on the first line of the practice block.
  2. Run:
     ```vim
     :.,+4v/keep/norm I# 
     ```
* **Practice Block**:
  ```text
  process_a = true
  keep_this_variable = 100
  process_b = false
  keep_that_too = 200
  process_c = true
  ```
* **Expected Outcome**:
  ```text
  # process_a = true
  keep_this_variable = 100
  # process_b = false
  keep_that_too = 200
  # process_c = true
  ```

---

## 4. External Shell Integration: Piping Text through CLI tools

Vim allows you to filter text through external CLI utilities using the `!` operator.
* **Syntax**: `:[range]!command`
* **Filter entire file**: `%!sort` or `%!jq .`
* **Filter visual selection**: `!sort`

---

### Exercise 4.1: Numeric Sorting using system `sort`
* **Goal**: Sort the numbers below in ascending order using the system `sort` tool.
* **Keystrokes**:
  1. Select the list of numbers in Visual Line mode (`V`).
  2. Type `!sort -n` and press `Enter`.
* **Practice Block**:
  ```text
  3
  8
  24
  42
  105
  ```
* **Expected Outcome**:
  ```text
  3
  8
  24
  42
  105
  ```

---

### Exercise 4.2: Inline JSON Formatting using `jq`
* **Goal**: Format the minified JSON block below using `jq`.
* **Keystrokes**:
  1. Select the JSON block in Visual Line mode (`V`).
  2. Type `!jq .` and press `Enter`.
* **Practice Block**:
  
```json
{
  "name": "nvim",
  "type": "editor",
  "awesome": true,
  "tags": [
    "speed",
    "extensible"
  ]
}
```
```
  ```

* **Expected Outcome**:
  ```json
  {
    "name": "nvim",
    "type": "editor",
    "awesome": true,
    "tags": [
      "speed",
      "extensible"
    ]
  }
  ```

---

## 5. Quickfix Project-Wide Refactoring (`:cdo` and `:cfdo`)

The Quickfix list handles compiler errors or search results. Using `:cdo`, you can execute a command on every single item in the quickfix list.

* **`:cdo {cmd}`**: Execute `{cmd}` on each line in the Quickfix list.
* **`:cfdo {cmd}`**: Execute `{cmd}` once per file in the Quickfix list.
* **Common Workflow**:
  1. Search for a word across files: `/search_word` (e.g., using Telescope).
  2. Send search results to Quickfix list: Press `Ctrl+q` in Telescope.
  3. Replace the word across all matched files and save them:
     ```vim
     :cdo s/old_word/new_word/g | update
     ```

---

### Exercise 5.1: Simulated Quickfix Search & Replace
Let's simulate how to run a quickfix find-and-replace locally inside a range.
* **Goal**: Use `:cdo` (simulated via `:windo` or scoped buffer edits) to replace `DONE_REF` with `DONE_REF` in the code below.
* **Keystrokes**:
  1. Search for `DONE_REF` in this file: `/DONE_REF`
  2. If you were working across files, you would run `:vimgrep /DONE_REF/g **/*.py` to populate the quickfix list.
  3. Run the project replacement:
     ```vim
     :cdo %s/DONE_REF/DONE_REF/g | update
     ```
     *(Note: This is an explanation of the command; in practice, you run this once you have populated the quickfix list via `:vimgrep` or Telescope search).*

---

## 6. The Change List and Alternate File Navigation

Vim maintains a history of where you recently modified text in your current session (the **Change List**), and a list of files you visited (the **Jump List**).

* **Go to last modification**: `g;` (moves cursor to where you last edited)
* **Go to newer modification**: `g,` (moves forward in the change list)
* **Jump to Alternate File**: `Ctrl+^` (switches back to the last buffer you had open—great for toggling between a test file and source code).

---

### Exercise 6.1: Navigating the Change List
* **Goal**: Edit the word `edit_here_first`, navigate down to `edit_here_second` and modify it, then teleport directly back to the first edit location.
* **Keystrokes**:
  1. Change `edit_here_first` to `done_first`: Move cursor there and type `ciwdone_first` then `Esc`.
  2. Move down to `edit_here_second`, change it to `done_second`: `ciwdone_second` then `Esc`.
  3. Jump back to the location of the first edit: Press `g;`
  4. Notice your cursor jumps straight back to `done_first`!
* **Practice Block**:
  ```text
  First edit: edit_here_first
  ...
  ... (some lines in between)
  ...
  Second edit: edit_here_second
  ```

---

## 7. Manual and Automatic Text Folding

Folding lets you collapse blocks of code to tidy up your editor view.

* **`zf`**: Create fold over selected lines (Visual mode).
* **`zo`**: **O**pen fold under cursor.
* **`zc`**: **C**lose fold under cursor.
* **`za`**: Toggle fold (**a**lternate between open and close).
* **`zd`**: **D**elete fold under cursor.
* **`zR`**: Open all folds in the file.
* **`zM`**: Close all folds in the file.

---

### Exercise 7.1: Manual Visual Folding
* **Goal**: Fold the block of Python code below, toggle it open/closed, then delete the fold.
* **Keystrokes**:
  1. Move cursor to `def complex_calculation():`
  2. Select down to the return line in Visual mode (`V`).
  3. Create fold: `zf` (Notice the lines collapse into a single line summary).
  4. Toggle the fold open: `za`
  5. Toggle the fold closed: `za`
  6. Open it: `zo`
  7. Delete the manual fold definition: `zd`
* **Practice Block**:
  ```python
  def complex_calculation():
      x = 42
      y = 100
      z = x * y
      return z
  ```

---

Congratulations! You have completed the Advanced & Expert Neovim Mastery exercises. Keep practicing these commands to build permanent muscle memory!
