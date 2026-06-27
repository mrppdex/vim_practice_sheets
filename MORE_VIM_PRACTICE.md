# Neovim Practice: 50 Blocks of 10 Exercises

Welcome to the advanced Neovim & LazyVim workout file! This document is structured into **50 blocks**, each containing **10 progressive exercises** targeting a different aspect of Neovim editing, with increasing difficulty from 1 (Very Easy) to 10 (Very Hard).

Each block has been randomized and structured uniquely using different programming contexts, target key bindings, and task objectives to build comprehensive muscle memory.

## How to Practice
1. Open this file in Neovim: `nvim MORE_VIM_PRACTICE.md`
2. Set relative numbering: `:set relativenumber`
3. Locate a practice block, perform the keystrokes, and verify the outcome.
4. Press `u` to undo if you make a mistake.

---

# Block 1: Exercise Set 1

## Block 1.1: Line Navigation (Diff: 1/10)
* **Goal**: Use `w` to jump forward word by word to the word 'cherry'.
* **Keystrokes**: `w`
* **Practice Block**:
```text
start_here -> skip_words -> jump_to_cherry -> end_line.
```

## Block 1.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Find the word 'delete_me_' and delete it using `dw`.
* **Keystrokes**: `fde, dw`
* **Practice Block**:
```text
const bad_value_1 = 'delete_me_redundant_word_keep_this';
```
* **Expected Outcome**: `const bad_value_1 = 'redundant_word_keep_this';`

## Block 1.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Insert double slashes `// ` at the start of the line using `I`.
* **Keystrokes**: `I// `
* **Practice Block**:
```text
this_line_1_needs_comment
```
* **Expected Outcome**:
```text
// this_line_1_needs_comment
```

## Block 1.4: Text Objects (Diff: 4/10)
* **Goal**: Delete all arguments inside the parentheses using `di(`.
* **Keystrokes**: `di(`
* **Practice Block**:
```text
run_processor_1(old_data, config_opts);
```
* **Expected Outcome**: `run_processor_1();`

## Block 1.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the block, press `$`, and append ` = true` to all lines using `A`.
* **Keystrokes**: `Ctrl+v, select down, $, A = true`
* **Practice Block**:
```text
config_a_1
config_b_1
config_c_1
```
* **Expected Outcome**:
```text
config_a_1 = true
config_b_1 = true
config_c_1 = true
```

## Block 1.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Swap the variables on the left and right of the '=' sign using capture groups.
* **Keystrokes**: `:s/\(\w\+\) = \(\w\+\)/\2 = \1/`
* **Practice Block**:
```text
left_1 = right_1
```
* **Expected Outcome**: `right_1 = left_1`

## Block 1.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a vertical window split.
* **Keystrokes**: `<Space> |`
* **Practice Block**:
```text
Split set 1: Vertical Split practice.
```

## Block 1.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Mark line 1 with `ma`, move cursor down to line 3, and jump back to mark `a` using `'a`.
* **Keystrokes**: `ma, edit line 1, 'a`
* **Practice Block**:
```text
const key_1 = 'secret';
// Edit below here

// paste target
```
* **Expected Outcome**:
```text
const key_1 = 'secret';
// Edit below here

// paste target
```

## Block 1.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover over the library name and display all its references project-wide using `gr` (LSP).
* **Keystrokes**: `gr`
* **Practice Block**:
```text
import sys
# References for library_1
```

## Block 1.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Prepend 'prefix_' to all lines in this file using `:%norm`.
* **Keystrokes**: `:%norm Iprefix_`
* **Practice Block**:
```text
raw_data_a_1
raw_data_b_1
raw_data_c_1
```
* **Expected Outcome**:
```text
prefix_raw_data_a_1
prefix_raw_data_b_1
prefix_raw_data_c_1
```

---

# Block 2: Exercise Set 2

## Block 2.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump instantly to the end of this configuration line using `$`.
* **Keystrokes**: `$`
* **Practice Block**:
```text
// Config path: /etc/systemd/system/service_2.service
```

## Block 2.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete the extra 's' in 'containss' using `x`.
* **Keystrokes**: `fss, x`
* **Practice Block**:
```text
# This comment contains a spelling mistake_2.
```
* **Expected Outcome**: `# This comment contains a spelling mistake_2.`

## Block 2.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Open a new line below using `o` and insert 'SubHeader_2'.
* **Keystrokes**: `oSubHeader_2`
* **Practice Block**:
```text
Header_2
SubHeader_2
```
* **Expected Outcome**:
```text
Header_2
SubHeader_2
```

## Block 2.4: Text Objects (Diff: 4/10)
* **Goal**: Change the inner content of the HTML tag using `cit` to 'New Content'.
* **Keystrokes**: `citNew Content`
* **Practice Block**:
```text
<div id='tag_2'>New Content</div>
```
* **Expected Outcome**: `<div id='tag_2'>New Content</div>`

## Block 2.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Use visual block mode to select the leading hash signs and delete them.
* **Keystrokes**: `Ctrl+v, select down, l, d`
* **Practice Block**:
```text
header_1_2
header_2_2
header_3_2
```
* **Expected Outcome**:
```text
 header_1_2
 header_2_2
 header_3_2
```

## Block 2.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute 'debug_flag_2' (ignoring case) with 'active_flag' on the line.
* **Keystrokes**: `:s/debug_flag_2/active_flag/i`
* **Practice Block**:
```text
active_flag = DEBUG_FLAG_2;
```
* **Expected Outcome**: `active_flag = DEBUG_FLAG_2;`

## Block 2.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Resize split panes to equal size.
* **Keystrokes**: `Ctrl+w =`
* **Practice Block**:
```text
Split set 2: Equalize layouts.
```

## Block 2.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Yank this word directly into register `r` using `"ryiw`.
* **Keystrokes**: `"ryiw`
* **Practice Block**:
```text
yoken_value_2
```
* **Expected Outcome**:
```text
token_value_2
```

## Block 2.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Jump to the previous diagnostic warning or error in the file using `[d` (LSP).
* **Keystrokes**: `[d`
* **Practice Block**:
```text
def run_job_2():
    raise ValueError('error_2')
```

## Block 2.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines except those containing `KEEP_THIS_2` using `:v/pattern/d`.
* **Keystrokes**: `:v/KEEP_THIS_2/d`
* **Practice Block**:
```text
KEEP_THIS_2
```
* **Expected Outcome**:
```text
KEEP_THIS_2
```

---

# Block 3: Exercise Set 3

## Block 3.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump past the leading whitespace to the first character of code using `^`.
* **Keystrokes**: `^`
* **Practice Block**:
```text
            local local_config_3 = {}
```

## Block 3.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete from the comment start to the end of the line using `D`.
* **Keystrokes**: `f-, D`
* **Practice Block**:
```text
local debug_3 = true 
```
* **Expected Outcome**: `local debug_3 = true `

## Block 3.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Join these two lines into one using `J`.
* **Keystrokes**: `J`
* **Practice Block**:
```text
Joined_string_a_3 Joined_string_b_3
```
* **Expected Outcome**:
```text
Joined_string_a_3 Joined_string_b_3
```

## Block 3.4: Text Objects (Diff: 4/10)
* **Goal**: Delete the code inside the curly braces using `di{`.
* **Keystrokes**: `di{`
* **Practice Block**:
```text
if (err) {  }
```
* **Expected Outcome**: `if (err) {}`

## Block 3.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select all lines using Visual Line mode `V` and indent them once using `>`.
* **Keystrokes**: `V, select down, >`
* **Practice Block**:
```text
  code_block_a_3
    code_block_b_3
    code_block_c_3
```
* **Expected Outcome**:
```text
  code_block_a_3
    code_block_b_3
    code_block_c_3
```

## Block 3.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Replace the prefix 'prefix_3' starting at the word boundary with 'postfix_3'.
* **Keystrokes**: `:s/\<prefix_3/postfix_3/g`
* **Practice Block**:
```text
postfix_3_var = postfix_3_data;
```
* **Expected Outcome**: `postfix_3_var = postfix_3_data;`

## Block 3.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Practice jumping focus between active splits.
* **Keystrokes**: `Ctrl+w h/j/k/l`
* **Practice Block**:
```text
Split set 3: Navigate windows.
```

## Block 3.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Paste the previously yanked text from register `r` at the cursor position.
* **Keystrokes**: `"rp`
* **Practice Block**:
```text
element_3
```
* **Expected Outcome**:
```text
element_3
```

## Block 3.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover on the module name and jump to its definition file using `gd` (LSP).
* **Keystrokes**: `gd`
* **Practice Block**:
```text
local loader_3 = require('module')
```

## Block 3.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Sort the lines alphabetically using the `:sort` command.
* **Keystrokes**: `:sort`
* **Practice Block**:
```text
Apple_3
Banana_3
Cherry_3
```
* **Expected Outcome**:
```text
Apple_3
Banana_3
Cherry_3
```

---

# Block 4: Exercise Set 4

## Block 4.1: Line Navigation (Diff: 1/10)
* **Goal**: Place the cursor on the opening bracket '{' and press `%` to jump to '}'.
* **Keystrokes**: `%`
* **Practice Block**:
```text
app_initializer_4{param_a, param_b, param_c}
```

## Block 4.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Use character replacement `r` to fix the typo 'xyz' by replacing 'z' with 'x'.
* **Keystrokes**: `Fz, rx`
* **Practice Block**:
```text
let query_4 = 'SELECT * FROM table_name_typo_xyx';
```
* **Expected Outcome**: `let query_4 = 'SELECT * FROM table_name_typo_xyx';`

## Block 4.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Append a semicolon at the end of the line using `A`.
* **Keystrokes**: `A;`
* **Practice Block**:
```text
const val_4 = 20;
```
* **Expected Outcome**:
```text
const val_4 = 20;
```

## Block 4.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside single quotes inside brackets using `ci'` to 'value'.
* **Keystrokes**: `f', ci'value`
* **Practice Block**:
```text
let list_4 = [1, 2, 'value', 4];
```
* **Expected Outcome**: `let list_4 = [1, 2, 'value', 4];`

## Block 4.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the first character of all three lines using `Ctrl+v`, insert `// ` at the beginning.
* **Keystrokes**: `Ctrl+v, select down, I// `
* **Practice Block**:
```text
// line1_4
// line2_4
// line3_4
```
* **Expected Outcome**:
```text
// line1_4
// line2_4
// line3_4
```

## Block 4.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute all occurrences of 'temp' with 'active' on this line.
* **Keystrokes**: `:s/temp/active/g`
* **Practice Block**:
```text
val_4_active = val_4_active * val_4_active;
```
* **Expected Outcome**: `val_4_active = val_4_active * val_4_active;`

## Block 4.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a horizontal window split.
* **Keystrokes**: `<Space> -`
* **Practice Block**:
```text
Split set 4: Horizontal Split practice.
```

## Block 4.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Record a macro 'q' on line 1 to wrap it in single quotes, then repeat it on line 2.
* **Keystrokes**: `qq, I'<Esc>, A'<Esc>, q, down, @q`
* **Practice Block**:
```text
'item_a_4'
'item_b_4'
item_c_4
```
* **Expected Outcome**:
```text
'item_a_4'
'item_b_4'
item_c_4
```

## Block 4.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Position cursor on `EventHandler_4` and rename it using `<Space> cr` (LSP).
* **Keystrokes**: `<Space> cr`
* **Practice Block**:
```text
class EventHandler_4:
    def register_4(self):
        pass
```

## Block 4.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines containing `# COMMENT_4` globally using `:g/pattern/d`.
* **Keystrokes**: `:g/COMMENT_4/d`
* **Practice Block**:
```text
line1
# COMMENT_4
line2
# COMMENT_4
line3
```
* **Expected Outcome**:
```text
line1
line2
line3
```

---

# Block 5: Exercise Set 5

## Block 5.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump directly to the first occurrence of the letter 'j' using `f`.
* **Keystrokes**: `fj`
* **Practice Block**:
```text
// In this sql file, locate the character 'j' -> match_j_5.
```

## Block 5.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Find the word 'delete_me_' and delete it using `dw`.
* **Keystrokes**: `fde, dw`
* **Practice Block**:
```text
const bad_value_5 = 'delete_me_redundant_word_keep_this';
```
* **Expected Outcome**: `const bad_value_5 = 'redundant_word_keep_this';`

## Block 5.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Insert double slashes `// ` at the start of the line using `I`.
* **Keystrokes**: `I// `
* **Practice Block**:
```text
this_line_5_needs_comment
```
* **Expected Outcome**:
```text
// this_line_5_needs_comment
```

## Block 5.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside the single quotes using `ci'` to '/usr/share/new_bin'.
* **Keystrokes**: `ci'/usr/share/new_bin`
* **Practice Block**:
```text
local path_5 = '/usr/local/old_bin';
```
* **Expected Outcome**: `local path_5 = '/usr/share/new_bin';`

## Block 5.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the block, press `$`, and append ` = true` to all lines using `A`.
* **Keystrokes**: `Ctrl+v, select down, $, A = true`
* **Practice Block**:
```text
config_a_5
config_b_5
config_c_5
```
* **Expected Outcome**:
```text
config_a_5 = true
config_b_5 = true
config_c_5 = true
```

## Block 5.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Swap the variables on the left and right of the '=' sign using capture groups.
* **Keystrokes**: `:s/\(\w\+\) = \(\w\+\)/\2 = \1/`
* **Practice Block**:
```text
left_5 = right_5
```
* **Expected Outcome**: `right_5 = left_5`

## Block 5.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a vertical window split.
* **Keystrokes**: `<Space> |`
* **Practice Block**:
```text
Split set 5: Vertical Split practice.
```

## Block 5.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Mark line 1 with `ma`, move cursor down to line 3, and jump back to mark `a` using `'a`.
* **Keystrokes**: `ma, edit line 1, 'a`
* **Practice Block**:
```text
const key_5 = 'secret';
// Edit below here

// paste target
```
* **Expected Outcome**:
```text
const key_5 = 'secret';
// Edit below here

// paste target
```

## Block 5.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover over the library name and display all its references project-wide using `gr` (LSP).
* **Keystrokes**: `gr`
* **Practice Block**:
```text
import sys
# References for library_5
```

## Block 5.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Prepend 'prefix_' to all lines in this file using `:%norm`.
* **Keystrokes**: `:%norm Iprefix_`
* **Practice Block**:
```text
prefix_raw_data_a_5
prefix_raw_data_b_5
prefix_raw_data_c_5
```
* **Expected Outcome**:
```text
prefix_raw_data_a_5
prefix_raw_data_b_5
prefix_raw_data_c_5
```

---

# Block 6: Exercise Set 6

## Block 6.1: Line Navigation (Diff: 1/10)
* **Goal**: Use `w` to jump forward word by word to the word 'mango'.
* **Keystrokes**: `w`
* **Practice Block**:
```text
start_here -> skip_words -> jump_to_mango -> end_line.
```

## Block 6.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete the extra 's' in 'containss' using `x`.
* **Keystrokes**: `fss, x`
* **Practice Block**:
```text
# This comment containss a spelling mistake_6.
```
* **Expected Outcome**: `# This comment contains a spelling mistake_6.`

## Block 6.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Open a new line below using `o` and insert 'SubHeader_6'.
* **Keystrokes**: `oSubHeader_6`
* **Practice Block**:
```text
Header_6
```
* **Expected Outcome**:
```text
Header_6
SubHeader_6
```

## Block 6.4: Text Objects (Diff: 4/10)
* **Goal**: Delete all arguments inside the parentheses using `di(`.
* **Keystrokes**: `di(`
* **Practice Block**:
```text
run_processor_6();
```
* **Expected Outcome**: `run_processor_6();`

## Block 6.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Use visual block mode to select the leading hash signs and delete them.
* **Keystrokes**: `Ctrl+v, select down, l, d`
* **Practice Block**:
```text
## header_1_6
## header_2_6
## header_3_6
```
* **Expected Outcome**:
```text
## header_1_6
## header_2_6
## header_3_6
```

## Block 6.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute 'debug_flag_6' (ignoring case) with 'active_flag' on the line.
* **Keystrokes**: `:s/debug_flag_6/active_flag/i`
* **Practice Block**:
```text
debug_flag_6 = DEBUG_FLAG_6;
```
* **Expected Outcome**: `active_flag = DEBUG_FLAG_6;`

## Block 6.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Resize split panes to equal size.
* **Keystrokes**: `Ctrl+w =`
* **Practice Block**:
```text
Split set 6: Equalize layouts.
```

## Block 6.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Yank this word directly into register `r` using `"ryiw`.
* **Keystrokes**: `"ryiw`
* **Practice Block**:
```text
token_value_6
```
* **Expected Outcome**:
```text
token_value_6
```

## Block 6.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Jump to the previous diagnostic warning or error in the file using `[d` (LSP).
* **Keystrokes**: `[d`
* **Practice Block**:
```text
def run_job_6():
    raise ValueError('error_6')
```

## Block 6.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines except those containing `KEEP_THIS_6` using `:v/pattern/d`.
* **Keystrokes**: `:v/KEEP_THIS_6/d`
* **Practice Block**:
```text
KEEP_THIS_6
```
* **Expected Outcome**:
```text
KEEP_THIS_6
```

---

# Block 7: Exercise Set 7

