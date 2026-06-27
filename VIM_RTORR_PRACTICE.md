# Interactive Vim & Neovim Mastery Guide (Expanded Edition)
*(Based on the vim.rtorr.com Cheat Sheet)*

This document compiles **every single command and tip** from `vim.rtorr.com`. It features **multiple practice zones** (Repetitions A, B, and C) for every single category. Open this in Neovim (`nvim VIM_RTORR_PRACTICE.md`) and practice until your movements are entirely automatic!

---

## 1. Global & Help Commands

| Command | Action |
|---|---|
| `:h[elp] keyword` | Open help |
| `:sav[eas] file` | Save as |
| `:clo[se]` | Close pane |
| `:ter[minal]` | Open terminal |
| `K` | Open man page/LSP docs |

### Practice Zone 1A (Repetition A)
* **Task**: Hover over `print` and press `K` to view documentation. Then type `:help x` to check normal delete.
```python
print("Practice global commands!")
```

### Practice Zone 1B (Repetition B)
* **Task**: Hover over `std::cout` and press `K`. Then open a terminal panel inside Neovim with `:terminal` (type `exit` to close it).
```cpp
std::cout << "Repetition B" << std::endl;
```

### Practice Zone 1C (Repetition C)
* **Task**: Open helper window for `Ctrl+w` using `:help CTRL-W`, then close it with `:close`.
```text
Practice navigating help documents here.
```

---

## 2. Cursor Movement

| Command | Motion |
|---|---|
| `h`/`j`/`k`/`l` | Left, Down, Up, Right |
| `w`/`W` | Forward by word / WORD |
| `e`/`E` | End of word / WORD |
| `b`/`B` | Backward by word / WORD |
| `ge`/`gE` | Backward to end of word / WORD |
| `0`/`$` | Start / End of line |
| `^`/`g_` | First / Last non-blank char |
| `fx`/`Fx` | Find x (Forward / Backward) |
| `tx`/`Tx` | Till x (Forward / Backward) |
| `;`/`,` | Repeat last f/F/t/T search (Forward / Backward) |
| `%` | Match brackets |
| `H`/`M`/`L` | Top/Middle/Bottom of screen |
| `gg`/`G` | First / Last line of file |
| `zz`/`zt`/`zb` | Center / Top / Bottom screen layout |

### Practice Zone 2A (Repetition A - Word & Inline Motions)
* **Task 1**: Move cursor to start of line, press `W` to jump past punctuation, then return and try with `w`.
* **Task 2**: Find the letters `x`, `y`, and `z` using `f` and `;`.
```javascript
const data = { x: 1, y: 2, z: 3 }; // Target line
```

### Practice Zone 2B (Repetition B - Bracket & Till Motions)
* **Task 1**: Place cursor on `(` and press `%` to find the matching bracket.
* **Task 2**: Place cursor at line start and jump till the double quote using `t"`.
```python
def execute_task(arg_a, arg_b): print("something else")
```

### Practice Zone 2C (Repetition C - Bound & Edge Navigation)
* **Task 1**: Press `^` to jump to the first code character, then `g_` to jump to the last code character (before whitespace/newline).
* **Task 2**: Press `$` to go to line end, then `0` to go to line start.
```css
    .selector-block { content: "value"; }    
```

---

## 3. Insert Mode Keys

| Command | Action |
|---|---|
| `i`/`a` | Insert / Append |
| `I`/`A` | Insert at start / end of line |
| `o`/`O` | New line below / above |
| `ea` | Append at end of word |
| `Ctrl+h`/`Ctrl+w` | Delete char / word backward in insert mode |
| `Ctrl+t`/`Ctrl+d` | Indent / Outdent line |
| `Ctrl+n`/`Ctrl+p` | Autocomplete |

### Practice Zone 3A (Repetition A - Appending & Inserting)
* **Task 1**: Put cursor on the `m` of `item` and press `ea` to add `s` to pluralize it.
* **Task 2**: Press `A` to append a colon `:` at the end of the line.
```yaml
config_items:
```

### Practice Zone 3B (Repetition B - Multi-line Open)
* **Task 1**: Place cursor on line 1, press `o` and type `middle_line`, press `<Esc>`.
* **Task 2**: Press `O` on line 3 to open a line above and write `upper_line`.
```text
line_one
middle_line
upper
line_three
```

