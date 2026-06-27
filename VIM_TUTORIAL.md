# Comprehensive Vim & Neovim Tutorial (LazyVim Edition)

Welcome to your personalized Neovim tutorial! Since you are using **LazyVim**, this guide combines classic Vim mastery with the modern enhancements provided by your configuration.

---

## Table of Contents
1. [The Zen of Modes](#1-the-zen-of-modes)
2. [Basic Movement (Normal Mode)](#2-basic-movement-normal-mode)
3. [Editing Text (Insert & Normal)](#3-editing-text-insert--normal)
4. [The Power of Visual Mode](#4-the-power-of-visual-mode)
5. [Motions, Operators, and Text Objects](#5-motions-operators-and-text-objects)
6. [Registers, Macros, and Marks](#6-registers-macros-and-marks)
7. [Search and Replace](#7-search-and-replace)
8. [LazyVim Keybindings & Navigation](#8-lazyvim-keybindings--navigation)
9. [LSP & Coding Intelligence](#9-lsp--coding-intelligence)
10. [Configuration & Customization](#10-configuration--customization)

---

## 1. The Zen of Modes
Vim is modal. Unlike standard editors, you don't stay in "Typing Mode" all the time.

- **Normal Mode (`Esc`)**: For navigation and manipulation. This is where you should spend 90% of your time.
- **Insert Mode (`i`)**: For typing text.
- **Visual Mode (`v`)**: For selecting blocks of text.
- **Command Mode (`:`)**: For executing editor-level commands.

---

## 2. Basic Movement (Normal Mode)
Stop using the arrow keys! Keep your hands on the home row.

- `h` `j` `k` `l`: Left, Down, Up, Right.
- `w` / `b`: Move forward/backward by **word**.
- `e`: Move to the **end** of a word.
- `0` / `$`: Move to the start/end of a line.
- `gg` / `G`: Go to the top/bottom of the file.
- `Ctrl + u` / `Ctrl + d`: Page Up / Page Down.

---

## 3. Editing Text (Insert & Normal)
### Entering Insert Mode
- `i`: Insert **before** cursor.
- `a`: Append **after** cursor.
- `I` / `A`: Insert at start/end of line.
- `o` / `O`: Open new line **below/above**.

### Quick Deletions (Normal Mode)
- `x`: Delete character under cursor.
- `dw`: Delete word.
- `dd`: Delete entire line.
- `diw`: Delete **inside** word (keeps spaces).
- `ciw`: **Change** inside word (deletes and enters Insert mode).

---

## 4. The Power of Visual Mode
- `v`: Character-wise visual mode.
- `V`: Line-wise visual mode (selects whole lines).
- `Ctrl + v`: Block-wise visual mode (great for multi-line editing).
  - *Tip: Select a column, press `I`, type something, then `Esc` to apply to all lines.*

---

## 5. Motions, Operators, and Text Objects
Vim is a language: **Verb + Noun**.

- **Operators (Verbs)**: `d` (delete), `c` (change), `y` (yank/copy), `v` (select).
- **Motions (Nouns)**: `w` (word), `s` (sentence), `p` (paragraph).
- **Text Objects**: `i` (inside) or `a` (around).

**Examples:**
- `di(`: Delete everything inside parentheses.
- `ca"`: Change everything around double quotes (including quotes).
- `yit`: Yank inside an HTML tag.


---

## 6. Registers, Macros, and Marks
### Registers (Clipboard)
- `y`: Yank.
- `p`: Paste.
- `"ay`: Yank into register `a`.
- `"ap`: Paste from register `a`.
- `"+y`: Yank to system clipboard (requires provider).

### Macros (Automation)
- `qa`: Start recording in register `a`.
- (Perform actions)
- `q`: Stop recording.
- `@a`: Play back macro `a`.

### Marks (Teleportation)
- `ma`: Set mark `a`.
- `'a`: Jump to mark `a`.

---

## 7. Search and Replace
- `/pattern`: Search forward.
- `?pattern`: Search backward.
- `n` / `N`: Next/Previous match.
- `:%s/old/new/g`: Replace all occurrences of `old` with `new` in the file.
- `:%s/old/new/gc`: Replace with confirmation.

---

## 8. LazyVim Keybindings & Navigation
LazyVim uses `<Space>` as the **Leader** key.

### File & Buffer Management
- `<Leader>e`: Toggle **Neo-tree** (File explorer).
- `<Leader>ff`: **Find Files** (Telescope).
- `<Leader>fg`: **Live Grep** (Search text in all files).
- `<Leader>bb`: Switch buffers.
- `<Leader>bd`: Delete (close) current buffer.

### UI & Layout
- `<Leader>w`: Window management (split, move).
- `<Leader>-`: Horizontal split.
- `<Leader>|`: Vertical split.

### Git
- `<Leader>gg`: Open **LazyGit**.
- `<Leader>gb`: Git blame.

---

## 9. LSP & Coding Intelligence
Your Neovim is a full IDE thanks to LSP (Language Server Protocol).

- `K`: Hover (show documentation/type info).
- `gd`: Go to Definition.
- `gr`: Go to References (Telescope).
- `<Leader>ca`: Code Action (Quick fixes).
- `<Leader>cr`: Rename symbol.
- `[d` / `]d`: Previous/Next diagnostic (error/warning).

---

## 10. Configuration & Customization
Your config is located in `~/.config/nvim/`.

- **Options**: `lua/config/options.lua`
- **Keymaps**: `lua/config/keymaps.lua`
- **Plugins**: `lua/plugins/`

To add a new plugin, create a `.lua` file in `lua/plugins/` and return a table:
```lua
return {
  "username/plugin-name",
  opts = { ... }
}
```

---

## 11. Advanced Manipulation & Commands
### The Global Command (`:g`)
Power users use `:g` to act on lines that match a pattern.
- `:g/pattern/d`: Delete all lines matching `pattern`.
- `:g!/pattern/d`: Delete all lines **NOT** matching `pattern`.
- `:g/pattern/norm! I//`: Comment out all lines matching `pattern`.

### The Normal Command (`:norm`)
Run a Normal mode command on a range of lines.
- `:%norm i//`: Insert `//` at the start of every line in the file.

### Window & Tab Management
- `Ctrl + w + w`: Cycle between windows.
- `Ctrl + w + h/j/k/l`: Move to window in specific direction.
- `Ctrl + w + q`: Close current window.
- `:tabnew`: Open new tab.
- `gt` / `gT`: Next/Previous tab.

---

## 12. Tips for Speed
1. **Use Relative Numbers**: (`:set relativenumber`) Allows you to see how many lines away a target is (e.g., `12j` to jump down 12 lines).
2. **Don't Repeat Yourself**: Use the `.` (dot) command to repeat the last change.
3. **Surround**: If you have `vim-surround` (included in LazyVim), use `ysiw"` to surround a word with quotes.

---

*Happy Vimming! Type `:Tutor` in Neovim for an interactive session.*