## Block 7.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump instantly to the end of this configuration line using `$`.
* **Keystrokes**: `$`
* **Practice Block**:
```text
// Config path: /etc/systemd/system/service_7.service
```

## Block 7.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete from the comment start to the end of the line using `D`.
* **Keystrokes**: `f-, D`
* **Practice Block**:
```text
local debug_7 = true
```
* **Expected Outcome**: `local debug_7 = true `

## Block 7.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Join these two lines into one using `J`.
* **Keystrokes**: `J`
* **Practice Block**:
```text
Joined_string_a_7 Joined_string_b_7
```
* **Expected Outcome**:
```text
Joined_string_a_7 Joined_string_b_7
```

## Block 7.4: Text Objects (Diff: 4/10)
* **Goal**: Change the inner content of the HTML tag using `cit` to 'New Content'.
* **Keystrokes**: `citNew Content`
* **Practice Block**:
```text
<div id='tag_7'>New Content</div>
```
* **Expected Outcome**: `<div id='tag_7'>New Content</div>`

## Block 7.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select all lines using Visual Line mode `V` and indent them once using `>`.
* **Keystrokes**: `V, select down, >`
* **Practice Block**:
```text
  code_block_a_7
    code_block_b_7
    code_block_c_7
```
* **Expected Outcome**:
```text
  code_block_a_7
    code_block_b_7
    code_block_c_7
```

## Block 7.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Replace the prefix 'prefix_7' starting at the word boundary with 'postfix_7'.
* **Keystrokes**: `:s/\<prefix_7/postfix_7/g`
* **Practice Block**:
```text
postfix_7_var = postfix_7_data;
```
* **Expected Outcome**: `postfix_7_var = postfix_7_data;`

## Block 7.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Practice jumping focus between active splits.
* **Keystrokes**: `Ctrl+w h/j/k/l`
* **Practice Block**:
```text
Split set 7: Navigate windows.
```

## Block 7.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Paste the previously yanked text from register `r` at the cursor position.
* **Keystrokes**: `"rp`
* **Practice Block**:
```text
element_7
```
* **Expected Outcome**:
```text
element_7
element_7
```

## Block 7.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover on the module name and jump to its definition file using `gd` (LSP).
* **Keystrokes**: `gd`
* **Practice Block**:
```text
local loader_7 = require('module':)
```

## Block 7.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Sort the lines alphabetically using the `:sort` command.
* **Keystrokes**: `:sort`
* **Practice Block**:
```text
Banana_7
Apple_7
Cherry_7
```
* **Expected Outcome**:
```text
Apple_7
Banana_7
Cherry_7
```

---

# Block 8: Exercise Set 8

## Block 8.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump past the leading whitespace to the first character of code using `^`.
* **Keystrokes**: `^`
* **Practice Block**:
```text
            local local_config_8 = {}
```

## Block 8.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Use character replacement `r` to fix the typo 'xyz' by replacing 'z' with 'x'.
* **Keystrokes**: `Fz, rx`
* **Practice Block**:
```text
let query_8 = 'SELECT * FROM table_name_typo_xyz';
```
* **Expected Outcome**: `let query_8 = 'SELECT * FROM table_name_typo_xyx';`

## Block 8.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Append a semicolon at the end of the line using `A`.
* **Keystrokes**: `A;`
* **Practice Block**:
```text
const val_8 = 40
```
* **Expected Outcome**:
```text
const val_8 = 40;
```

## Block 8.4: Text Objects (Diff: 4/10)
* **Goal**: Delete the code inside the curly braces using `di{`.
* **Keystrokes**: `di{`
* **Practice Block**:
```text
if (err) { return log_error_8() }
```
* **Expected Outcome**: `if (err) {}`

## Block 8.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the first character of all three lines using `Ctrl+v`, insert `// ` at the beginning.
* **Keystrokes**: `Ctrl+v, select down, I// `
* **Practice Block**:
```text
line1_8
line2_8
line3_8
```
* **Expected Outcome**:
```text
// line1_8
// line2_8
// line3_8
```

## Block 8.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute all occurrences of 'temp' with 'active' on this line.
* **Keystrokes**: `:s/temp/active/g`
* **Practice Block**:
```text
val_8_temp = val_8_temp * val_8_temp;
```
* **Expected Outcome**: `val_8_active = val_8_active * val_8_active;`

## Block 8.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a horizontal window split.
* **Keystrokes**: `<Space> -`
* **Practice Block**:
```text
Split set 8: Horizontal Split practice.
```

## Block 8.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Record a macro 'q' on line 1 to wrap it in single quotes, then repeat it on line 2.
* **Keystrokes**: `qq, I'<Esc>, A'<Esc>, q, down, @q`
* **Practice Block**:
```text
item_a_8
item_b_8
item_c_8
```
* **Expected Outcome**:
```text
'item_a_8'
'item_b_8'
item_c_8
```

## Block 8.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Position cursor on `EventHandler_8` and rename it using `<Space> cr` (LSP).
* **Keystrokes**: `<Space> cr`
* **Practice Block**:
```text
class EventHandler_8:
    def register_8(self):
        pass
```

## Block 8.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines containing `# COMMENT_8` globally using `:g/pattern/d`.
* **Keystrokes**: `:g/COMMENT_8/d`
* **Practice Block**:
```text
line1
# COMMENT_8
line2
# COMMENT_8
line3
```
* **Expected Outcome**:
```text
line1
line2
line3
```

---

# Block 9: Exercise Set 9

## Block 9.1: Line Navigation (Diff: 1/10)
* **Goal**: Place the cursor on the opening bracket '(' and press `%` to jump to ')'.
* **Keystrokes**: `%`
* **Practice Block**:
```text
app_initializer_9(param_a, param_b, param_c)
```

## Block 9.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Find the word 'delete_me_' and delete it using `dw`.
* **Keystrokes**: `fde, dw`
* **Practice Block**:
```text
const bad_value_9 = 'redundant_word_keep_this';
```
* **Expected Outcome**: `const bad_value_9 = 'redundant_word_keep_this';`

## Block 9.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Insert double slashes `// ` at the start of the line using `I`.
* **Keystrokes**: `I// `
* **Practice Block**:
```text
// this_line_9_needs_comment
```
* **Expected Outcome**:
```text
// this_line_9_needs_comment
```

## Block 9.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside single quotes inside brackets using `ci'` to 'value'.
* **Keystrokes**: `f', ci'value`
* **Practice Block**:
```text
let list_9 = [1, 2, 'value', 4];
```
* **Expected Outcome**: `let list_9 = [1, 2, 'value', 4];`

## Block 9.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the block, press `$`, and append ` = true` to all lines using `A`.
* **Keystrokes**: `Ctrl+v, select down, $, A = true`
* **Practice Block**:
```text
config_a_9 = true
config_b_9 = true
config_c_9 = true
```
* **Expected Outcome**:
```text
config_a_9 = true
config_b_9 = true
config_c_9 = true
```

## Block 9.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Swap the variables on the left and right of the '=' sign using capture groups.
* **Keystrokes**: `:s/\(\w\+\) = \(\w\+\)/\2 = \1/`
* **Practice Block**:
```text
right_9 = left_9
```
* **Expected Outcome**: `right_9 = left_9`

## Block 9.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a vertical window split.
* **Keystrokes**: `<Space> |`
* **Practice Block**:
```text
Split set 9: Vertical Split practice.
```

## Block 9.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Mark line 1 with `ma`, move cursor down to line 3, and jump back to mark `a` using `'a`.
* **Keystrokes**: `ma, edit line 1, 'a`
* **Practice Block**:
```text
const key_9 = 'secret';
// Edit below here

// paste target
```
* **Expected Outcome**:
```text
const key_9 = 'secret';
// Edit below here

// paste target
```

## Block 9.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover over the library name and display all its references project-wide using `gr` (LSP).
* **Keystrokes**: `gr`
* **Practice Block**:
```text
import sys
# References for library_9
```

## Block 9.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Prepend 'prefix_' to all lines in this file using `:%norm`.
* **Keystrokes**: `:%norm Iprefix_`
* **Practice Block**:
```text
prefix_raw_data_a_9
prefix_raw_data_b_9
prefix_raw_data_c_9
```
* **Expected Outcome**:
```text
prefix_raw_data_a_9
prefix_raw_data_b_9
prefix_raw_data_c_9
```

---

# Block 10: Exercise Set 10

## Block 10.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump directly to the first occurrence of the letter 's' using `f`.
* **Keystrokes**: `fs`
* **Practice Block**:
```text
// In this python file, locate the character 's' -> match_s_10.
```

## Block 10.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete the extra 's' in 'containss' using `x`.
* **Keystrokes**: `fss, x`
* **Practice Block**:
```text
# This comment contains a spelling mistake_10.
```
* **Expected Outcome**: `# This comment contains a spelling mistake_10.`

## Block 10.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Open a new line below using `o` and insert 'SubHeader_10'.
* **Keystrokes**: `oSubHeader_10`
* **Practice Block**:
```text
Header_10
SubHeader_10
```
* **Expected Outcome**:
```text
Header_10
SubHeader_10
```

## Block 10.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside the single quotes using `ci'` to '/usr/share/new_bin'.
* **Keystrokes**: `ci'/usr/share/new_bin`
* **Practice Block**:
```text
local path_10 = '/usr/share/new_bin';
```
* **Expected Outcome**: `local path_10 = '/usr/share/new_bin';`

## Block 10.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Use visual block mode to select the leading hash signs and delete them.
* **Keystrokes**: `Ctrl+v, select down, l, d`
* **Practice Block**:
```text
header_1_10
header_2_10
header_3_10
```
* **Expected Outcome**:
```text
 header_1_10
 header_2_10
 header_3_10
```

## Block 10.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute 'debug_flag_10' (ignoring case) with 'active_flag' on the line.
* **Keystrokes**: `:s/debug_flag_10/active_flag/i`
* **Practice Block**:
```text
active_flag = DEBUG_FLAG_10;
```
* **Expected Outcome**: `active_flag = DEBUG_FLAG_10;`

## Block 10.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Resize split panes to equal size.
* **Keystrokes**: `Ctrl+w =`
* **Practice Block**:
```text
Split set 10: Equalize layouts.
```

## Block 10.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Yank this word directly into register `r` using `"ryiw`.
* **Keystrokes**: `"ryiw`
* **Practice Block**:
```text
token_value_10
```
* **Expected Outcome**:
```text
token_value_10
```

## Block 10.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Jump to the previous diagnostic warning or error in the file using `[d` (LSP).
* **Keystrokes**: `[d`
* **Practice Block**:
```text
def run_job_10():
    raise ValueError('error_10')
```

## Block 10.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines except those containing `KEEP_THIS_10` using `:v/pattern/d`.
* **Keystrokes**: `:v/KEEP_THIS_10/d`
* **Practice Block**:
```text
KEEP_THIS_10
```
* **Expected Outcome**:
```text
KEEP_THIS_10
```

---

# Block 11: Exercise Set 11

## Block 11.1: Line Navigation (Diff: 1/10)
* **Goal**: Use `w` to jump forward word by word to the word 'fig'.
* **Keystrokes**: `w`
* **Practice Block**:
```text
start_here -> skip_words -> jump_to_fig -> end_line.
```

## Block 11.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete from the comment start to the end of the line using `D`.
* **Keystrokes**: `f-, D`
* **Practice Block**:
```text
local debug_11 = true 
```
* **Expected Outcome**: `local debug_11 = true `

## Block 11.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Join these two lines into one using `J`.
* **Keystrokes**: `J`
* **Practice Block**:
```text
Joined_string_a_11 Joined_string_b_11
```
* **Expected Outcome**:
```text
Joined_string_a_11 Joined_string_b_11
```

## Block 11.4: Text Objects (Diff: 4/10)
* **Goal**: Delete all arguments inside the parentheses using `di(`.
* **Keystrokes**: `di(`
* **Practice Block**:
```text
run_processor_11();
```
* **Expected Outcome**: `run_processor_11();`

## Block 11.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select all lines using Visual Line mode `V` and indent them once using `>`.
* **Keystrokes**: `V, select down, >`
* **Practice Block**:
```text
  code_block_a_11
    code_block_b_11
    code_block_c_11
```
* **Expected Outcome**:
```text
  code_block_a_11
    code_block_b_11
    code_block_c_11
```

## Block 11.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Replace the prefix 'prefix_11' starting at the word boundary with 'postfix_11'.
* **Keystrokes**: `:s/\<prefix_11/postfix_11/g`
* **Practice Block**:
```text
prefix_11_var = prefix_11_data;
```
* **Expected Outcome**: `postfix_11_var = postfix_11_data;`

## Block 11.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Practice jumping focus between active splits.
* **Keystrokes**: `Ctrl+w h/j/k/l`
* **Practice Block**:
```text
Split set 11: Navigate windows.
```

## Block 11.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Paste the previously yanked text from register `r` at the cursor position.
* **Keystrokes**: `"rp`
* **Practice Block**:
```text
element_11
```
* **Expected Outcome**:
```text
element_11
token_value_10
```

## Block 11.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover on the module name and jump to its definition file using `gd` (LSP).
* **Keystrokes**: `gd`
* **Practice Block**:
```text
local loader_11 = require('module')
```

## Block 11.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Sort the lines alphabetically using the `:sort` command.
* **Keystrokes**: `:sort`
* **Practice Block**:
```text
Apple_11
Banana_11
Cherry_11
```
* **Expected Outcome**:
```text
Apple_11
Banana_11
Cherry_11
```

---

# Block 12: Exercise Set 12

## Block 12.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump instantly to the end of this configuration line using `$`.
* **Keystrokes**: `$`
* **Practice Block**:
```text
// Config path: /etc/systemd/system/service_12.service
```

## Block 12.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Use character replacement `r` to fix the typo 'xyz' by replacing 'z' with 'x'.
* **Keystrokes**: `Fz, rx`
* **Practice Block**:
```text
let query_12 = 'SELECT * FROM table_name_typo';
```
* **Expected Outcome**: `let query_12 = 'SELECT * FROM table_name_typo_xyx';`

## Block 12.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Append a semicolon at the end of the line using `A`.
* **Keystrokes**: `A;`
* **Practice Block**:
```text
const val_12 = 60;
```
* **Expected Outcome**:
```text
const val_12 = 60;
```

## Block 12.4: Text Objects (Diff: 4/10)
* **Goal**: Change the inner content of the HTML tag using `cit` to 'New Content'.
* **Keystrokes**: `citNew Content`
* **Practice Block**:
```text
<div id='tag_12'>New Content</div>
```
* **Expected Outcome**: `<div id='tag_12'>New Content</div>`

## Block 12.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the first character of all three lines using `Ctrl+v`, insert `// ` at the beginning.
* **Keystrokes**: `Ctrl+v, select down, I// `
* **Practice Block**:
```text
// line1_12
// line2_12
// line3_12
```
* **Expected Outcome**:
```text
// line1_12
// line2_12
// line3_12
```

## Block 12.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute all occurrences of 'temp' with 'active' on this line.
* **Keystrokes**: `:s/temp/active/g`
* **Practice Block**:
```text
val_12_active = val_12_active * val_12_active;
```
* **Expected Outcome**: `val_12_active = val_12_active * val_12_active;`

## Block 12.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a horizontal window split.
* **Keystrokes**: `<Space> -`
* **Practice Block**:
```text
Split set 12: Horizontal Split practice.
```

## Block 12.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Record a macro 'q' on line 1 to wrap it in single quotes, then repeat it on line 2.
* **Keystrokes**: `qq, I'<Esc>, A'<Esc>, q, down, @q`
* **Practice Block**:
```text
"item_a_12"
"item_b_12"
"item_c_12"
```
* **Expected Outcome**:
```text
'item_a_12'
'item_b_12'
item_c_12
```

## Block 12.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Position cursor on `EventHandler_12` and rename it using `<Space> cr` (LSP).
* **Keystrokes**: `<Space> cr`
* **Practice Block**:
```text
class EventHandler_12:
    def register_12(self):
        pass
```

## Block 12.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines containing `# COMMENT_12` globally using `:g/pattern/d`.
* **Keystrokes**: `:g/COMMENT_12/d`
* **Practice Block**:
```text
line1
line2
line3
```
* **Expected Outcome**:
```text
line1
line2
line3
```

---

# Block 13: Exercise Set 13

## Block 13.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump past the leading whitespace to the first character of code using `^`.
* **Keystrokes**: `^`
* **Practice Block**:
```text
            local local_config_13 = {}
```

## Block 13.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Find the word 'delete_me_' and delete it using `dw`.
* **Keystrokes**: `fde, dw`
* **Practice Block**:
```text
const bad_value_13 = 'redundant_word_keep_this';
```
* **Expected Outcome**: `const bad_value_13 = 'redundant_word_keep_this';`

## Block 13.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Insert double slashes `// ` at the start of the line using `I`.
* **Keystrokes**: `I// `
* **Practice Block**:
```text
// this_line_13_needs_comment
```
* **Expected Outcome**:
```text
// this_line_13_needs_comment
```

## Block 13.4: Text Objects (Diff: 4/10)
* **Goal**: Delete the code inside the curly braces using `di{`.
* **Keystrokes**: `di{`
* **Practice Block**:
```text
if (err) {  }
```
* **Expected Outcome**: `if (err) {}`