### Practice Zone 3C (Repetition C - Autocomplete & Edits)
* **Task 1**: Enter insert mode at the end of line 2, type `proc` and press `Ctrl+n` to auto-complete.
```javascript
const processor_helper = require('./proc');
const active = proc
```

---

## 4. Editing Operations

| Command | Action |
|---|---|
| `r`/`R` | Replace char / Overwrite text |
| `J`/`gJ` | Join lines (with / without space) |
| `g~`/`gu`/`gU` | Toggle case / Lowercase / Uppercase up to motion |
| `cc`/`C` | Change line / Change to end of line |
| `ciw`/`cw` | Change word / Change to end of word |
| `xp` | Swap character under cursor and next |
| `u`/`Ctrl+r` | Undo / Redo |
| `.` | Repeat last change |

### Practice Zone 4A (Repetition A - Replace & Swapping)
* **Task 1**: Put cursor on `x` in `rxe` and replace it with `e` using `r`.
* **Task 2**: Fix the spelling `tyop` by placing cursor on `o` and typing `xp`.
```text
read the recipe for typo correction.
```

### Practice Zone 4B (Repetition B - Case Controls)
* **Task 1**: Lowercase `UPPER` using `guiw`.
* **Task 2**: Uppercase `lower` using `gUiw`.
```text
convert upper to LOWER cases.
```

### Practice Zone 4C (Repetition C - Changing & Joining)
* **Task 1**: Change `bad_config` to `good_config` using `ciw`.
* **Task 2**: Join the two lines below using `J`.
```javascript
const config = bad_config;
// merge me with the line below
```

---

## 5. Visual Mode & Text Objects

| Command | Selection Object |
|---|---|
| `v`/`V`/`Ctrl+v` | Character / Line / Block selection |
| `aw`/`iw` | Around / Inside word |
| `ab`/`ib` | Around / Inside parentheses `()` |
| `aB`/`iB` | Around / Inside curly braces `{}` | 
| `at`/`it` | Around / Inside HTML tags |

### Practice Zone 5A (Repetition A - Bracket Selections)
* **Task 1**: Place cursor inside parentheses, type `di(` to delete content.
* **Task 2**: Place cursor inside curly braces, type `ci{` to replace body.
```javascript
if (status === 'error') { pass; }
```

### Practice Zone 5B (Repetition B - HTML Tag Selections)
* **Task 1**: Position cursor inside `p` tag, type `cit` and change text to `New details`.
```html
<p class="info-text">New details</p>
```

### Practice Zone 5C (Repetition C - Block Selection)
* **Task 1**: Select the numbers vertically using `Ctrl+v`, type `r` and press `0` to zero them out.
```text
0-line
0-line
0-line
```

---

## 6. Visual Commands

| Command | Visual Command |
|---|---|
| `>`/`<` | Indent / Outdent selection |
| `y`/`d` | Yank / Delete selection |
| `~` | Swap selection case |
| `u`/`U` | Lowercase / Uppercase selection |

### Practice Zone 6A (Repetition A - Casing)
* **Task**: Select `loud text` with `v` and make it uppercase with `U`.
```text
this is a LOUD TEXT snippet.
```

### Practice Zone 6B (Repetition B - Indenting)
* **Task**: Select lines 2 and 3 using `V`, then indent them using `>`.
```javascript
function setup() {
  console.log("align me");
  console.log("align me too");
}
```

### Practice Zone 6C (Repetition C - Deletion)
* **Task**: Select `GARBAGE_CODE` using visual block mode `Ctrl+v` and delete it with `d`.
```text
item1 - 
item2 - 
```

---

## 7. Registers

| Command | Action |
|---|---|
| `:reg` | List registers |
| `"xy` / `"xp` | Copy / Paste to/from register x |
| `"+y` / `"+p` | Copy / Paste to/from clipboard |

### Practice Zone 7A (Repetition A - Clipboard)
* **Task**: Yank `ClipboardSecret` to system clipboard with `"+yiw` and paste it below.
```text
ClipboardSecret
Paste: ClipboardSecret 
```

### Practice Zone 7B (Repetition B - Named Registers)
* **Task**: Yank `SecretVal` into register `r` with `"ryiw`. Paste it on line 2 with `"rp`.
```text
SecretVal
Destination: SecretVal
```

