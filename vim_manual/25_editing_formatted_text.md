# Chapter 25: Editing formatted text — Practice Worksheet

## Introduction
Text hardly ever comes in one sentence per line. This chapter is about breaking sentences to make them fit on a page and other formatting. Vim also has useful features for editing single-line paragraphs and tables, aligning text, and dealing with indentations.

## Quick Reference
- `:set textwidth=30` - Auto-insert line breaks at 30 characters
- `gqap` - Format current paragraph
- `gggqG` - Format the whole file
- `:{range}center [width]` - Center text
- `:{range}right [width]` - Right-align text
- `:{range}left [margin]` - Left-align text with an optional margin
- `>>` - Increase indent
- `:set shiftwidth=4` - Set indent size
- `:set softtabstop=4` - Make `<Tab>` insert 4 spaces worth of indent
- `:retab 8` - Change tabstops to 8 and adjust spaces
- `zh`, `zl` - Scroll horizontally right and left
- `g0`, `g^`, `gm`, `g$` - Move along visible characters when wrap is off
- `gj`, `gk` - Move screen lines instead of real lines
- `:set virtualedit=all` - Allow cursor in virtual space
- `gr`, `gR` - Virtual replace character or enter virtual replace mode

## Exercises

### 1. Setting Auto-Break for Text Width
**Concept:** Vim can automatically insert line breaks when lines exceed a specified width using the `textwidth` option.
**Task:** Set Vim to automatically break lines when they exceed 30 characters.
**Solution:**
```vim
:set textwidth=30<CR>
```

### 2. Formatting a Paragraph with Visual Mode
**Concept:** The `gq` operator formats selected text.
**Task:** Using visual mode, select the current line and the next 4 lines, then format them.
**Solution:**
```vim
v4jgq
```

### 3. Formatting a Paragraph with a Motion
**Concept:** `gq` can be combined with motions. `}` moves to the end of a paragraph.
**Task:** Format text from the cursor to the end of the current paragraph.
**Solution:**
```vim
gq}
```

### 4. Formatting an Entire Paragraph
**Concept:** The `ap` (a-paragraph) text object formats the entire current paragraph regardless of cursor position within it.
**Task:** Format the current paragraph.
**Solution:**
```vim
gqap
```

### 5. Formatting the Entire File
**Concept:** You can format the entire file from top to bottom by combining `gg` and `gqG`.
**Task:** Format the entire file.
**Solution:**
```vim
gggqG
```

### 6. Centering a Range of Lines
**Concept:** The `:center` command centers lines.
**Task:** Center lines 1 through 5.
**Solution:**
```vim
:1,5center<CR>
```

### 7. Centering with a Specific Width
**Concept:** `:center` accepts a width argument if you don't want to use the default `textwidth`.
**Task:** Center lines 1 through 5 using a width of 40 characters.
**Solution:**
```vim
:1,5center 40<CR>
```

### 8. Right-Aligning Text
**Concept:** The `:right` command right-justifies text to a specific column width.
**Task:** Right-align lines 1 through 5 to 37 columns.
**Solution:**
```vim
:1,5right 37<CR>
```

### 9. Left-Aligning with a Margin
**Concept:** The `:left` command aligns text to the left but takes a margin argument.
**Task:** Left-align line 1 with a margin (indent) of 5 spaces.
**Solution:**
```vim
:1left 5<CR>
```

### 10. Left-Aligning to Zero Margin
**Concept:** Calling `:left` without arguments aligns text flush with the left screen edge.
**Task:** Flush lines 2 through 5 against the left margin.
**Solution:**
```vim
:2,5left<CR>
```

### 11. Loading the Justify Macro
**Concept:** Vim doesn't justify text by default, but provides a macro script to do it.
**Task:** Load the `justify.vim` macro.
**Solution:**
```vim
:runtime macros/justify.vim<CR>
```

### 12. Justifying Text Using the Macro
**Concept:** The `justify.vim` macro maps `_j` to justify highlighted text.
**Task:** Visually highlight the current paragraph and justify it.
**Solution:**
```vim
vip_j
```

### 13. Filtering Text Through an External Program
**Concept:** You can format text using an external program like `fmt`.
**Task:** Format the entire file through the `fmt` command.
**Solution:**
```vim
:%!fmt<CR>
```

### 14. Enabling Autoindent
**Concept:** `autoindent` automatically applies the indent of the previous line to a new line.
**Task:** Turn on auto-indentation.
**Solution:**
```vim
:set autoindent<CR>
```

### 15. Increasing Indent
**Concept:** The `>>` operator increases indent for the current line.
**Task:** Increase the indent of the current line.
**Solution:**
```vim
>>
```

### 16. Increasing Indent for Multiple Lines
**Concept:** A count before `>>` applies the indent to multiple lines.
**Task:** Increase the indent of the current line and the next 3 lines (4 lines total).
**Solution:**
```vim
4>>
```