## Block 13.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the block, press `$`, and append ` = true` to all lines using `A`.
* **Keystrokes**: `Ctrl+v, select down, $, A = true`
* **Practice Block**:
```text
config_a_13 = true
config_b_13 = true
config_c_13 = true
```
* **Expected Outcome**:
```text
config_a_13 = true
config_b_13 = true
config_c_13 = true
```

## Block 13.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Swap the variables on the left and right of the '=' sign using capture groups.
* **Keystrokes**: `:s/\(\w\+\) = \(\w\+\)/\2 = \1/`
* **Practice Block**:
```text
left_13 = right_13
```
* **Expected Outcome**: `left_13 = right_13`

## Block 13.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a vertical window split.
* **Keystrokes**: `<Space> |`
* **Practice Block**:
```text
Split set 13: Vertical Split practice.
```

## Block 13.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Mark line 1 with `ma`, move cursor down to line 3, and jump back to mark `a` using `'a`.
* **Keystrokes**: `ma, edit line 1, 'a`
* **Practice Block**:
```text
const key_13 = 'secret';
// Edit below here

// paste target
```
* **Expected Outcome**:
```text
const key_13 = 'secret';
// Edit below here

// paste target
```

## Block 13.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover over the library name and display all its references project-wide using `gr` (LSP).
* **Keystrokes**: `gr`
* **Practice Block**:
```text
import sys
# References for library_13
```

## Block 13.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Prepend 'prefix_' to all lines in this file using `:%norm`.
* **Keystrokes**: `:%norm Iprefix_`
* **Practice Block**:
```text
prefix_raw_data_a_13
prefix_raw_data_b_13
prefix_raw_data_c_13
```
* **Expected Outcome**:
```text
prefix_raw_data_a_13
prefix_raw_data_b_13
prefix_raw_data_c_13
```

---

# Block 14: Exercise Set 14

## Block 14.1: Line Navigation (Diff: 1/10)
* **Goal**: Place the cursor on the opening bracket '[' and press `%` to jump to ']'.
* **Keystrokes**: `%`
* **Practice Block**:
```text
app_initializer_14[param_a, param_b, param_c]
```

## Block 14.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete the extra 's' in 'containss' using `x`.
* **Keystrokes**: `fss, x`
* **Practice Block**:
```text
# This comment contains a spelling mistake_14.
```
* **Expected Outcome**: `# This comment contains a spelling mistake_14.`

## Block 14.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Open a new line below using `o` and insert 'SubHeader_14'.
* **Keystrokes**: `oSubHeader_14`
* **Practice Block**:
```text
Header_14
SubHeader_14
```
* **Expected Outcome**:
```text
Header_14
SubHeader_14
```

## Block 14.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside single quotes inside brackets using `ci'` to 'value'.
* **Keystrokes**: `f', ci'value`
* **Practice Block**:
```text
let list_14 = [1, 2, 'value', 4];
```
* **Expected Outcome**: `let list_14 = [1, 2, 'value', 4];`

## Block 14.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Use visual block mode to select the leading hash signs and delete them.
* **Keystrokes**: `Ctrl+v, select down, l, d`
* **Practice Block**:
```text
header_1_14
header_2_14
header_3_14
```
* **Expected Outcome**:
```text
 header_1_14
 header_2_14
 header_3_14
```

## Block 14.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute 'debug_flag_14' (ignoring case) with 'active_flag' on the line.
* **Keystrokes**: `:s/debug_flag_14/active_flag/i`
* **Practice Block**:
```text
active_flag_14 = DEBUG_FLAG_14;
```
* **Expected Outcome**: `active_flag = DEBUG_FLAG_14;`

## Block 14.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Resize split panes to equal size.
* **Keystrokes**: `Ctrl+w =`
* **Practice Block**:
```text
Split set 14: Equalize layouts.
```

## Block 14.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Yank this word directly into register `r` using `"ryiw`.
* **Keystrokes**: `"ryiw`
* **Practice Block**:
```text
token_value_14
```
* **Expected Outcome**:
```text
token_value_14
token_value_14
```

## Block 14.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Jump to the previous diagnostic warning or error in the file using `[d` (LSP).
* **Keystrokes**: `[d`
* **Practice Block**:
```text
def run_job_14():
    raise ValueError('error_14')
```

## Block 14.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines except those containing `KEEP_THIS_14` using `:v/pattern/d`.
* **Keystrokes**: `:v/KEEP_THIS_14/d`
* **Practice Block**:
```text
KEEP_THIS_14
```
* **Expected Outcome**:
```text
KEEP_THIS_14
```

---

# Block 15: Exercise Set 15

## Block 15.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump directly to the first occurrence of the letter 'b' using `f`.
* **Keystrokes**: `fb`
* **Practice Block**:
```text
// In this sql file, locate the character 'b' -> match_b_15.
```

## Block 15.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete from the comment start to the end of the line using `D`.
* **Keystrokes**: `f-, D`
* **Practice Block**:
```text
local debug_15 = true
```
* **Expected Outcome**: `local debug_15 = true `

## Block 15.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Join these two lines into one using `J`.
* **Keystrokes**: `J`
* **Practice Block**:
```text
Joined_string_a_15 Joined_string_b_15
```
* **Expected Outcome**:
```text
Joined_string_a_15 Joined_string_b_15
```

## Block 15.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside the single quotes using `ci'` to '/usr/share/new_bin'.
* **Keystrokes**: `ci'/usr/share/new_bin`
* **Practice Block**:
```text
local path_15 = '/usr/share/new_bin';
```
* **Expected Outcome**: `local path_15 = '/usr/share/new_bin';`

## Block 15.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select all lines using Visual Line mode `V` and indent them once using `>`.
* **Keystrokes**: `V, select down, >`
* **Practice Block**:
```text
  code_block_a_15
    code_block_b_15
    code_block_c_15
```
* **Expected Outcome**:
```text
  code_block_a_15
    code_block_b_15
    code_block_c_15
```

## Block 15.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Replace the prefix 'prefix_15' starting at the word boundary with 'postfix_15'.
* **Keystrokes**: `:s/\<prefix_15/postfix_15/g`
* **Practice Block**:
```text
postfix_15_var = postfix_15_data;
```
* **Expected Outcome**: `postfix_15_var = postfix_15_data;`

## Block 15.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Practice jumping focus between active splits.
* **Keystrokes**: `Ctrl+w h/j/k/l`
* **Practice Block**:
```text
Split set 15: Navigate windows.
```

## Block 15.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Paste the previously yanked text from register `r` at the cursor position.
* **Keystrokes**: `"rp`
* **Practice Block**:
```text
element_15
```
* **Expected Outcome**:
```text
element_15
token_value_14
```

## Block 15.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover on the module name and jump to its definition file using `gd` (LSP).
* **Keystrokes**: `gd`
* **Practice Block**:
```text
local loader_15 = require('module')
```

## Block 15.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Sort the lines alphabetically using the `:sort` command.
* **Keystrokes**: `:sort`
* **Practice Block**:
```text
Apple_15
Banana_15
Cherry_15
```
* **Expected Outcome**:
```text
Apple_15
Banana_15
Cherry_15
```

---

# Block 16: Exercise Set 16

## Block 16.1: Line Navigation (Diff: 1/10)
* **Goal**: Use `w` to jump forward word by word to the word 'coconut'.
* **Keystrokes**: `w`
* **Practice Block**:
```text
start_here -> skip_words -> jump_to_coconut -> end_line.

```

## Block 16.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Use character replacement `r` to fix the typo 'xyz' by replacing 'z' with 'x'.
* **Keystrokes**: `Fz, rx`
* **Practice Block**:
```text
let query_16 = 'SELECT * FROM table_name_typo_xyz';
```
* **Expected Outcome**: `let query_16 = 'SELECT * FROM table_name_typo_xyx';`

## Block 16.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Append a semicolon at the end of the line using `A`.
* **Keystrokes**: `A;`
* **Practice Block**:
```text
const val_16 = 80
```
* **Expected Outcome**:
```text
const val_16 = 80;
```

## Block 16.4: Text Objects (Diff: 4/10)
* **Goal**: Delete all arguments inside the parentheses using `di(`.
* **Keystrokes**: `di(`
* **Practice Block**:
```text
run_processor_16(old_data, config_opts);
```
* **Expected Outcome**: `run_processor_16();`

## Block 16.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the first character of all three lines using `Ctrl+v`, insert `// ` at the beginning.
* **Keystrokes**: `Ctrl+v, select down, I// `
* **Practice Block**:
```text
line1_16
line2_16
line3_16
```
* **Expected Outcome**:
```text
// line1_16
// line2_16
// line3_16
```

## Block 16.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute all occurrences of 'temp' with 'active' on this line.
* **Keystrokes**: `:s/temp/active/g`
* **Practice Block**:
```text
val_16_temp = val_16_temp * val_16_temp;
```
* **Expected Outcome**: `val_16_active = val_16_active * val_16_active;`

## Block 16.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a horizontal window split.
* **Keystrokes**: `<Space> -`
* **Practice Block**:
```text
Split set 16: Horizontal Split practice.
```

## Block 16.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Record a macro 'q' on line 1 to wrap it in single quotes, then repeat it on line 2.
* **Keystrokes**: `qq, I'<Esc>, A'<Esc>, q, down, @q`
* **Practice Block**:
```text
item_a_16
item_b_16
item_c_16
```
* **Expected Outcome**:
```text
'item_a_16'
'item_b_16'
item_c_16
```

## Block 16.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Position cursor on `EventHandler_16` and rename it using `<Space> cr` (LSP).
* **Keystrokes**: `<Space> cr`
* **Practice Block**:
```text
class EventHandler_16:
    def register_16(self):
        pass
```

## Block 16.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines containing `# COMMENT_16` globally using `:g/pattern/d`.
* **Keystrokes**: `:g/COMMENT_16/d`
* **Practice Block**:
```text
line1
# COMMENT_16
line2
# COMMENT_16
line3
```
* **Expected Outcome**:
```text
line1
line2
line3
```

---

# Block 17: Exercise Set 17

## Block 17.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump instantly to the end of this configuration line using `$`.
* **Keystrokes**: `$`
* **Practice Block**:
```text
// Config path: /etc/systemd/system/service_17.service
```

## Block 17.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Find the word 'delete_me_' and delete it using `dw`.
* **Keystrokes**: `fde, dw`
* **Practice Block**:
```text
const bad_value_17 = 'delete_me_redundant_word_keep_this';
```
* **Expected Outcome**: `const bad_value_17 = 'redundant_word_keep_this';`

## Block 17.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Insert double slashes `// ` at the start of the line using `I`.
* **Keystrokes**: `I// `
* **Practice Block**:
```text
this_line_17_needs_comment
```
* **Expected Outcome**:
```text
// this_line_17_needs_comment
```

## Block 17.4: Text Objects (Diff: 4/10)
* **Goal**: Change the inner content of the HTML tag using `cit` to 'New Content'.
* **Keystrokes**: `citNew Content`
* **Practice Block**:
```text
<div id='tag_17'>Old Content Here</div>
```
* **Expected Outcome**: `<div id='tag_17'>New Content</div>`

## Block 17.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the block, press `$`, and append ` = true` to all lines using `A`.
* **Keystrokes**: `Ctrl+v, select down, $, A = true`
* **Practice Block**:
```text
config_a_17
config_b_17
config_c_17
```
* **Expected Outcome**:
```text
config_a_17 = true
config_b_17 = true
config_c_17 = true
```

## Block 17.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Swap the variables on the left and right of the '=' sign using capture groups.
* **Keystrokes**: `:s/\(\w\+\) = \(\w\+\)/\2 = \1/`
* **Practice Block**:
```text
left_17 = right_17
```
* **Expected Outcome**: `right_17 = left_17`

## Block 17.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a vertical window split.
* **Keystrokes**: `<Space> |`
* **Practice Block**:
```text
Split set 17: Vertical Split practice.
```

## Block 17.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Mark line 1 with `ma`, move cursor down to line 3, and jump back to mark `a` using `'a`.
* **Keystrokes**: `ma, edit line 1, 'a`
* **Practice Block**:
```text
const key_17 = 'secret';
// Edit below here

// paste target
```
* **Expected Outcome**:
```text
const key_17 = 'secret';
// Edit below here

// paste target
```

## Block 17.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover over the library name and display all its references project-wide using `gr` (LSP).
* **Keystrokes**: `gr`
* **Practice Block**:
```text
import sys
# References for library_17
```

## Block 17.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Prepend 'prefix_' to all lines in this file using `:%norm`.
* **Keystrokes**: `:%norm Iprefix_`
* **Practice Block**:
```text
raw_data_a_17
raw_data_b_17
raw_data_c_17
```
* **Expected Outcome**:
```text
prefix_raw_data_a_17
prefix_raw_data_b_17
prefix_raw_data_c_17
```

---

# Block 18: Exercise Set 18

## Block 18.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump past the leading whitespace to the first character of code using `^`.
* **Keystrokes**: `^`
* **Practice Block**:
```text
            local local_config_18 = {}
```

## Block 18.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete the extra 's' in 'containss' using `x`.
* **Keystrokes**: `fss, x`
* **Practice Block**:
```text
# This comment containss a spelling mistake_18.
```
* **Expected Outcome**: `# This comment contains a spelling mistake_18.`

## Block 18.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Open a new line below using `o` and insert 'SubHeader_18'.
* **Keystrokes**: `oSubHeader_18`
* **Practice Block**:
```text
Header_18
```
* **Expected Outcome**:
```text
Header_18
SubHeader_18
```

## Block 18.4: Text Objects (Diff: 4/10)
* **Goal**: Delete the code inside the curly braces using `di{`.
* **Keystrokes**: `di{`
* **Practice Block**:
```text
if (err) { return log_error_18() }
```
* **Expected Outcome**: `if (err) {}`

## Block 18.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Use visual block mode to select the leading hash signs and delete them.
* **Keystrokes**: `Ctrl+v, select down, l, d`
* **Practice Block**:
```text
## header_1_18
## header_2_18
## header_3_18
```
* **Expected Outcome**:
```text
 header_1_18
 header_2_18
 header_3_18
```

## Block 18.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute 'debug_flag_18' (ignoring case) with 'active_flag' on the line.
* **Keystrokes**: `:s/debug_flag_18/active_flag/i`
* **Practice Block**:
```text
debug_flag_18 = DEBUG_FLAG_18;
```
* **Expected Outcome**: `active_flag = DEBUG_FLAG_18;`

## Block 18.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Resize split panes to equal size.
* **Keystrokes**: `Ctrl+w =`
* **Practice Block**:
```text
Split set 18: Equalize layouts.
```

## Block 18.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Yank this word directly into register `r` using `"ryiw`.
* **Keystrokes**: `"ryiw`
* **Practice Block**:
```text
token_value_18
```
* **Expected Outcome**:
```text
token_value_18
```

## Block 18.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Jump to the previous diagnostic warning or error in the file using `[d` (LSP).
* **Keystrokes**: `[d`
* **Practice Block**:
```text
def run_job_18():
    raise ValueError('error_18')
```

## Block 18.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines except those containing `KEEP_THIS_18` using `:v/pattern/d`.
* **Keystrokes**: `:v/KEEP_THIS_18/d`
* **Practice Block**:
```text
discard_line_18
KEEP_THIS_18
discard_other_18
```
* **Expected Outcome**:
```text
KEEP_THIS_18
```

---

# Block 19: Exercise Set 19

## Block 19.1: Line Navigation (Diff: 1/10)
* **Goal**: Place the cursor on the opening bracket '{' and press `%` to jump to '}'.
* **Keystrokes**: `%`
* **Practice Block**:
```text
app_initializer_19{param_a, param_b, param_c}
```

## Block 19.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete from the comment start to the end of the line using `D`.
* **Keystrokes**: `f-, D`
* **Practice Block**:
```text
local debug_19 = true -- remove all comments from here to end
```
* **Expected Outcome**: `local debug_19 = true `

## Block 19.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Join these two lines into one using `J`.
* **Keystrokes**: `J`
* **Practice Block**:
```text
Joined_string_a_19
Joined_string_b_19
```
* **Expected Outcome**:
```text
Joined_string_a_19 Joined_string_b_19
```

## Block 19.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside single quotes inside brackets using `ci'` to 'value'.
* **Keystrokes**: `f', ci'value`
* **Practice Block**:
```text
let list_19 = [1, 2, 'replace_me', 4];
```
* **Expected Outcome**: `let list_19 = [1, 2, 'value', 4];`

## Block 19.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select all lines using Visual Line mode `V` and indent them once using `>`.
* **Keystrokes**: `V, select down, >`
* **Practice Block**:
```text
code_block_a_19
  code_block_b_19
  code_block_c_19
```
* **Expected Outcome**:
```text
  code_block_a_19
    code_block_b_19
    code_block_c_19
```

## Block 19.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Replace the prefix 'prefix_19' starting at the word boundary with 'postfix_19'.
* **Keystrokes**: `:s/\<prefix_19/postfix_19/g`
* **Practice Block**:
```text
prefix_19_var = prefix_19_data;
```
* **Expected Outcome**: `postfix_19_var = postfix_19_data;`

## Block 19.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Practice jumping focus between active splits.
* **Keystrokes**: `Ctrl+w h/j/k/l`
* **Practice Block**:
```text
Split set 19: Navigate windows.
```