### Practice Zone 7C (Repetition C - Special Registers)
* **Task**: View your active register list with `:registers`.
```text
Verify your clipboard content in register listing.
```

---

## 8. Marks and Positions

| Command | Action |
|---|---|
| `:marks` | List marks |
| `ma` | Set mark A |
| `` `a `` / `'a` | Jump to mark A exact / start of line |
| `Ctrl+o` / `Ctrl+i` | Go to older / newer jump history position |

### Practice Zone 8A (Repetition A - Setting local marks)
* **Task**: Place cursor on `MarkLocationA`, press `ma`. Navigate somewhere else, then type `` `a `` to return.
```text
MarkLocationA
```

### Practice Zone 8B (Repetition B - Jump List Navigation)
* **Task**: Search for `JumpTargetB` with `/JumpTargetB`. Press `Enter` to jump, then press `Ctrl+o` to return.
```text
JumpTargetB
[Cursor starts here]
```

### Practice Zone 8C (Repetition C - Mark list)
* **Task**: View your saved marks list using `:marks`.

---

## 9. Macros

| Command | Action |
|---|---|
| `qa` | Record macro a |
| `q` | Stop recording |
| `@a` | Play macro a |
| `@@` | Repeat last macro |

### Practice Zone 9A (Repetition A - Prefixing)
* **Task**: Record macro `q` to insert `done_` at line start, stop recording, then apply it on subsequent lines.
```text
done_item_a
done_item_b
done_item_c
```

### Practice Zone 9B (Repetition B - Appending)
* **Task**: Record macro `e` to append `;` at line end, stop recording, repeat on other lines.
```javascript
const a = 1;
const b = 2;
const c = 3;
```

### Practice Zone 9C (Repetition C - Multi-step macro)
* **Task**: Record macro `r` to capitalize the word under cursor, move down 1 line, repeat.
```text
APPLE
BANANA
cherry
```

---

## 10. Cut and Paste Operations

| Command | Action |
|---|---|
| `yy`/`dd` | Copy / Cut line |
| `yw`/`dw` | Copy / Cut word |
| `p`/`P` | Paste after / before cursor |
| `:g/pattern/d` | Delete lines matching pattern |
| `:g!/pattern/d` | Delete lines not matching pattern |

### Practice Zone 10A (Repetition A - Word Deletes)
* **Task**: Delete `extra_word` from this line using `dw`.
```text
Keep the main text and delete extra_word now.
```

### Practice Zone 10B (Repetition B - Global Deletion)
* **Task**: Delete all lines containing the word `TRASH` using `:g/TRASH/d`.
```text
Line 1: Keep me
Line 2: Keep me too
```

### Practice Zone 10C (Repetition C - Global Keep Deletion)
* **Task**: Delete all lines except those containing `KEEP` using `:v/KEEP/d`.
```text
KEEP line b
```

---

## 11. Indentation Controls

| Command | Action |
|---|---|
| `>>` / `<<` | Indent / Outdent line |
| `>%` | Indent block with brackets (cursor on bracket) |
| `gg=G` | Re-indent entire buffer |

### Practice Zone 11A (Repetition A - Inline Indenting)
* **Task**: Indent lines 2 and 3 using `>>`.
```python
def method():
    print("inside")
    print("inside too")