### 17. Setting Indent Size
**Concept:** The `shiftwidth` option controls how many spaces `>>` and `<<` insert or remove.
**Task:** Set the shift width to 4 spaces.
**Solution:**
```vim
:set shiftwidth=4<CR>
```

### 18. Emulating Tab Width with Spaces
**Concept:** `softtabstop` makes the `<Tab>` key behave as if tabs are a specific size by mixing spaces and real tabs.
**Task:** Make the `<Tab>` key insert 4 spaces worth of indent.
**Solution:**
```vim
:set softtabstop=4<CR>
```

### 19. Using Only Spaces for Tabs
**Concept:** `expandtab` prevents Vim from inserting actual Tab characters when you press `<Tab>`.
**Task:** Configure Vim to use spaces instead of tab characters.
**Solution:**
```vim
:set expandtab<CR>
```

### 20. Temporarily Changing Tab Display Size
**Concept:** Changing `tabstop` alters how existing tab characters look without changing the file.
**Task:** Change the tabstop display size to 3.
**Solution:**
```vim
:set tabstop=3<CR>
```

### 21. Standardizing Tabs with Retab
**Concept:** The `:retab` command converts tabs and spaces to match a new tabstop value cleanly.
**Task:** Retab the file to a standard 8-character tab size.
**Solution:**
```vim
:retab 8<CR>
```

### 22. Displaying Horizontal Scrollbar (GUI)
**Concept:** In GVim, you can add a bottom scrollbar.
**Task:** Add a horizontal scrollbar to the GUI options.
**Solution:**
```vim
:set guioptions+=b<CR>
```

### 23. Scrolling Horizontally
**Concept:** `zh` and `zl` scroll the screen horizontally without moving the cursor's logical position in the file.
**Task:** Scroll the text four characters to the right.
**Solution:**
```vim
4zh
```

### 24. Scrolling Half a Window Right
**Concept:** `zH` scrolls by half a screen width.
**Task:** Scroll half a window width to the right.
**Solution:**
```vim
zH
```

### 25. Moving to First Visible Character (No Wrap)
**Concept:** When `wrap` is off, `g0` goes to the first character visible on the current screen line.
**Task:** Move the cursor to the first visible character on the line.
**Solution:**
```vim
g0
```

### 26. Moving to Last Visible Character (No Wrap)
**Concept:** `g$` moves the cursor to the rightmost visible character on the screen line.
**Task:** Move the cursor to the last visible character on the line.
**Solution:**
```vim
g$
```

### 27. Moving to the Middle of the Visible Line
**Concept:** `gm` moves the cursor to the horizontal middle of the visible portion of the line.
**Task:** Move the cursor to the middle of the line on the screen.
**Solution:**
```vim
gm
```

### 28. Enabling Linebreak at Words
**Concept:** `linebreak` wraps long lines at word boundaries visually, without altering the file's text.
**Task:** Enable visual line breaks at appropriate word boundaries.
**Solution:**
```vim
:set linebreak<CR>
```

### 29. Moving by Screen Lines (Down)
**Concept:** On wrapped lines, `j` jumps to the next physical line. `gj` jumps down one visual screen line.
**Task:** Move the cursor down one visible screen line.
**Solution:**
```vim
gj
```

### 30. Moving by Screen Lines (Up)
**Concept:** `gk` moves up one visual screen line instead of physical line.
**Task:** Move the cursor up one visible screen line.
**Solution:**
```vim
gk
```

### 31. Turning Paragraphs into Single Lines
**Concept:** You can use a global command combined with `join` to turn empty-line-separated paragraphs into single continuous lines.
**Task:** Join all non-empty lines in paragraphs into single lines.
**Solution:**
```vim
:g/./,/^$/join<CR>
```

### 32. Enabling Virtual Edit
**Concept:** `virtualedit=all` lets you move the cursor into spaces where no text or whitespace characters exist, which is useful for tables.
**Task:** Enable virtual editing everywhere.
**Solution:**
```vim
:set virtualedit=all<CR>
```

### 33. Disabling Virtual Edit
**Concept:** Returning to standard behavior by clearing `virtualedit`.
**Task:** Turn off virtual editing.
**Solution:**
```vim
:set virtualedit=<CR>
```

### 34. Virtual Replace Character
**Concept:** `gr` replaces a character but preserves the exact screen space (replacing a tab with a letter adds necessary spaces).
**Task:** Use virtual replace on a character with 'x'.
**Solution:**
```vim
grx
```

### 35. Entering Virtual Replace Mode
**Concept:** `gR` enters Virtual Replace Mode, allowing you to overwrite text while maintaining the layout of tables and tabs perfectly.
**Task:** Enter Virtual Replace Mode.
**Solution:**
```vim
gR
```