## Block 19.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Paste the previously yanked text from register `r` at the cursor position.
* **Keystrokes**: `"rp`
* **Practice Block**:
```text
element_19
```
* **Expected Outcome**:
```text
element_19
```

## Block 19.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover on the module name and jump to its definition file using `gd` (LSP).
* **Keystrokes**: `gd`
* **Practice Block**:
```text
local loader_19 = require('module')
```

## Block 19.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Sort the lines alphabetically using the `:sort` command.
* **Keystrokes**: `:sort`
* **Practice Block**:
```text
Banana_19
Apple_19
Cherry_19
```
* **Expected Outcome**:
```text
Apple_19
Banana_19
Cherry_19
```

---

# Block 20: Exercise Set 20

## Block 20.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump directly to the first occurrence of the letter 'k' using `f`.
* **Keystrokes**: `fk`
* **Practice Block**:
```text
// In this python file, locate the character 'k' -> match_k_20.
```

## Block 20.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Use character replacement `r` to fix the typo 'xyz' by replacing 'z' with 'x'.
* **Keystrokes**: `Fz, rx`
* **Practice Block**:
```text
let query_20 = 'SELECT * FROM table_name_typo_xyz';
```
* **Expected Outcome**: `let query_20 = 'SELECT * FROM table_name_typo_xyx';`

## Block 20.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Append a semicolon at the end of the line using `A`.
* **Keystrokes**: `A;`
* **Practice Block**:
```text
const val_20 = 100
```
* **Expected Outcome**:
```text
const val_20 = 100;
```

## Block 20.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside the single quotes using `ci'` to '/usr/share/new_bin'.
* **Keystrokes**: `ci'/usr/share/new_bin`
* **Practice Block**:
```text
local path_20 = '/usr/local/old_bin';
```
* **Expected Outcome**: `local path_20 = '/usr/share/new_bin';`

## Block 20.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the first character of all three lines using `Ctrl+v`, insert `// ` at the beginning.
* **Keystrokes**: `Ctrl+v, select down, I// `
* **Practice Block**:
```text
line1_20
line2_20
line3_20
```
* **Expected Outcome**:
```text
// line1_20
// line2_20
// line3_20
```

## Block 20.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute all occurrences of 'temp' with 'active' on this line.
* **Keystrokes**: `:s/temp/active/g`
* **Practice Block**:
```text
val_20_temp = val_20_temp * val_20_temp;
```
* **Expected Outcome**: `val_20_active = val_20_active * val_20_active;`

## Block 20.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a horizontal window split.
* **Keystrokes**: `<Space> -`
* **Practice Block**:
```text
Split set 20: Horizontal Split practice.
```

## Block 20.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Record a macro 'q' on line 1 to wrap it in single quotes, then repeat it on line 2.
* **Keystrokes**: `qq, I'<Esc>, A'<Esc>, q, down, @q`
* **Practice Block**:
```text
item_a_20
item_b_20
item_c_20
```
* **Expected Outcome**:
```text
'item_a_20'
'item_b_20'
item_c_20
```

## Block 20.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Position cursor on `EventHandler_20` and rename it using `<Space> cr` (LSP).
* **Keystrokes**: `<Space> cr`
* **Practice Block**:
```text
class EventHandler_20:
    def register_20(self):
        pass
```

## Block 20.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines containing `# COMMENT_20` globally using `:g/pattern/d`.
* **Keystrokes**: `:g/COMMENT_20/d`
* **Practice Block**:
```text
line1
# COMMENT_20
line2
# COMMENT_20
line3
```
* **Expected Outcome**:
```text
line1
line2
line3
```

---

# Block 21: Exercise Set 21

## Block 21.1: Line Navigation (Diff: 1/10)
* **Goal**: Use `w` to jump forward word by word to the word 'banana'.
* **Keystrokes**: `w`
* **Practice Block**:
```text
start_here -> skip_words -> jump_to_banana -> end_line.
```

## Block 21.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Find the word 'delete_me_' and delete it using `dw`.
* **Keystrokes**: `fde, dw`
* **Practice Block**:
```text
const bad_value_21 = 'delete_me_redundant_word_keep_this';
```
* **Expected Outcome**: `const bad_value_21 = 'redundant_word_keep_this';`

## Block 21.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Insert double slashes `// ` at the start of the line using `I`.
* **Keystrokes**: `I// `
* **Practice Block**:
```text
this_line_21_needs_comment
```
* **Expected Outcome**:
```text
// this_line_21_needs_comment
```

## Block 21.4: Text Objects (Diff: 4/10)
* **Goal**: Delete all arguments inside the parentheses using `di(`.
* **Keystrokes**: `di(`
* **Practice Block**:
```text
run_processor_21(old_data, config_opts);
```
* **Expected Outcome**: `run_processor_21();`

## Block 21.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the block, press `$`, and append ` = true` to all lines using `A`.
* **Keystrokes**: `Ctrl+v, select down, $, A = true`
* **Practice Block**:
```text
config_a_21
config_b_21
config_c_21
```
* **Expected Outcome**:
```text
config_a_21 = true
config_b_21 = true
config_c_21 = true
```

## Block 21.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Swap the variables on the left and right of the '=' sign using capture groups.
* **Keystrokes**: `:s/\(\w\+\) = \(\w\+\)/\2 = \1/`
* **Practice Block**:
```text
left_21 = right_21
```
* **Expected Outcome**: `right_21 = left_21`

## Block 21.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a vertical window split.
* **Keystrokes**: `<Space> |`
* **Practice Block**:
```text
Split set 21: Vertical Split practice.
```

## Block 21.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Mark line 1 with `ma`, move cursor down to line 3, and jump back to mark `a` using `'a`.
* **Keystrokes**: `ma, edit line 1, 'a`
* **Practice Block**:
```text
const key_21 = 'secret';
// Edit below here

// paste target
```
* **Expected Outcome**:
```text
const key_21 = 'secret';
// Edit below here

// paste target
```

## Block 21.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover over the library name and display all its references project-wide using `gr` (LSP).
* **Keystrokes**: `gr`
* **Practice Block**:
```text
import sys
# References for library_21
```

## Block 21.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Prepend 'prefix_' to all lines in this file using `:%norm`.
* **Keystrokes**: `:%norm Iprefix_`
* **Practice Block**:
```text
raw_data_a_21
raw_data_b_21
raw_data_c_21
```
* **Expected Outcome**:
```text
prefix_raw_data_a_21
prefix_raw_data_b_21
prefix_raw_data_c_21
```

---

# Block 22: Exercise Set 22

## Block 22.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump instantly to the end of this configuration line using `$`.
* **Keystrokes**: `$`
* **Practice Block**:
```text
// Config path: /etc/systemd/system/service_22.service
```

## Block 22.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete the extra 's' in 'containss' using `x`.
* **Keystrokes**: `fss, x`
* **Practice Block**:
```text
# This comment containss a spelling mistake_22.
```
* **Expected Outcome**: `# This comment contains a spelling mistake_22.`

## Block 22.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Open a new line below using `o` and insert 'SubHeader_22'.
* **Keystrokes**: `oSubHeader_22`
* **Practice Block**:
```text
Header_22
```
* **Expected Outcome**:
```text
Header_22
SubHeader_22
```

## Block 22.4: Text Objects (Diff: 4/10)
* **Goal**: Change the inner content of the HTML tag using `cit` to 'New Content'.
* **Keystrokes**: `citNew Content`
* **Practice Block**:
```text
<div id='tag_22'>Old Content Here</div>
```
* **Expected Outcome**: `<div id='tag_22'>New Content</div>`

## Block 22.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Use visual block mode to select the leading hash signs and delete them.
* **Keystrokes**: `Ctrl+v, select down, l, d`
* **Practice Block**:
```text
## header_1_22
## header_2_22
## header_3_22
```
* **Expected Outcome**:
```text
 header_1_22
 header_2_22
 header_3_22
```

## Block 22.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute 'debug_flag_22' (ignoring case) with 'active_flag' on the line.
* **Keystrokes**: `:s/debug_flag_22/active_flag/i`
* **Practice Block**:
```text
debug_flag_22 = DEBUG_FLAG_22;
```
* **Expected Outcome**: `active_flag = DEBUG_FLAG_22;`

## Block 22.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Resize split panes to equal size.
* **Keystrokes**: `Ctrl+w =`
* **Practice Block**:
```text
Split set 22: Equalize layouts.
```

## Block 22.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Yank this word directly into register `r` using `"ryiw`.
* **Keystrokes**: `"ryiw`
* **Practice Block**:
```text
token_value_22
```
* **Expected Outcome**:
```text
token_value_22
```

## Block 22.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Jump to the previous diagnostic warning or error in the file using `[d` (LSP).
* **Keystrokes**: `[d`
* **Practice Block**:
```text
def run_job_22():
    raise ValueError('error_22')
```

## Block 22.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines except those containing `KEEP_THIS_22` using `:v/pattern/d`.
* **Keystrokes**: `:v/KEEP_THIS_22/d`
* **Practice Block**:
```text
discard_line_22
KEEP_THIS_22
discard_other_22
```
* **Expected Outcome**:
```text
KEEP_THIS_22
```

---

# Block 23: Exercise Set 23

## Block 23.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump past the leading whitespace to the first character of code using `^`.
* **Keystrokes**: `^`
* **Practice Block**:
```text
            local local_config_23 = {}
```

## Block 23.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete from the comment start to the end of the line using `D`.
* **Keystrokes**: `f-, D`
* **Practice Block**:
```text
local debug_23 = true -- remove all comments from here to end
```
* **Expected Outcome**: `local debug_23 = true `

## Block 23.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Join these two lines into one using `J`.
* **Keystrokes**: `J`
* **Practice Block**:
```text
Joined_string_a_23
Joined_string_b_23
```
* **Expected Outcome**:
```text
Joined_string_a_23 Joined_string_b_23
```

## Block 23.4: Text Objects (Diff: 4/10)
* **Goal**: Delete the code inside the curly braces using `di{`.
* **Keystrokes**: `di{`
* **Practice Block**:
```text
if (err) { return log_error_23() }
```
* **Expected Outcome**: `if (err) {}`

## Block 23.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select all lines using Visual Line mode `V` and indent them once using `>`.
* **Keystrokes**: `V, select down, >`
* **Practice Block**:
```text
code_block_a_23
  code_block_b_23
  code_block_c_23
```
* **Expected Outcome**:
```text
  code_block_a_23
    code_block_b_23
    code_block_c_23
```

## Block 23.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Replace the prefix 'prefix_23' starting at the word boundary with 'postfix_23'.
* **Keystrokes**: `:s/\<prefix_23/postfix_23/g`
* **Practice Block**:
```text
prefix_23_var = prefix_23_data;
```
* **Expected Outcome**: `postfix_23_var = postfix_23_data;`

## Block 23.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Practice jumping focus between active splits.
* **Keystrokes**: `Ctrl+w h/j/k/l`
* **Practice Block**:
```text
Split set 23: Navigate windows.
```

## Block 23.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Paste the previously yanked text from register `r` at the cursor position.
* **Keystrokes**: `"rp`
* **Practice Block**:
```text
element_23
```
* **Expected Outcome**:
```text
element_23
```

## Block 23.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover on the module name and jump to its definition file using `gd` (LSP).
* **Keystrokes**: `gd`
* **Practice Block**:
```text
local loader_23 = require('module')
```

## Block 23.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Sort the lines alphabetically using the `:sort` command.
* **Keystrokes**: `:sort`
* **Practice Block**:
```text
Banana_23
Apple_23
Cherry_23
```
* **Expected Outcome**:
```text
Apple_23
Banana_23
Cherry_23
```

---

# Block 24: Exercise Set 24

## Block 24.1: Line Navigation (Diff: 1/10)
* **Goal**: Place the cursor on the opening bracket '(' and press `%` to jump to ')'.
* **Keystrokes**: `%`
* **Practice Block**:
```text
app_initializer_24(param_a, param_b, param_c)
```

## Block 24.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Use character replacement `r` to fix the typo 'xyz' by replacing 'z' with 'x'.
* **Keystrokes**: `Fz, rx`
* **Practice Block**:
```text
let query_24 = 'SELECT * FROM table_name_typo_xyz';
```
* **Expected Outcome**: `let query_24 = 'SELECT * FROM table_name_typo_xyx';`

## Block 24.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Append a semicolon at the end of the line using `A`.
* **Keystrokes**: `A;`
* **Practice Block**:
```text
const val_24 = 120
```
* **Expected Outcome**:
```text
const val_24 = 120;
```

## Block 24.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside single quotes inside brackets using `ci'` to 'value'.
* **Keystrokes**: `f', ci'value`
* **Practice Block**:
```text
let list_24 = [1, 2, 'replace_me', 4];
```
* **Expected Outcome**: `let list_24 = [1, 2, 'value', 4];`

## Block 24.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the first character of all three lines using `Ctrl+v`, insert `// ` at the beginning.
* **Keystrokes**: `Ctrl+v, select down, I// `
* **Practice Block**:
```text
line1_24
line2_24
line3_24
```
* **Expected Outcome**:
```text
// line1_24
// line2_24
// line3_24
```

## Block 24.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute all occurrences of 'temp' with 'active' on this line.
* **Keystrokes**: `:s/temp/active/g`
* **Practice Block**:
```text
val_24_temp = val_24_temp * val_24_temp;
```
* **Expected Outcome**: `val_24_active = val_24_active * val_24_active;`

## Block 24.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a horizontal window split.
* **Keystrokes**: `<Space> -`
* **Practice Block**:
```text
Split set 24: Horizontal Split practice.
```

## Block 24.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Record a macro 'q' on line 1 to wrap it in single quotes, then repeat it on line 2.
* **Keystrokes**: `qq, I'<Esc>, A'<Esc>, q, down, @q`
* **Practice Block**:
```text
item_a_24
item_b_24
item_c_24
```
* **Expected Outcome**:
```text
'item_a_24'
'item_b_24'
item_c_24
```

## Block 24.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Position cursor on `EventHandler_24` and rename it using `<Space> cr` (LSP).
* **Keystrokes**: `<Space> cr`
* **Practice Block**:
```text
class EventHandler_24:
    def register_24(self):
        pass
```

## Block 24.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines containing `# COMMENT_24` globally using `:g/pattern/d`.
* **Keystrokes**: `:g/COMMENT_24/d`
* **Practice Block**:
```text
line1
# COMMENT_24
line2
# COMMENT_24
line3
```
* **Expected Outcome**:
```text
line1
line2
line3
```

---

# Block 25: Exercise Set 25

## Block 25.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump directly to the first occurrence of the letter 't' using `f`.
* **Keystrokes**: `ft`
* **Practice Block**:
```text
// In this sql file, locate the character 't' -> match_t_25.
```

## Block 25.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Find the word 'delete_me_' and delete it using `dw`.
* **Keystrokes**: `fde, dw`
* **Practice Block**:
```text
const bad_value_25 = 'delete_me_redundant_word_keep_this';
```
* **Expected Outcome**: `const bad_value_25 = 'redundant_word_keep_this';`

## Block 25.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Insert double slashes `// ` at the start of the line using `I`.
* **Keystrokes**: `I// `
* **Practice Block**:
```text
this_line_25_needs_comment
```
* **Expected Outcome**:
```text
// this_line_25_needs_comment
```

## Block 25.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside the single quotes using `ci'` to '/usr/share/new_bin'.
* **Keystrokes**: `ci'/usr/share/new_bin`
* **Practice Block**:
```text
local path_25 = '/usr/local/old_bin';
```
* **Expected Outcome**: `local path_25 = '/usr/share/new_bin';`

## Block 25.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the block, press `$`, and append ` = true` to all lines using `A`.
* **Keystrokes**: `Ctrl+v, select down, $, A = true`
* **Practice Block**:
```text
config_a_25
config_b_25
config_c_25
```
* **Expected Outcome**:
```text
config_a_25 = true
config_b_25 = true
config_c_25 = true
```

## Block 25.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Swap the variables on the left and right of the '=' sign using capture groups.
* **Keystrokes**: `:s/\(\w\+\) = \(\w\+\)/\2 = \1/`
* **Practice Block**:
```text
left_25 = right_25
```
* **Expected Outcome**: `right_25 = left_25`

## Block 25.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a vertical window split.
* **Keystrokes**: `<Space> |`
* **Practice Block**:
```text
Split set 25: Vertical Split practice.
```

## Block 25.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Mark line 1 with `ma`, move cursor down to line 3, and jump back to mark `a` using `'a`.
* **Keystrokes**: `ma, edit line 1, 'a`
* **Practice Block**:
```text
const key_25 = 'secret';
// Edit below here

// paste target
```
* **Expected Outcome**:
```text
const key_25 = 'secret';
// Edit below here

// paste target
```

## Block 25.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover over the library name and display all its references project-wide using `gr` (LSP).
* **Keystrokes**: `gr`
* **Practice Block**:
```text
import sys
# References for library_25
```

## Block 25.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Prepend 'prefix_' to all lines in this file using `:%norm`.
* **Keystrokes**: `:%norm Iprefix_`
* **Practice Block**:
```text
raw_data_a_25
raw_data_b_25
raw_data_c_25
```
* **Expected Outcome**:
```text
prefix_raw_data_a_25
prefix_raw_data_b_25
prefix_raw_data_c_25
```