```

### Practice Zone 11B (Repetition B - Block Indenting)
* **Task**: Place cursor on `{` and type `>%` to indent the block.
```javascript
  if (debug) {
  console.log("indented block");
  }
```

### Practice Zone 11C (Repetition C - Auto Indenting)
* **Task**: Highlight the code below and press `=` to auto-indent it.
```python
for i in range(5):
print(i)
```

---

## 12. Multiple Files & Buffers

| Command | Action |
|---|---|
| `:e file` | Open file in buffer |
| `:bn` / `:bp` | Next / Previous buffer |
| `:bd` | Delete buffer |
| `:ls` | List buffers |
| `Ctrl+ws`/`Ctrl+wv` | Split Horizontally / Vertically |
| `Ctrl+wh`/`j`/`k`/`l` | Navigate splits |

### Practice Zone 12A (Repetition A - Splits Navigation)
* **Task**: Split window vertically using `Ctrl+wv`, jump to right split, close it with `:q`.
```text
Split practice pane
```

### Practice Zone 12B (Repetition B - Horizontal Splits)
* **Task**: Split window horizontally with `Ctrl+ws`, cycle windows with `Ctrl+ww`, equalize splits with `Ctrl+w=`.
```text
Horizontal practice pane
```

### Practice Zone 12C (Repetition C - Buffer Management)
* **Task**: List open files with `:ls`.

---

## 13. Tab Page Management

| Command | Action |
|---|---|
| `:tabnew` | Open new tab |
| `gt`/`gT` | Next / Prev tab |
| `:tabclose` | Close tab |
| `Ctrl+wT` | Move split window to its own tab |

### Practice Zone 13A (Repetition A - Creating & Closing tabs)
* **Task**: Open new tab with `:tabnew`, return to first tab with `gT`, close the new tab with `:tabclose`.
```text
Tabs test panel
```

### Practice Zone 13B (Repetition B - Splitting to tabs)
* **Task**: Split window vertically (`Ctrl+wv`), then move the split window into a tab using `Ctrl+wT`.
```text
Splitting to tabs practice panel
```

### Practice Zone 13C (Repetition C - Direct Index Jump)
* **Task**: Open 2 tabs, jump to tab 1 using `1gt`, jump to tab 2 using `2gt`.

---

## 14. Search and Replace

| Command | Action |
|---|---|
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `:%s/old/new/g` | Global replace |
| `:%s/old/new/gc` | Confirming global replace |
| `:noh` | Clear highlights |

### Practice Zone 14A (Repetition A - Inline Search/Replace)
* **Task**: Replace all `foo` with `bar` on this line: `:s/foo/bar/g`.
```text
foo value matches foo value.
```

### Practice Zone 14B (Repetition B - Global Substitutions)
* **Task**: Replace `FIXME_VAL` with `READY_VAL` across the practice code with confirm: `:%s/FIXME_VAL/READY_VAL/gc`.
```javascript
let status_a = READY_VAL;
let status_b = READY_VAL;
```

### Practice Zone 14C (Repetition C - Highlights)
* **Task**: Search for `highlight` with `/highlight`. Clear matching highlighting with `:noh`.
```text
clear this highlight marker
```

---

## 15. Search in Multiple Files (Vimgrep)

| Command | Action |
|---|---|
| `:vimgrep /pattern/ {file}` | Search project files |
| `:cn` / `:cp` | Next / Prev match |
| `:copen` / `:cclose` | Open / Close matches list |

### Practice Zone 15A (Repetition A - Quickfix)
* **Task**: Run search for `vimgrep` in this markdown file: `:vimgrep /vimgrep/ %`. Open matching results with `:copen`.
```text
Testing vimgrep search utility.
```

### Practice Zone 15B (Repetition B - Cycle Quickfix)
* **Task**: Jump to next result using `:cn`, return using `:cp`.

### Practice Zone 15C (Repetition C - Closing Panel)
* **Task**: Close quickfix matching panel using `:cclose`.

---

## 16. Code Folding & Diffing

| Command | Action |
|---|---|
| `zf` | Define manual fold |
| `zd` | Delete fold under cursor |
| `za` | Toggle fold under cursor |
| `zo`/`zc` | Open / Close fold |
| `zi` | Toggle folding functionality |
| `]c` / `[c` | Next / Prev diff change |

### Practice Zone 16A (Repetition A - Fold Toggle)
* **Task**: Visual select lines 2 to 4, press `zf` to fold them, then press `za` to toggle fold.
```python
def run_folding_test():
    print("line 1")
    print("line 2")
    print("line 3")
```

### Practice Zone 16B (Repetition B - Fold Deletion)
* **Task**: Fold the code block below using `zf`, then delete the fold structure using `zd`.
```javascript
const data = {
    a: 1,
    b: 2
};
```

### Practice Zone 16C (Repetition C - Folding Off)
* **Task**: Disable folding rendering globally on buffer using `zi`.

---

## 17. Exiting & Saving

| Command | Action |
|---|---|
| `:w` | Save file |
| `:wq` / `:x` | Save and Quit |
| `:q!` | Force Quit without save |

### Practice Zone 17A (Repetition A - Write file)
* **Task**: Save current document changes using `:w`.

### Practice Zone 17B (Repetition B - Force Quit)
* **Task**: Practice closing editor without saving (useful to discard edits): `:q!`.

### Practice Zone 17C (Repetition C - Save & Quit)
* **Task**: Close current window saving changes: `:wq`.