---

# Block 26: Exercise Set 26

## Block 26.1: Line Navigation (Diff: 1/10)
* **Goal**: Use `w` to jump forward word by word to the word 'guava'.
* **Keystrokes**: `w`
* **Practice Block**:
```text
start_here -> skip_words -> jump_to_guava -> end_line.
```

## Block 26.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete the extra 's' in 'containss' using `x`.
* **Keystrokes**: `fss, x`
* **Practice Block**:
```text
# This comment containss a spelling mistake_26.
```
* **Expected Outcome**: `# This comment contains a spelling mistake_26.`

## Block 26.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Open a new line below using `o` and insert 'SubHeader_26'.
* **Keystrokes**: `oSubHeader_26`
* **Practice Block**:
```text
Header_26
```
* **Expected Outcome**:
```text
Header_26
SubHeader_26
```

## Block 26.4: Text Objects (Diff: 4/10)
* **Goal**: Delete all arguments inside the parentheses using `di(`.
* **Keystrokes**: `di(`
* **Practice Block**:
```text
run_processor_26(old_data, config_opts);
```
* **Expected Outcome**: `run_processor_26();`

## Block 26.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Use visual block mode to select the leading hash signs and delete them.
* **Keystrokes**: `Ctrl+v, select down, l, d`
* **Practice Block**:
```text
## header_1_26
## header_2_26
## header_3_26
```
* **Expected Outcome**:
```text
 header_1_26
 header_2_26
 header_3_26
```

## Block 26.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute 'debug_flag_26' (ignoring case) with 'active_flag' on the line.
* **Keystrokes**: `:s/debug_flag_26/active_flag/i`
* **Practice Block**:
```text
debug_flag_26 = DEBUG_FLAG_26;
```
* **Expected Outcome**: `active_flag = DEBUG_FLAG_26;`

## Block 26.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Resize split panes to equal size.
* **Keystrokes**: `Ctrl+w =`
* **Practice Block**:
```text
Split set 26: Equalize layouts.
```

## Block 26.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Yank this word directly into register `r` using `"ryiw`.
* **Keystrokes**: `"ryiw`
* **Practice Block**:
```text
token_value_26
```
* **Expected Outcome**:
```text
token_value_26
```

## Block 26.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Jump to the previous diagnostic warning or error in the file using `[d` (LSP).
* **Keystrokes**: `[d`
* **Practice Block**:
```text
def run_job_26():
    raise ValueError('error_26')
```

## Block 26.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines except those containing `KEEP_THIS_26` using `:v/pattern/d`.
* **Keystrokes**: `:v/KEEP_THIS_26/d`
* **Practice Block**:
```text
discard_line_26
KEEP_THIS_26
discard_other_26
```
* **Expected Outcome**:
```text
KEEP_THIS_26
```

---

# Block 27: Exercise Set 27

## Block 27.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump instantly to the end of this configuration line using `$`.
* **Keystrokes**: `$`
* **Practice Block**:
```text
// Config path: /etc/systemd/system/service_27.service
```

## Block 27.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete from the comment start to the end of the line using `D`.
* **Keystrokes**: `f-, D`
* **Practice Block**:
```text
local debug_27 = true -- remove all comments from here to end
```
* **Expected Outcome**: `local debug_27 = true `

## Block 27.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Join these two lines into one using `J`.
* **Keystrokes**: `J`
* **Practice Block**:
```text
Joined_string_a_27
Joined_string_b_27
```
* **Expected Outcome**:
```text
Joined_string_a_27 Joined_string_b_27
```

## Block 27.4: Text Objects (Diff: 4/10)
* **Goal**: Change the inner content of the HTML tag using `cit` to 'New Content'.
* **Keystrokes**: `citNew Content`
* **Practice Block**:
```text
<div id='tag_27'>Old Content Here</div>
```
* **Expected Outcome**: `<div id='tag_27'>New Content</div>`

## Block 27.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select all lines using Visual Line mode `V` and indent them once using `>`.
* **Keystrokes**: `V, select down, >`
* **Practice Block**:
```text
code_block_a_27
  code_block_b_27
  code_block_c_27
```
* **Expected Outcome**:
```text
  code_block_a_27
    code_block_b_27
    code_block_c_27
```

## Block 27.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Replace the prefix 'prefix_27' starting at the word boundary with 'postfix_27'.
* **Keystrokes**: `:s/\<prefix_27/postfix_27/g`
* **Practice Block**:
```text
prefix_27_var = prefix_27_data;
```
* **Expected Outcome**: `postfix_27_var = postfix_27_data;`

## Block 27.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Practice jumping focus between active splits.
* **Keystrokes**: `Ctrl+w h/j/k/l`
* **Practice Block**:
```text
Split set 27: Navigate windows.
```

## Block 27.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Paste the previously yanked text from register `r` at the cursor position.
* **Keystrokes**: `"rp`
* **Practice Block**:
```text
element_27
```
* **Expected Outcome**:
```text
element_27
```

## Block 27.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover on the module name and jump to its definition file using `gd` (LSP).
* **Keystrokes**: `gd`
* **Practice Block**:
```text
local loader_27 = require('module')
```

## Block 27.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Sort the lines alphabetically using the `:sort` command.
* **Keystrokes**: `:sort`
* **Practice Block**:
```text
Banana_27
Apple_27
Cherry_27
```
* **Expected Outcome**:
```text
Apple_27
Banana_27
Cherry_27
```

---

# Block 28: Exercise Set 28

## Block 28.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump past the leading whitespace to the first character of code using `^`.
* **Keystrokes**: `^`
* **Practice Block**:
```text
            local local_config_28 = {}
```

## Block 28.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Use character replacement `r` to fix the typo 'xyz' by replacing 'z' with 'x'.
* **Keystrokes**: `Fz, rx`
* **Practice Block**:
```text
let query_28 = 'SELECT * FROM table_name_typo_xyz';
```
* **Expected Outcome**: `let query_28 = 'SELECT * FROM table_name_typo_xyx';`

## Block 28.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Append a semicolon at the end of the line using `A`.
* **Keystrokes**: `A;`
* **Practice Block**:
```text
const val_28 = 140
```
* **Expected Outcome**:
```text
const val_28 = 140;
```

## Block 28.4: Text Objects (Diff: 4/10)
* **Goal**: Delete the code inside the curly braces using `di{`.
* **Keystrokes**: `di{`
* **Practice Block**:
```text
if (err) { return log_error_28() }
```
* **Expected Outcome**: `if (err) {}`

## Block 28.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the first character of all three lines using `Ctrl+v`, insert `// ` at the beginning.
* **Keystrokes**: `Ctrl+v, select down, I// `
* **Practice Block**:
```text
line1_28
line2_28
line3_28
```
* **Expected Outcome**:
```text
// line1_28
// line2_28
// line3_28
```

## Block 28.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute all occurrences of 'temp' with 'active' on this line.
* **Keystrokes**: `:s/temp/active/g`
* **Practice Block**:
```text
val_28_temp = val_28_temp * val_28_temp;
```
* **Expected Outcome**: `val_28_active = val_28_active * val_28_active;`

## Block 28.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a horizontal window split.
* **Keystrokes**: `<Space> -`
* **Practice Block**:
```text
Split set 28: Horizontal Split practice.
```

## Block 28.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Record a macro 'q' on line 1 to wrap it in single quotes, then repeat it on line 2.
* **Keystrokes**: `qq, I'<Esc>, A'<Esc>, q, down, @q`
* **Practice Block**:
```text
item_a_28
item_b_28
item_c_28
```
* **Expected Outcome**:
```text
'item_a_28'
'item_b_28'
item_c_28
```

## Block 28.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Position cursor on `EventHandler_28` and rename it using `<Space> cr` (LSP).
* **Keystrokes**: `<Space> cr`
* **Practice Block**:
```text
class EventHandler_28:
    def register_28(self):
        pass
```

## Block 28.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines containing `# COMMENT_28` globally using `:g/pattern/d`.
* **Keystrokes**: `:g/COMMENT_28/d`
* **Practice Block**:
```text
line1
# COMMENT_28
line2
# COMMENT_28
line3
```
* **Expected Outcome**:
```text
line1
line2
line3
```

---

# Block 29: Exercise Set 29

## Block 29.1: Line Navigation (Diff: 1/10)
* **Goal**: Place the cursor on the opening bracket '[' and press `%` to jump to ']'.
* **Keystrokes**: `%`
* **Practice Block**:
```text
app_initializer_29[param_a, param_b, param_c]
```

## Block 29.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Find the word 'delete_me_' and delete it using `dw`.
* **Keystrokes**: `fde, dw`
* **Practice Block**:
```text
const bad_value_29 = 'delete_me_redundant_word_keep_this';
```
* **Expected Outcome**: `const bad_value_29 = 'redundant_word_keep_this';`

## Block 29.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Insert double slashes `// ` at the start of the line using `I`.
* **Keystrokes**: `I// `
* **Practice Block**:
```text
this_line_29_needs_comment
```
* **Expected Outcome**:
```text
// this_line_29_needs_comment
```

## Block 29.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside single quotes inside brackets using `ci'` to 'value'.
* **Keystrokes**: `f', ci'value`
* **Practice Block**:
```text
let list_29 = [1, 2, 'replace_me', 4];
```
* **Expected Outcome**: `let list_29 = [1, 2, 'value', 4];`

## Block 29.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the block, press `$`, and append ` = true` to all lines using `A`.
* **Keystrokes**: `Ctrl+v, select down, $, A = true`
* **Practice Block**:
```text
config_a_29
config_b_29
config_c_29
```
* **Expected Outcome**:
```text
config_a_29 = true
config_b_29 = true
config_c_29 = true
```

## Block 29.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Swap the variables on the left and right of the '=' sign using capture groups.
* **Keystrokes**: `:s/\(\w\+\) = \(\w\+\)/\2 = \1/`
* **Practice Block**:
```text
left_29 = right_29
```
* **Expected Outcome**: `right_29 = left_29`

## Block 29.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a vertical window split.
* **Keystrokes**: `<Space> |`
* **Practice Block**:
```text
Split set 29: Vertical Split practice.
```

## Block 29.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Mark line 1 with `ma`, move cursor down to line 3, and jump back to mark `a` using `'a`.
* **Keystrokes**: `ma, edit line 1, 'a`
* **Practice Block**:
```text
const key_29 = 'secret';
// Edit below here

// paste target
```
* **Expected Outcome**:
```text
const key_29 = 'secret';
// Edit below here

// paste target
```

## Block 29.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover over the library name and display all its references project-wide using `gr` (LSP).
* **Keystrokes**: `gr`
* **Practice Block**:
```text
import sys
# References for library_29
```

## Block 29.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Prepend 'prefix_' to all lines in this file using `:%norm`.
* **Keystrokes**: `:%norm Iprefix_`
* **Practice Block**:
```text
raw_data_a_29
raw_data_b_29
raw_data_c_29
```
* **Expected Outcome**:
```text
prefix_raw_data_a_29
prefix_raw_data_b_29
prefix_raw_data_c_29
```

---

# Block 30: Exercise Set 30

## Block 30.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump directly to the first occurrence of the letter 'c' using `f`.
* **Keystrokes**: `fc`
* **Practice Block**:
```text
// In this python file, locate the character 'c' -> match_c_30.
```

## Block 30.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete the extra 's' in 'containss' using `x`.
* **Keystrokes**: `fss, x`
* **Practice Block**:
```text
# This comment containss a spelling mistake_30.
```
* **Expected Outcome**: `# This comment contains a spelling mistake_30.`

## Block 30.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Open a new line below using `o` and insert 'SubHeader_30'.
* **Keystrokes**: `oSubHeader_30`
* **Practice Block**:
```text
Header_30
```
* **Expected Outcome**:
```text
Header_30
SubHeader_30
```

## Block 30.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside the single quotes using `ci'` to '/usr/share/new_bin'.
* **Keystrokes**: `ci'/usr/share/new_bin`
* **Practice Block**:
```text
local path_30 = '/usr/local/old_bin';
```
* **Expected Outcome**: `local path_30 = '/usr/share/new_bin';`

## Block 30.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Use visual block mode to select the leading hash signs and delete them.
* **Keystrokes**: `Ctrl+v, select down, l, d`
* **Practice Block**:
```text
## header_1_30
## header_2_30
## header_3_30
```
* **Expected Outcome**:
```text
 header_1_30
 header_2_30
 header_3_30
```

## Block 30.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute 'debug_flag_30' (ignoring case) with 'active_flag' on the line.
* **Keystrokes**: `:s/debug_flag_30/active_flag/i`
* **Practice Block**:
```text
debug_flag_30 = DEBUG_FLAG_30;
```
* **Expected Outcome**: `active_flag = DEBUG_FLAG_30;`

## Block 30.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Resize split panes to equal size.
* **Keystrokes**: `Ctrl+w =`
* **Practice Block**:
```text
Split set 30: Equalize layouts.
```

## Block 30.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Yank this word directly into register `r` using `"ryiw`.
* **Keystrokes**: `"ryiw`
* **Practice Block**:
```text
token_value_30
```
* **Expected Outcome**:
```text
token_value_30
```

## Block 30.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Jump to the previous diagnostic warning or error in the file using `[d` (LSP).
* **Keystrokes**: `[d`
* **Practice Block**:
```text
def run_job_30():
    raise ValueError('error_30')
```

## Block 30.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines except those containing `KEEP_THIS_30` using `:v/pattern/d`.
* **Keystrokes**: `:v/KEEP_THIS_30/d`
* **Practice Block**:
```text
discard_line_30
KEEP_THIS_30
discard_other_30
```
* **Expected Outcome**:
```text
KEEP_THIS_30
```

---

# Block 31: Exercise Set 31

## Block 31.1: Line Navigation (Diff: 1/10)
* **Goal**: Use `w` to jump forward word by word to the word 'durian'.
* **Keystrokes**: `w`
* **Practice Block**:
```text
start_here -> skip_words -> jump_to_durian -> end_line.
```

## Block 31.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete from the comment start to the end of the line using `D`.
* **Keystrokes**: `f-, D`
* **Practice Block**:
```text
local debug_31 = true -- remove all comments from here to end
```
* **Expected Outcome**: `local debug_31 = true `

## Block 31.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Join these two lines into one using `J`.
* **Keystrokes**: `J`
* **Practice Block**:
```text
Joined_string_a_31
Joined_string_b_31
```
* **Expected Outcome**:
```text
Joined_string_a_31 Joined_string_b_31
```

## Block 31.4: Text Objects (Diff: 4/10)
* **Goal**: Delete all arguments inside the parentheses using `di(`.
* **Keystrokes**: `di(`
* **Practice Block**:
```text
run_processor_31(old_data, config_opts);
```
* **Expected Outcome**: `run_processor_31();`

## Block 31.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select all lines using Visual Line mode `V` and indent them once using `>`.
* **Keystrokes**: `V, select down, >`
* **Practice Block**:
```text
code_block_a_31
  code_block_b_31
  code_block_c_31
```
* **Expected Outcome**:
```text
  code_block_a_31
    code_block_b_31
    code_block_c_31
```

## Block 31.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Replace the prefix 'prefix_31' starting at the word boundary with 'postfix_31'.
* **Keystrokes**: `:s/\<prefix_31/postfix_31/g`
* **Practice Block**:
```text
prefix_31_var = prefix_31_data;
```
* **Expected Outcome**: `postfix_31_var = postfix_31_data;`

## Block 31.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Practice jumping focus between active splits.
* **Keystrokes**: `Ctrl+w h/j/k/l`
* **Practice Block**:
```text
Split set 31: Navigate windows.
```

## Block 31.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Paste the previously yanked text from register `r` at the cursor position.
* **Keystrokes**: `"rp`
* **Practice Block**:
```text
element_31
```
* **Expected Outcome**:
```text
element_31
```

## Block 31.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover on the module name and jump to its definition file using `gd` (LSP).
* **Keystrokes**: `gd`
* **Practice Block**:
```text
local loader_31 = require('module')
```

## Block 31.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Sort the lines alphabetically using the `:sort` command.
* **Keystrokes**: `:sort`
* **Practice Block**:
```text
Banana_31
Apple_31
Cherry_31
```
* **Expected Outcome**:
```text
Apple_31
Banana_31
Cherry_31
```

---

# Block 32: Exercise Set 32

## Block 32.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump instantly to the end of this configuration line using `$`.
* **Keystrokes**: `$`
* **Practice Block**:
```text
// Config path: /etc/systemd/system/service_32.service
```

## Block 32.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Use character replacement `r` to fix the typo 'xyz' by replacing 'z' with 'x'.
* **Keystrokes**: `Fz, rx`
* **Practice Block**:
```text
let query_32 = 'SELECT * FROM table_name_typo_xyz';
```
* **Expected Outcome**: `let query_32 = 'SELECT * FROM table_name_typo_xyx';`

## Block 32.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Append a semicolon at the end of the line using `A`.
* **Keystrokes**: `A;`
* **Practice Block**:
```text
const val_32 = 160
```
* **Expected Outcome**:
```text
const val_32 = 160;
```

## Block 32.4: Text Objects (Diff: 4/10)
* **Goal**: Change the inner content of the HTML tag using `cit` to 'New Content'.
* **Keystrokes**: `citNew Content`
* **Practice Block**:
```text
<div id='tag_32'>Old Content Here</div>
```
* **Expected Outcome**: `<div id='tag_32'>New Content</div>`

## Block 32.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the first character of all three lines using `Ctrl+v`, insert `// ` at the beginning.
* **Keystrokes**: `Ctrl+v, select down, I// `
* **Practice Block**:
```text
line1_32
line2_32
line3_32
```
* **Expected Outcome**:
```text
// line1_32
// line2_32
// line3_32
```

## Block 32.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute all occurrences of 'temp' with 'active' on this line.
* **Keystrokes**: `:s/temp/active/g`
* **Practice Block**:
```text
val_32_temp = val_32_temp * val_32_temp;
```
* **Expected Outcome**: `val_32_active = val_32_active * val_32_active;`

## Block 32.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a horizontal window split.
* **Keystrokes**: `<Space> -`
* **Practice Block**:
```text
Split set 32: Horizontal Split practice.
```

## Block 32.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Record a macro 'q' on line 1 to wrap it in single quotes, then repeat it on line 2.
* **Keystrokes**: `qq, I'<Esc>, A'<Esc>, q, down, @q`
* **Practice Block**:
```text
item_a_32
item_b_32
item_c_32
```
* **Expected Outcome**:
```text
'item_a_32'
'item_b_32'
item_c_32
```

## Block 32.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Position cursor on `EventHandler_32` and rename it using `<Space> cr` (LSP).
* **Keystrokes**: `<Space> cr`
* **Practice Block**:
```text
class EventHandler_32:
    def register_32(self):
        pass
```

## Block 32.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines containing `# COMMENT_32` globally using `:g/pattern/d`.
* **Keystrokes**: `:g/COMMENT_32/d`
* **Practice Block**:
```text
line1
# COMMENT_32
line2
# COMMENT_32
line3
```
* **Expected Outcome**:
```text
line1
line2
line3
```

---

# Block 33: Exercise Set 33

## Block 33.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump past the leading whitespace to the first character of code using `^`.
* **Keystrokes**: `^`
* **Practice Block**:
```text
            local local_config_33 = {}
```

## Block 33.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Find the word 'delete_me_' and delete it using `dw`.
* **Keystrokes**: `fde, dw`
* **Practice Block**:
```text
const bad_value_33 = 'delete_me_redundant_word_keep_this';
```
* **Expected Outcome**: `const bad_value_33 = 'redundant_word_keep_this';`

## Block 33.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Insert double slashes `// ` at the start of the line using `I`.
* **Keystrokes**: `I// `
* **Practice Block**:
```text
this_line_33_needs_comment
```
* **Expected Outcome**:
```text
// this_line_33_needs_comment
```

## Block 33.4: Text Objects (Diff: 4/10)
* **Goal**: Delete the code inside the curly braces using `di{`.
* **Keystrokes**: `di{`
* **Practice Block**:
```text
if (err) { return log_error_33() }
```
* **Expected Outcome**: `if (err) {}`

## Block 33.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the block, press `$`, and append ` = true` to all lines using `A`.
* **Keystrokes**: `Ctrl+v, select down, $, A = true`
* **Practice Block**:
```text
config_a_33
config_b_33
config_c_33
```
* **Expected Outcome**:
```text
config_a_33 = true
config_b_33 = true
config_c_33 = true
```

## Block 33.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Swap the variables on the left and right of the '=' sign using capture groups.
* **Keystrokes**: `:s/\(\w\+\) = \(\w\+\)/\2 = \1/`
* **Practice Block**:
```text
left_33 = right_33
```
* **Expected Outcome**: `right_33 = left_33`

## Block 33.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a vertical window split.
* **Keystrokes**: `<Space> |`
* **Practice Block**:
```text
Split set 33: Vertical Split practice.
```

## Block 33.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Mark line 1 with `ma`, move cursor down to line 3, and jump back to mark `a` using `'a`.
* **Keystrokes**: `ma, edit line 1, 'a`
* **Practice Block**:
```text
const key_33 = 'secret';
// Edit below here

// paste target
```
* **Expected Outcome**:
```text
const key_33 = 'secret';
// Edit below here

// paste target
```

## Block 33.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover over the library name and display all its references project-wide using `gr` (LSP).
* **Keystrokes**: `gr`
* **Practice Block**:
```text
import sys
# References for library_33
```

## Block 33.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Prepend 'prefix_' to all lines in this file using `:%norm`.
* **Keystrokes**: `:%norm Iprefix_`
* **Practice Block**:
```text
raw_data_a_33
raw_data_b_33
raw_data_c_33
```
* **Expected Outcome**:
```text
prefix_raw_data_a_33
prefix_raw_data_b_33
prefix_raw_data_c_33
```

---

# Block 34: Exercise Set 34

## Block 34.1: Line Navigation (Diff: 1/10)
* **Goal**: Place the cursor on the opening bracket '{' and press `%` to jump to '}'.
* **Keystrokes**: `%`
* **Practice Block**:
```text
app_initializer_34{param_a, param_b, param_c}
```

## Block 34.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete the extra 's' in 'containss' using `x`.
* **Keystrokes**: `fss, x`
* **Practice Block**:
```text
# This comment containss a spelling mistake_34.
```
* **Expected Outcome**: `# This comment contains a spelling mistake_34.`

## Block 34.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Open a new line below using `o` and insert 'SubHeader_34'.
* **Keystrokes**: `oSubHeader_34`
* **Practice Block**:
```text
Header_34
```
* **Expected Outcome**:
```text
Header_34
SubHeader_34
```

## Block 34.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside single quotes inside brackets using `ci'` to 'value'.
* **Keystrokes**: `f', ci'value`
* **Practice Block**:
```text
let list_34 = [1, 2, 'replace_me', 4];
```
* **Expected Outcome**: `let list_34 = [1, 2, 'value', 4];`

## Block 34.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Use visual block mode to select the leading hash signs and delete them.
* **Keystrokes**: `Ctrl+v, select down, l, d`
* **Practice Block**:
```text
## header_1_34
## header_2_34
## header_3_34
```
* **Expected Outcome**:
```text
 header_1_34
 header_2_34
 header_3_34
```

## Block 34.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute 'debug_flag_34' (ignoring case) with 'active_flag' on the line.
* **Keystrokes**: `:s/debug_flag_34/active_flag/i`
* **Practice Block**:
```text
debug_flag_34 = DEBUG_FLAG_34;
```
* **Expected Outcome**: `active_flag = DEBUG_FLAG_34;`

## Block 34.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Resize split panes to equal size.
* **Keystrokes**: `Ctrl+w =`
* **Practice Block**:
```text
Split set 34: Equalize layouts.
```

## Block 34.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Yank this word directly into register `r` using `"ryiw`.
* **Keystrokes**: `"ryiw`
* **Practice Block**:
```text
token_value_34
```
* **Expected Outcome**:
```text
token_value_34
```

## Block 34.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Jump to the previous diagnostic warning or error in the file using `[d` (LSP).
* **Keystrokes**: `[d`
* **Practice Block**:
```text
def run_job_34():
    raise ValueError('error_34')
```

## Block 34.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines except those containing `KEEP_THIS_34` using `:v/pattern/d`.
* **Keystrokes**: `:v/KEEP_THIS_34/d`
* **Practice Block**:
```text
discard_line_34
KEEP_THIS_34
discard_other_34
```
* **Expected Outcome**:
```text
KEEP_THIS_34
```

---

# Block 35: Exercise Set 35

## Block 35.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump directly to the first occurrence of the letter 'l' using `f`.
* **Keystrokes**: `fl`
* **Practice Block**:
```text
// In this sql file, locate the character 'l' -> match_l_35.
```

## Block 35.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete from the comment start to the end of the line using `D`.
* **Keystrokes**: `f-, D`
* **Practice Block**:
```text
local debug_35 = true -- remove all comments from here to end
```
* **Expected Outcome**: `local debug_35 = true `

## Block 35.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Join these two lines into one using `J`.
* **Keystrokes**: `J`
* **Practice Block**:
```text
Joined_string_a_35
Joined_string_b_35
```
* **Expected Outcome**:
```text
Joined_string_a_35 Joined_string_b_35
```

## Block 35.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside the single quotes using `ci'` to '/usr/share/new_bin'.
* **Keystrokes**: `ci'/usr/share/new_bin`
* **Practice Block**:
```text
local path_35 = '/usr/local/old_bin';
```
* **Expected Outcome**: `local path_35 = '/usr/share/new_bin';`

## Block 35.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select all lines using Visual Line mode `V` and indent them once using `>`.
* **Keystrokes**: `V, select down, >`
* **Practice Block**:
```text
code_block_a_35
  code_block_b_35
  code_block_c_35
```
* **Expected Outcome**:
```text
  code_block_a_35
    code_block_b_35
    code_block_c_35
```

## Block 35.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Replace the prefix 'prefix_35' starting at the word boundary with 'postfix_35'.
* **Keystrokes**: `:s/\<prefix_35/postfix_35/g`
* **Practice Block**:
```text
prefix_35_var = prefix_35_data;
```
* **Expected Outcome**: `postfix_35_var = postfix_35_data;`

## Block 35.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Practice jumping focus between active splits.
* **Keystrokes**: `Ctrl+w h/j/k/l`
* **Practice Block**:
```text
Split set 35: Navigate windows.
```

## Block 35.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Paste the previously yanked text from register `r` at the cursor position.
* **Keystrokes**: `"rp`
* **Practice Block**:
```text
element_35
```
* **Expected Outcome**:
```text
element_35
```

## Block 35.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover on the module name and jump to its definition file using `gd` (LSP).
* **Keystrokes**: `gd`
* **Practice Block**:
```text
local loader_35 = require('module')
```

## Block 35.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Sort the lines alphabetically using the `:sort` command.
* **Keystrokes**: `:sort`
* **Practice Block**:
```text
Banana_35
Apple_35
Cherry_35
```
* **Expected Outcome**:
```text
Apple_35
Banana_35
Cherry_35
```

---

# Block 36: Exercise Set 36

## Block 36.1: Line Navigation (Diff: 1/10)
* **Goal**: Use `w` to jump forward word by word to the word 'cherry'.
* **Keystrokes**: `w`
* **Practice Block**:
```text
start_here -> skip_words -> jump_to_cherry -> end_line.
```

## Block 36.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Use character replacement `r` to fix the typo 'xyz' by replacing 'z' with 'x'.
* **Keystrokes**: `Fz, rx`
* **Practice Block**:
```text
let query_36 = 'SELECT * FROM table_name_typo_xyz';
```
* **Expected Outcome**: `let query_36 = 'SELECT * FROM table_name_typo_xyx';`

## Block 36.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Append a semicolon at the end of the line using `A`.
* **Keystrokes**: `A;`
* **Practice Block**:
```text
const val_36 = 180
```
* **Expected Outcome**:
```text
const val_36 = 180;
```

## Block 36.4: Text Objects (Diff: 4/10)
* **Goal**: Delete all arguments inside the parentheses using `di(`.
* **Keystrokes**: `di(`
* **Practice Block**:
```text
run_processor_36(old_data, config_opts);
```
* **Expected Outcome**: `run_processor_36();`

## Block 36.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the first character of all three lines using `Ctrl+v`, insert `// ` at the beginning.
* **Keystrokes**: `Ctrl+v, select down, I// `
* **Practice Block**:
```text
line1_36
line2_36
line3_36
```
* **Expected Outcome**:
```text
// line1_36
// line2_36
// line3_36
```

## Block 36.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute all occurrences of 'temp' with 'active' on this line.
* **Keystrokes**: `:s/temp/active/g`
* **Practice Block**:
```text
val_36_temp = val_36_temp * val_36_temp;
```
* **Expected Outcome**: `val_36_active = val_36_active * val_36_active;`

## Block 36.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a horizontal window split.
* **Keystrokes**: `<Space> -`
* **Practice Block**:
```text
Split set 36: Horizontal Split practice.
```

## Block 36.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Record a macro 'q' on line 1 to wrap it in single quotes, then repeat it on line 2.
* **Keystrokes**: `qq, I'<Esc>, A'<Esc>, q, down, @q`
* **Practice Block**:
```text
item_a_36
item_b_36
item_c_36
```
* **Expected Outcome**:
```text
'item_a_36'
'item_b_36'
item_c_36
```

## Block 36.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Position cursor on `EventHandler_36` and rename it using `<Space> cr` (LSP).
* **Keystrokes**: `<Space> cr`
* **Practice Block**:
```text
class EventHandler_36:
    def register_36(self):
        pass
```

## Block 36.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines containing `# COMMENT_36` globally using `:g/pattern/d`.
* **Keystrokes**: `:g/COMMENT_36/d`
* **Practice Block**:
```text
line1
# COMMENT_36
line2
# COMMENT_36
line3
```
* **Expected Outcome**:
```text
line1
line2
line3
```

---

# Block 37: Exercise Set 37

## Block 37.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump instantly to the end of this configuration line using `$`.
* **Keystrokes**: `$`
* **Practice Block**:
```text
// Config path: /etc/systemd/system/service_37.service
```

## Block 37.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Find the word 'delete_me_' and delete it using `dw`.
* **Keystrokes**: `fde, dw`
* **Practice Block**:
```text
const bad_value_37 = 'delete_me_redundant_word_keep_this';
```
* **Expected Outcome**: `const bad_value_37 = 'redundant_word_keep_this';`

## Block 37.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Insert double slashes `// ` at the start of the line using `I`.
* **Keystrokes**: `I// `
* **Practice Block**:
```text
this_line_37_needs_comment
```
* **Expected Outcome**:
```text
// this_line_37_needs_comment
```

## Block 37.4: Text Objects (Diff: 4/10)
* **Goal**: Change the inner content of the HTML tag using `cit` to 'New Content'.
* **Keystrokes**: `citNew Content`
* **Practice Block**:
```text
<div id='tag_37'>Old Content Here</div>
```
* **Expected Outcome**: `<div id='tag_37'>New Content</div>`

## Block 37.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the block, press `$`, and append ` = true` to all lines using `A`.
* **Keystrokes**: `Ctrl+v, select down, $, A = true`
* **Practice Block**:
```text
config_a_37
config_b_37
config_c_37
```
* **Expected Outcome**:
```text
config_a_37 = true
config_b_37 = true
config_c_37 = true
```

## Block 37.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Swap the variables on the left and right of the '=' sign using capture groups.
* **Keystrokes**: `:s/\(\w\+\) = \(\w\+\)/\2 = \1/`
* **Practice Block**:
```text
left_37 = right_37
```
* **Expected Outcome**: `right_37 = left_37`

## Block 37.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a vertical window split.
* **Keystrokes**: `<Space> |`
* **Practice Block**:
```text
Split set 37: Vertical Split practice.
```

## Block 37.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Mark line 1 with `ma`, move cursor down to line 3, and jump back to mark `a` using `'a`.
* **Keystrokes**: `ma, edit line 1, 'a`
* **Practice Block**:
```text
const key_37 = 'secret';
// Edit below here

// paste target
```
* **Expected Outcome**:
```text
const key_37 = 'secret';
// Edit below here

// paste target
```

## Block 37.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover over the library name and display all its references project-wide using `gr` (LSP).
* **Keystrokes**: `gr`
* **Practice Block**:
```text
import sys
# References for library_37
```

## Block 37.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Prepend 'prefix_' to all lines in this file using `:%norm`.
* **Keystrokes**: `:%norm Iprefix_`
* **Practice Block**:
```text
raw_data_a_37
raw_data_b_37
raw_data_c_37
```
* **Expected Outcome**:
```text
prefix_raw_data_a_37
prefix_raw_data_b_37
prefix_raw_data_c_37
```

---

# Block 38: Exercise Set 38

## Block 38.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump past the leading whitespace to the first character of code using `^`.
* **Keystrokes**: `^`
* **Practice Block**:
```text
            local local_config_38 = {}
```

## Block 38.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete the extra 's' in 'containss' using `x`.
* **Keystrokes**: `fss, x`
* **Practice Block**:
```text
# This comment containss a spelling mistake_38.
```
* **Expected Outcome**: `# This comment contains a spelling mistake_38.`

## Block 38.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Open a new line below using `o` and insert 'SubHeader_38'.
* **Keystrokes**: `oSubHeader_38`
* **Practice Block**:
```text
Header_38
```
* **Expected Outcome**:
```text
Header_38
SubHeader_38
```

## Block 38.4: Text Objects (Diff: 4/10)
* **Goal**: Delete the code inside the curly braces using `di{`.
* **Keystrokes**: `di{`
* **Practice Block**:
```text
if (err) { return log_error_38() }
```
* **Expected Outcome**: `if (err) {}`

## Block 38.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Use visual block mode to select the leading hash signs and delete them.
* **Keystrokes**: `Ctrl+v, select down, l, d`
* **Practice Block**:
```text
## header_1_38
## header_2_38
## header_3_38
```
* **Expected Outcome**:
```text
 header_1_38
 header_2_38
 header_3_38
```

## Block 38.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute 'debug_flag_38' (ignoring case) with 'active_flag' on the line.
* **Keystrokes**: `:s/debug_flag_38/active_flag/i`
* **Practice Block**:
```text
debug_flag_38 = DEBUG_FLAG_38;
```
* **Expected Outcome**: `active_flag = DEBUG_FLAG_38;`

## Block 38.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Resize split panes to equal size.
* **Keystrokes**: `Ctrl+w =`
* **Practice Block**:
```text
Split set 38: Equalize layouts.
```

## Block 38.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Yank this word directly into register `r` using `"ryiw`.
* **Keystrokes**: `"ryiw`
* **Practice Block**:
```text
token_value_38
```
* **Expected Outcome**:
```text
token_value_38
```

## Block 38.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Jump to the previous diagnostic warning or error in the file using `[d` (LSP).
* **Keystrokes**: `[d`
* **Practice Block**:
```text
def run_job_38():
    raise ValueError('error_38')
```

## Block 38.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines except those containing `KEEP_THIS_38` using `:v/pattern/d`.
* **Keystrokes**: `:v/KEEP_THIS_38/d`
* **Practice Block**:
```text
discard_line_38
KEEP_THIS_38
discard_other_38
```
* **Expected Outcome**:
```text
KEEP_THIS_38
```

---

# Block 39: Exercise Set 39

## Block 39.1: Line Navigation (Diff: 1/10)
* **Goal**: Place the cursor on the opening bracket '(' and press `%` to jump to ')'.
* **Keystrokes**: `%`
* **Practice Block**:
```text
app_initializer_39(param_a, param_b, param_c)
```

## Block 39.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete from the comment start to the end of the line using `D`.
* **Keystrokes**: `f-, D`
* **Practice Block**:
```text
local debug_39 = true -- remove all comments from here to end
```
* **Expected Outcome**: `local debug_39 = true `

## Block 39.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Join these two lines into one using `J`.
* **Keystrokes**: `J`
* **Practice Block**:
```text
Joined_string_a_39
Joined_string_b_39
```
* **Expected Outcome**:
```text
Joined_string_a_39 Joined_string_b_39
```

## Block 39.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside single quotes inside brackets using `ci'` to 'value'.
* **Keystrokes**: `f', ci'value`
* **Practice Block**:
```text
let list_39 = [1, 2, 'replace_me', 4];
```
* **Expected Outcome**: `let list_39 = [1, 2, 'value', 4];`

## Block 39.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select all lines using Visual Line mode `V` and indent them once using `>`.
* **Keystrokes**: `V, select down, >`
* **Practice Block**:
```text
code_block_a_39
  code_block_b_39
  code_block_c_39
```
* **Expected Outcome**:
```text
  code_block_a_39
    code_block_b_39
    code_block_c_39
```

## Block 39.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Replace the prefix 'prefix_39' starting at the word boundary with 'postfix_39'.
* **Keystrokes**: `:s/\<prefix_39/postfix_39/g`
* **Practice Block**:
```text
prefix_39_var = prefix_39_data;
```
* **Expected Outcome**: `postfix_39_var = postfix_39_data;`

## Block 39.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Practice jumping focus between active splits.
* **Keystrokes**: `Ctrl+w h/j/k/l`
* **Practice Block**:
```text
Split set 39: Navigate windows.
```

## Block 39.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Paste the previously yanked text from register `r` at the cursor position.
* **Keystrokes**: `"rp`
* **Practice Block**:
```text
element_39
```
* **Expected Outcome**:
```text
element_39
```

## Block 39.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover on the module name and jump to its definition file using `gd` (LSP).
* **Keystrokes**: `gd`
* **Practice Block**:
```text
local loader_39 = require('module')
```

## Block 39.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Sort the lines alphabetically using the `:sort` command.
* **Keystrokes**: `:sort`
* **Practice Block**:
```text
Banana_39
Apple_39
Cherry_39
```
* **Expected Outcome**:
```text
Apple_39
Banana_39
Cherry_39
```

---

# Block 40: Exercise Set 40

## Block 40.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump directly to the first occurrence of the letter 'u' using `f`.
* **Keystrokes**: `fu`
* **Practice Block**:
```text
// In this python file, locate the character 'u' -> match_u_40.
```

## Block 40.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Use character replacement `r` to fix the typo 'xyz' by replacing 'z' with 'x'.
* **Keystrokes**: `Fz, rx`
* **Practice Block**:
```text
let query_40 = 'SELECT * FROM table_name_typo_xyz';
```
* **Expected Outcome**: `let query_40 = 'SELECT * FROM table_name_typo_xyx';`

## Block 40.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Append a semicolon at the end of the line using `A`.
* **Keystrokes**: `A;`
* **Practice Block**:
```text
const val_40 = 200
```
* **Expected Outcome**:
```text
const val_40 = 200;
```

## Block 40.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside the single quotes using `ci'` to '/usr/share/new_bin'.
* **Keystrokes**: `ci'/usr/share/new_bin`
* **Practice Block**:
```text
local path_40 = '/usr/local/old_bin';
```
* **Expected Outcome**: `local path_40 = '/usr/share/new_bin';`

## Block 40.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the first character of all three lines using `Ctrl+v`, insert `// ` at the beginning.
* **Keystrokes**: `Ctrl+v, select down, I// `
* **Practice Block**:
```text
line1_40
line2_40
line3_40
```
* **Expected Outcome**:
```text
// line1_40
// line2_40
// line3_40
```

## Block 40.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute all occurrences of 'temp' with 'active' on this line.
* **Keystrokes**: `:s/temp/active/g`
* **Practice Block**:
```text
val_40_temp = val_40_temp * val_40_temp;
```
* **Expected Outcome**: `val_40_active = val_40_active * val_40_active;`

## Block 40.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a horizontal window split.
* **Keystrokes**: `<Space> -`
* **Practice Block**:
```text
Split set 40: Horizontal Split practice.
```

## Block 40.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Record a macro 'q' on line 1 to wrap it in single quotes, then repeat it on line 2.
* **Keystrokes**: `qq, I'<Esc>, A'<Esc>, q, down, @q`
* **Practice Block**:
```text
item_a_40
item_b_40
item_c_40
```
* **Expected Outcome**:
```text
'item_a_40'
'item_b_40'
item_c_40
```

## Block 40.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Position cursor on `EventHandler_40` and rename it using `<Space> cr` (LSP).
* **Keystrokes**: `<Space> cr`
* **Practice Block**:
```text
class EventHandler_40:
    def register_40(self):
        pass
```

## Block 40.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines containing `# COMMENT_40` globally using `:g/pattern/d`.
* **Keystrokes**: `:g/COMMENT_40/d`
* **Practice Block**:
```text
line1
# COMMENT_40
line2
# COMMENT_40
line3
```
* **Expected Outcome**:
```text
line1
line2
line3
```

---

# Block 41: Exercise Set 41

## Block 41.1: Line Navigation (Diff: 1/10)
* **Goal**: Use `w` to jump forward word by word to the word 'mango'.
* **Keystrokes**: `w`
* **Practice Block**:
```text
start_here -> skip_words -> jump_to_mango -> end_line.
```

## Block 41.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Find the word 'delete_me_' and delete it using `dw`.
* **Keystrokes**: `fde, dw`
* **Practice Block**:
```text
const bad_value_41 = 'delete_me_redundant_word_keep_this';
```
* **Expected Outcome**: `const bad_value_41 = 'redundant_word_keep_this';`

## Block 41.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Insert double slashes `// ` at the start of the line using `I`.
* **Keystrokes**: `I// `
* **Practice Block**:
```text
this_line_41_needs_comment
```
* **Expected Outcome**:
```text
// this_line_41_needs_comment
```

## Block 41.4: Text Objects (Diff: 4/10)
* **Goal**: Delete all arguments inside the parentheses using `di(`.
* **Keystrokes**: `di(`
* **Practice Block**:
```text
run_processor_41(old_data, config_opts);
```
* **Expected Outcome**: `run_processor_41();`

## Block 41.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the block, press `$`, and append ` = true` to all lines using `A`.
* **Keystrokes**: `Ctrl+v, select down, $, A = true`
* **Practice Block**:
```text
config_a_41
config_b_41
config_c_41
```
* **Expected Outcome**:
```text
config_a_41 = true
config_b_41 = true
config_c_41 = true
```

## Block 41.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Swap the variables on the left and right of the '=' sign using capture groups.
* **Keystrokes**: `:s/\(\w\+\) = \(\w\+\)/\2 = \1/`
* **Practice Block**:
```text
left_41 = right_41
```
* **Expected Outcome**: `right_41 = left_41`

## Block 41.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a vertical window split.
* **Keystrokes**: `<Space> |`
* **Practice Block**:
```text
Split set 41: Vertical Split practice.
```

## Block 41.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Mark line 1 with `ma`, move cursor down to line 3, and jump back to mark `a` using `'a`.
* **Keystrokes**: `ma, edit line 1, 'a`
* **Practice Block**:
```text
const key_41 = 'secret';
// Edit below here

// paste target
```
* **Expected Outcome**:
```text
const key_41 = 'secret';
// Edit below here

// paste target
```

## Block 41.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover over the library name and display all its references project-wide using `gr` (LSP).
* **Keystrokes**: `gr`
* **Practice Block**:
```text
import sys
# References for library_41
```

## Block 41.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Prepend 'prefix_' to all lines in this file using `:%norm`.
* **Keystrokes**: `:%norm Iprefix_`
* **Practice Block**:
```text
raw_data_a_41
raw_data_b_41
raw_data_c_41
```
* **Expected Outcome**:
```text
prefix_raw_data_a_41
prefix_raw_data_b_41
prefix_raw_data_c_41
```

---

# Block 42: Exercise Set 42

## Block 42.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump instantly to the end of this configuration line using `$`.
* **Keystrokes**: `$`
* **Practice Block**:
```text
// Config path: /etc/systemd/system/service_42.service
```

## Block 42.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete the extra 's' in 'containss' using `x`.
* **Keystrokes**: `fss, x`
* **Practice Block**:
```text
# This comment containss a spelling mistake_42.
```
* **Expected Outcome**: `# This comment contains a spelling mistake_42.`

## Block 42.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Open a new line below using `o` and insert 'SubHeader_42'.
* **Keystrokes**: `oSubHeader_42`
* **Practice Block**:
```text
Header_42
```
* **Expected Outcome**:
```text
Header_42
SubHeader_42
```

## Block 42.4: Text Objects (Diff: 4/10)
* **Goal**: Change the inner content of the HTML tag using `cit` to 'New Content'.
* **Keystrokes**: `citNew Content`
* **Practice Block**:
```text
<div id='tag_42'>Old Content Here</div>
```
* **Expected Outcome**: `<div id='tag_42'>New Content</div>`

## Block 42.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Use visual block mode to select the leading hash signs and delete them.
* **Keystrokes**: `Ctrl+v, select down, l, d`
* **Practice Block**:
```text
## header_1_42
## header_2_42
## header_3_42
```
* **Expected Outcome**:
```text
 header_1_42
 header_2_42
 header_3_42
```

## Block 42.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute 'debug_flag_42' (ignoring case) with 'active_flag' on the line.
* **Keystrokes**: `:s/debug_flag_42/active_flag/i`
* **Practice Block**:
```text
debug_flag_42 = DEBUG_FLAG_42;
```
* **Expected Outcome**: `active_flag = DEBUG_FLAG_42;`

## Block 42.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Resize split panes to equal size.
* **Keystrokes**: `Ctrl+w =`
* **Practice Block**:
```text
Split set 42: Equalize layouts.
```

## Block 42.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Yank this word directly into register `r` using `"ryiw`.
* **Keystrokes**: `"ryiw`
* **Practice Block**:
```text
token_value_42
```
* **Expected Outcome**:
```text
token_value_42
```

## Block 42.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Jump to the previous diagnostic warning or error in the file using `[d` (LSP).
* **Keystrokes**: `[d`
* **Practice Block**:
```text
def run_job_42():
    raise ValueError('error_42')
```

## Block 42.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines except those containing `KEEP_THIS_42` using `:v/pattern/d`.
* **Keystrokes**: `:v/KEEP_THIS_42/d`
* **Practice Block**:
```text
discard_line_42
KEEP_THIS_42
discard_other_42
```
* **Expected Outcome**:
```text
KEEP_THIS_42
```

---

# Block 43: Exercise Set 43

## Block 43.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump past the leading whitespace to the first character of code using `^`.
* **Keystrokes**: `^`
* **Practice Block**:
```text
            local local_config_43 = {}
```

## Block 43.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete from the comment start to the end of the line using `D`.
* **Keystrokes**: `f-, D`
* **Practice Block**:
```text
local debug_43 = true -- remove all comments from here to end
```
* **Expected Outcome**: `local debug_43 = true `

## Block 43.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Join these two lines into one using `J`.
* **Keystrokes**: `J`
* **Practice Block**:
```text
Joined_string_a_43
Joined_string_b_43
```
* **Expected Outcome**:
```text
Joined_string_a_43 Joined_string_b_43
```

## Block 43.4: Text Objects (Diff: 4/10)
* **Goal**: Delete the code inside the curly braces using `di{`.
* **Keystrokes**: `di{`
* **Practice Block**:
```text
if (err) { return log_error_43() }
```
* **Expected Outcome**: `if (err) {}`

## Block 43.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select all lines using Visual Line mode `V` and indent them once using `>`.
* **Keystrokes**: `V, select down, >`
* **Practice Block**:
```text
code_block_a_43
  code_block_b_43
  code_block_c_43
```
* **Expected Outcome**:
```text
  code_block_a_43
    code_block_b_43
    code_block_c_43
```

## Block 43.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Replace the prefix 'prefix_43' starting at the word boundary with 'postfix_43'.
* **Keystrokes**: `:s/\<prefix_43/postfix_43/g`
* **Practice Block**:
```text
prefix_43_var = prefix_43_data;
```
* **Expected Outcome**: `postfix_43_var = postfix_43_data;`

## Block 43.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Practice jumping focus between active splits.
* **Keystrokes**: `Ctrl+w h/j/k/l`
* **Practice Block**:
```text
Split set 43: Navigate windows.
```

## Block 43.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Paste the previously yanked text from register `r` at the cursor position.
* **Keystrokes**: `"rp`
* **Practice Block**:
```text
element_43
```
* **Expected Outcome**:
```text
element_43
```

## Block 43.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover on the module name and jump to its definition file using `gd` (LSP).
* **Keystrokes**: `gd`
* **Practice Block**:
```text
local loader_43 = require('module')
```

## Block 43.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Sort the lines alphabetically using the `:sort` command.
* **Keystrokes**: `:sort`
* **Practice Block**:
```text
Banana_43
Apple_43
Cherry_43
```
* **Expected Outcome**:
```text
Apple_43
Banana_43
Cherry_43
```

---

# Block 44: Exercise Set 44

## Block 44.1: Line Navigation (Diff: 1/10)
* **Goal**: Place the cursor on the opening bracket '[' and press `%` to jump to ']'.
* **Keystrokes**: `%`
* **Practice Block**:
```text
app_initializer_44[param_a, param_b, param_c]
```

## Block 44.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Use character replacement `r` to fix the typo 'xyz' by replacing 'z' with 'x'.
* **Keystrokes**: `Fz, rx`
* **Practice Block**:
```text
let query_44 = 'SELECT * FROM table_name_typo_xyz';
```
* **Expected Outcome**: `let query_44 = 'SELECT * FROM table_name_typo_xyx';`

## Block 44.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Append a semicolon at the end of the line using `A`.
* **Keystrokes**: `A;`
* **Practice Block**:
```text
const val_44 = 220
```
* **Expected Outcome**:
```text
const val_44 = 220;
```

## Block 44.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside single quotes inside brackets using `ci'` to 'value'.
* **Keystrokes**: `f', ci'value`
* **Practice Block**:
```text
let list_44 = [1, 2, 'replace_me', 4];
```
* **Expected Outcome**: `let list_44 = [1, 2, 'value', 4];`

## Block 44.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the first character of all three lines using `Ctrl+v`, insert `// ` at the beginning.
* **Keystrokes**: `Ctrl+v, select down, I// `
* **Practice Block**:
```text
line1_44
line2_44
line3_44
```
* **Expected Outcome**:
```text
// line1_44
// line2_44
// line3_44
```

## Block 44.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute all occurrences of 'temp' with 'active' on this line.
* **Keystrokes**: `:s/temp/active/g`
* **Practice Block**:
```text
val_44_temp = val_44_temp * val_44_temp;
```
* **Expected Outcome**: `val_44_active = val_44_active * val_44_active;`

## Block 44.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a horizontal window split.
* **Keystrokes**: `<Space> -`
* **Practice Block**:
```text
Split set 44: Horizontal Split practice.
```

## Block 44.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Record a macro 'q' on line 1 to wrap it in single quotes, then repeat it on line 2.
* **Keystrokes**: `qq, I'<Esc>, A'<Esc>, q, down, @q`
* **Practice Block**:
```text
item_a_44
item_b_44
item_c_44
```
* **Expected Outcome**:
```text
'item_a_44'
'item_b_44'
item_c_44
```

## Block 44.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Position cursor on `EventHandler_44` and rename it using `<Space> cr` (LSP).
* **Keystrokes**: `<Space> cr`
* **Practice Block**:
```text
class EventHandler_44:
    def register_44(self):
        pass
```

## Block 44.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines containing `# COMMENT_44` globally using `:g/pattern/d`.
* **Keystrokes**: `:g/COMMENT_44/d`
* **Practice Block**:
```text
line1
# COMMENT_44
line2
# COMMENT_44
line3
```
* **Expected Outcome**:
```text
line1
line2
line3
```

---

# Block 45: Exercise Set 45

## Block 45.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump directly to the first occurrence of the letter 'd' using `f`.
* **Keystrokes**: `fd`
* **Practice Block**:
```text
// In this sql file, locate the character 'd' -> match_d_45.
```

## Block 45.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Find the word 'delete_me_' and delete it using `dw`.
* **Keystrokes**: `fde, dw`
* **Practice Block**:
```text
const bad_value_45 = 'delete_me_redundant_word_keep_this';
```
* **Expected Outcome**: `const bad_value_45 = 'redundant_word_keep_this';`

## Block 45.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Insert double slashes `// ` at the start of the line using `I`.
* **Keystrokes**: `I// `
* **Practice Block**:
```text
this_line_45_needs_comment
```
* **Expected Outcome**:
```text
// this_line_45_needs_comment
```

## Block 45.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside the single quotes using `ci'` to '/usr/share/new_bin'.
* **Keystrokes**: `ci'/usr/share/new_bin`
* **Practice Block**:
```text
local path_45 = '/usr/local/old_bin';
```
* **Expected Outcome**: `local path_45 = '/usr/share/new_bin';`

## Block 45.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the block, press `$`, and append ` = true` to all lines using `A`.
* **Keystrokes**: `Ctrl+v, select down, $, A = true`
* **Practice Block**:
```text
config_a_45
config_b_45
config_c_45
```
* **Expected Outcome**:
```text
config_a_45 = true
config_b_45 = true
config_c_45 = true
```

## Block 45.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Swap the variables on the left and right of the '=' sign using capture groups.
* **Keystrokes**: `:s/\(\w\+\) = \(\w\+\)/\2 = \1/`
* **Practice Block**:
```text
left_45 = right_45
```
* **Expected Outcome**: `right_45 = left_45`

## Block 45.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a vertical window split.
* **Keystrokes**: `<Space> |`
* **Practice Block**:
```text
Split set 45: Vertical Split practice.
```

## Block 45.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Mark line 1 with `ma`, move cursor down to line 3, and jump back to mark `a` using `'a`.
* **Keystrokes**: `ma, edit line 1, 'a`
* **Practice Block**:
```text
const key_45 = 'secret';
// Edit below here

// paste target
```
* **Expected Outcome**:
```text
const key_45 = 'secret';
// Edit below here

// paste target
```

## Block 45.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover over the library name and display all its references project-wide using `gr` (LSP).
* **Keystrokes**: `gr`
* **Practice Block**:
```text
import sys
# References for library_45
```

## Block 45.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Prepend 'prefix_' to all lines in this file using `:%norm`.
* **Keystrokes**: `:%norm Iprefix_`
* **Practice Block**:
```text
raw_data_a_45
raw_data_b_45
raw_data_c_45
```
* **Expected Outcome**:
```text
prefix_raw_data_a_45
prefix_raw_data_b_45
prefix_raw_data_c_45
```

---

# Block 46: Exercise Set 46

## Block 46.1: Line Navigation (Diff: 1/10)
* **Goal**: Use `w` to jump forward word by word to the word 'fig'.
* **Keystrokes**: `w`
* **Practice Block**:
```text
start_here -> skip_words -> jump_to_fig -> end_line.
```

## Block 46.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete the extra 's' in 'containss' using `x`.
* **Keystrokes**: `fss, x`
* **Practice Block**:
```text
# This comment containss a spelling mistake_46.
```
* **Expected Outcome**: `# This comment contains a spelling mistake_46.`

## Block 46.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Open a new line below using `o` and insert 'SubHeader_46'.
* **Keystrokes**: `oSubHeader_46`
* **Practice Block**:
```text
Header_46
```
* **Expected Outcome**:
```text
Header_46
SubHeader_46
```

## Block 46.4: Text Objects (Diff: 4/10)
* **Goal**: Delete all arguments inside the parentheses using `di(`.
* **Keystrokes**: `di(`
* **Practice Block**:
```text
run_processor_46(old_data, config_opts);
```
* **Expected Outcome**: `run_processor_46();`

## Block 46.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Use visual block mode to select the leading hash signs and delete them.
* **Keystrokes**: `Ctrl+v, select down, l, d`
* **Practice Block**:
```text
## header_1_46
## header_2_46
## header_3_46
```
* **Expected Outcome**:
```text
 header_1_46
 header_2_46
 header_3_46
```

## Block 46.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute 'debug_flag_46' (ignoring case) with 'active_flag' on the line.
* **Keystrokes**: `:s/debug_flag_46/active_flag/i`
* **Practice Block**:
```text
debug_flag_46 = DEBUG_FLAG_46;
```
* **Expected Outcome**: `active_flag = DEBUG_FLAG_46;`

## Block 46.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Resize split panes to equal size.
* **Keystrokes**: `Ctrl+w =`
* **Practice Block**:
```text
Split set 46: Equalize layouts.
```

## Block 46.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Yank this word directly into register `r` using `"ryiw`.
* **Keystrokes**: `"ryiw`
* **Practice Block**:
```text
token_value_46
```
* **Expected Outcome**:
```text
token_value_46
```

## Block 46.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Jump to the previous diagnostic warning or error in the file using `[d` (LSP).
* **Keystrokes**: `[d`
* **Practice Block**:
```text
def run_job_46():
    raise ValueError('error_46')
```

## Block 46.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines except those containing `KEEP_THIS_46` using `:v/pattern/d`.
* **Keystrokes**: `:v/KEEP_THIS_46/d`
* **Practice Block**:
```text
discard_line_46
KEEP_THIS_46
discard_other_46
```
* **Expected Outcome**:
```text
KEEP_THIS_46
```

---

# Block 47: Exercise Set 47

## Block 47.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump instantly to the end of this configuration line using `$`.
* **Keystrokes**: `$`
* **Practice Block**:
```text
// Config path: /etc/systemd/system/service_47.service
```

## Block 47.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete from the comment start to the end of the line using `D`.
* **Keystrokes**: `f-, D`
* **Practice Block**:
```text
local debug_47 = true -- remove all comments from here to end
```
* **Expected Outcome**: `local debug_47 = true `

## Block 47.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Join these two lines into one using `J`.
* **Keystrokes**: `J`
* **Practice Block**:
```text
Joined_string_a_47
Joined_string_b_47
```
* **Expected Outcome**:
```text
Joined_string_a_47 Joined_string_b_47
```

## Block 47.4: Text Objects (Diff: 4/10)
* **Goal**: Change the inner content of the HTML tag using `cit` to 'New Content'.
* **Keystrokes**: `citNew Content`
* **Practice Block**:
```text
<div id='tag_47'>Old Content Here</div>
```
* **Expected Outcome**: `<div id='tag_47'>New Content</div>`

## Block 47.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select all lines using Visual Line mode `V` and indent them once using `>`.
* **Keystrokes**: `V, select down, >`
* **Practice Block**:
```text
code_block_a_47
  code_block_b_47
  code_block_c_47
```
* **Expected Outcome**:
```text
  code_block_a_47
    code_block_b_47
    code_block_c_47
```

## Block 47.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Replace the prefix 'prefix_47' starting at the word boundary with 'postfix_47'.
* **Keystrokes**: `:s/\<prefix_47/postfix_47/g`
* **Practice Block**:
```text
prefix_47_var = prefix_47_data;
```
* **Expected Outcome**: `postfix_47_var = postfix_47_data;`

## Block 47.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Practice jumping focus between active splits.
* **Keystrokes**: `Ctrl+w h/j/k/l`
* **Practice Block**:
```text
Split set 47: Navigate windows.
```

## Block 47.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Paste the previously yanked text from register `r` at the cursor position.
* **Keystrokes**: `"rp`
* **Practice Block**:
```text
element_47
```
* **Expected Outcome**:
```text
element_47
```

## Block 47.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover on the module name and jump to its definition file using `gd` (LSP).
* **Keystrokes**: `gd`
* **Practice Block**:
```text
local loader_47 = require('module')
```

## Block 47.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Sort the lines alphabetically using the `:sort` command.
* **Keystrokes**: `:sort`
* **Practice Block**:
```text
Banana_47
Apple_47
Cherry_47
```
* **Expected Outcome**:
```text
Apple_47
Banana_47
Cherry_47
```

---

# Block 48: Exercise Set 48

## Block 48.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump past the leading whitespace to the first character of code using `^`.
* **Keystrokes**: `^`
* **Practice Block**:
```text
            local local_config_48 = {}
```

## Block 48.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Use character replacement `r` to fix the typo 'xyz' by replacing 'z' with 'x'.
* **Keystrokes**: `Fz, rx`
* **Practice Block**:
```text
let query_48 = 'SELECT * FROM table_name_typo_xyz';
```
* **Expected Outcome**: `let query_48 = 'SELECT * FROM table_name_typo_xyx';`

## Block 48.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Append a semicolon at the end of the line using `A`.
* **Keystrokes**: `A;`
* **Practice Block**:
```text
const val_48 = 240
```
* **Expected Outcome**:
```text
const val_48 = 240;
```

## Block 48.4: Text Objects (Diff: 4/10)
* **Goal**: Delete the code inside the curly braces using `di{`.
* **Keystrokes**: `di{`
* **Practice Block**:
```text
if (err) { return log_error_48() }
```
* **Expected Outcome**: `if (err) {}`

## Block 48.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the first character of all three lines using `Ctrl+v`, insert `// ` at the beginning.
* **Keystrokes**: `Ctrl+v, select down, I// `
* **Practice Block**:
```text
line1_48
line2_48
line3_48
```
* **Expected Outcome**:
```text
// line1_48
// line2_48
// line3_48
```

## Block 48.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute all occurrences of 'temp' with 'active' on this line.
* **Keystrokes**: `:s/temp/active/g`
* **Practice Block**:
```text
val_48_temp = val_48_temp * val_48_temp;
```
* **Expected Outcome**: `val_48_active = val_48_active * val_48_active;`

## Block 48.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a horizontal window split.
* **Keystrokes**: `<Space> -`
* **Practice Block**:
```text
Split set 48: Horizontal Split practice.
```

## Block 48.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Record a macro 'q' on line 1 to wrap it in single quotes, then repeat it on line 2.
* **Keystrokes**: `qq, I'<Esc>, A'<Esc>, q, down, @q`
* **Practice Block**:
```text
item_a_48
item_b_48
item_c_48
```
* **Expected Outcome**:
```text
'item_a_48'
'item_b_48'
item_c_48
```

## Block 48.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Position cursor on `EventHandler_48` and rename it using `<Space> cr` (LSP).
* **Keystrokes**: `<Space> cr`
* **Practice Block**:
```text
class EventHandler_48:
    def register_48(self):
        pass
```

## Block 48.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines containing `# COMMENT_48` globally using `:g/pattern/d`.
* **Keystrokes**: `:g/COMMENT_48/d`
* **Practice Block**:
```text
line1
# COMMENT_48
line2
# COMMENT_48
line3
```
* **Expected Outcome**:
```text
line1
line2
line3
```

---

# Block 49: Exercise Set 49

## Block 49.1: Line Navigation (Diff: 1/10)
* **Goal**: Place the cursor on the opening bracket '{' and press `%` to jump to '}'.
* **Keystrokes**: `%`
* **Practice Block**:
```text
app_initializer_49{param_a, param_b, param_c}
```

## Block 49.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Find the word 'delete_me_' and delete it using `dw`.
* **Keystrokes**: `fde, dw`
* **Practice Block**:
```text
const bad_value_49 = 'delete_me_redundant_word_keep_this';
```
* **Expected Outcome**: `const bad_value_49 = 'redundant_word_keep_this';`

## Block 49.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Insert double slashes `// ` at the start of the line using `I`.
* **Keystrokes**: `I// `
* **Practice Block**:
```text
this_line_49_needs_comment
```
* **Expected Outcome**:
```text
// this_line_49_needs_comment
```

## Block 49.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside single quotes inside brackets using `ci'` to 'value'.
* **Keystrokes**: `f', ci'value`
* **Practice Block**:
```text
let list_49 = [1, 2, 'replace_me', 4];
```
* **Expected Outcome**: `let list_49 = [1, 2, 'value', 4];`

## Block 49.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Select the block, press `$`, and append ` = true` to all lines using `A`.
* **Keystrokes**: `Ctrl+v, select down, $, A = true`
* **Practice Block**:
```text
config_a_49
config_b_49
config_c_49
```
* **Expected Outcome**:
```text
config_a_49 = true
config_b_49 = true
config_c_49 = true
```

## Block 49.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Swap the variables on the left and right of the '=' sign using capture groups.
* **Keystrokes**: `:s/\(\w\+\) = \(\w\+\)/\2 = \1/`
* **Practice Block**:
```text
left_49 = right_49
```
* **Expected Outcome**: `right_49 = left_49`

## Block 49.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Create a vertical window split.
* **Keystrokes**: `<Space> |`
* **Practice Block**:
```text
Split set 49: Vertical Split practice.
```

## Block 49.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Mark line 1 with `ma`, move cursor down to line 3, and jump back to mark `a` using `'a`.
* **Keystrokes**: `ma, edit line 1, 'a`
* **Practice Block**:
```text
const key_49 = 'secret';
// Edit below here

// paste target
```
* **Expected Outcome**:
```text
const key_49 = 'secret';
// Edit below here

// paste target
```

## Block 49.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Hover over the library name and display all its references project-wide using `gr` (LSP).
* **Keystrokes**: `gr`
* **Practice Block**:
```text
import sys
# References for library_49
```

## Block 49.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Prepend 'prefix_' to all lines in this file using `:%norm`.
* **Keystrokes**: `:%norm Iprefix_`
* **Practice Block**:
```text
raw_data_a_49
raw_data_b_49
raw_data_c_49
```
* **Expected Outcome**:
```text
prefix_raw_data_a_49
prefix_raw_data_b_49
prefix_raw_data_c_49
```

---

# Block 50: Exercise Set 50

## Block 50.1: Line Navigation (Diff: 1/10)
* **Goal**: Jump directly to the first occurrence of the letter 'm' using `f`.
* **Keystrokes**: `fm`
* **Practice Block**:
```text
// In this python file, locate the character 'm' -> match_m_50.
```

## Block 50.2: Text Editing & Deletion (Diff: 2/10)
* **Goal**: Delete the extra 's' in 'containss' using `x`.
* **Keystrokes**: `fss, x`
* **Practice Block**:
```text
# This comment containss a spelling mistake_50.
```
* **Expected Outcome**: `# This comment contains a spelling mistake_50.`

## Block 50.3: Insert Mode & Line Control (Diff: 3/10)
* **Goal**: Open a new line below using `o` and insert 'SubHeader_50'.
* **Keystrokes**: `oSubHeader_50`
* **Practice Block**:
```text
Header_50
```
* **Expected Outcome**:
```text
Header_50
SubHeader_50
```

## Block 50.4: Text Objects (Diff: 4/10)
* **Goal**: Change inside the single quotes using `ci'` to '/usr/share/new_bin'.
* **Keystrokes**: `ci'/usr/share/new_bin`
* **Practice Block**:
```text
local path_50 = '/usr/local/old_bin';
```
* **Expected Outcome**: `local path_50 = '/usr/share/new_bin';`

## Block 50.5: Visual & Visual Block Modes (Diff: 5/10)
* **Goal**: Use visual block mode to select the leading hash signs and delete them.
* **Keystrokes**: `Ctrl+v, select down, l, d`
* **Practice Block**:
```text
## header_1_50
## header_2_50
## header_3_50
```
* **Expected Outcome**:
```text
 header_1_50
 header_2_50
 header_3_50
```

## Block 50.6: Search & Replace Regex (Diff: 6/10)
* **Goal**: Substitute 'debug_flag_50' (ignoring case) with 'active_flag' on the line.
* **Keystrokes**: `:s/debug_flag_50/active_flag/i`
* **Practice Block**:
```text
debug_flag_50 = DEBUG_FLAG_50;
```
* **Expected Outcome**: `active_flag = DEBUG_FLAG_50;`

## Block 50.7: Splits, Tabs, & Windows (Diff: 7/10)
* **Goal**: Resize split panes to equal size.
* **Keystrokes**: `Ctrl+w =`
* **Practice Block**:
```text
Split set 50: Equalize layouts.
```

## Block 50.8: Macros, Registers & Marks (Diff: 8/10)
* **Goal**: Yank this word directly into register `r` using `"ryiw`.
* **Keystrokes**: `"ryiw`
* **Practice Block**:
```text
token_value_50
```
* **Expected Outcome**:
```text
token_value_50
```

## Block 50.9: LSP & Code Navigation (Diff: 9/10)
* **Goal**: Jump to the previous diagnostic warning or error in the file using `[d` (LSP).
* **Keystrokes**: `[d`
* **Practice Block**:
```text
def run_job_50():
    raise ValueError('error_50')
```

## Block 50.10: Advanced Ex & Command Mode (Diff: 10/10)
* **Goal**: Delete all lines except those containing `KEEP_THIS_50` using `:v/pattern/d`.
* **Keystrokes**: `:v/KEEP_THIS_50/d`
* **Practice Block**:
```text
discard_line_50
KEEP_THIS_50
discard_other_50
```
* **Expected Outcome**:
```text
KEEP_THIS_50
```

---

