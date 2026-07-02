# Chapter 24: Inserting quickly — Practice Worksheet

## Introduction
This worksheet provides practical exercises to help you master the various ways Vim allows you to insert text quickly and efficiently. By practicing these commands, you will reduce the number of keystrokes you type, avoid typing mistakes, and seamlessly make corrections, completions, and character insertions without leaving Insert mode.

## Quick Reference
- **Corrections**: `<BS>`, `<Del>`, `CTRL-W`, `CTRL-U`
- **Insert Mode Movement**: `<C-Home>`, `<PageUp>`, `<Home>`, `<S-Left>`, `<C-Left>`, `<S-Right>`, `<C-Right>`, `<End>`, `<PageDown>`, `<C-End>`
- **Show Matches**: `:set showmatch`, `:set matchtime={tenths}`
- **Completion**: `CTRL-P` (previous), `CTRL-N` (next)
- **Specific Completion**: `CTRL-X` followed by `CTRL-F` (file), `CTRL-L` (line), `CTRL-D` (macro), `CTRL-I` (included), `CTRL-K` (dictionary), `CTRL-T` (thesaurus), `CTRL-]` (tag), `CTRL-V` (Vim command), `CTRL-O` (Omni)
- **Repeating**: `CTRL-A`, `CTRL-@`
- **Copying**: `CTRL-Y` (above), `CTRL-E` (below)
- **Registers**: `CTRL-R {reg}`, `CTRL-R CTRL-R {reg}`
- **Abbreviations**: `:iabbrev`, `:abbreviate`, `:unabbreviate`, `:abclear`, `:noreabbrev`
- **Special Chars**: `CTRL-V {char|digits|xHex|uHex}`
- **Digraphs**: `CTRL-K {char1}{char2}`, `:digraphs`
- **Normal Commands**: `CTRL-O {command}`

---

## Exercises

### Exercise 1: Delete Previous Character
- **Concept**: Making corrections with Backspace
- **Task**: While in Insert mode, you mistyped a character right before the cursor. Delete it.
- **Solution**:
  ```text
  <BS>
  ```

### Exercise 2: Delete Character Under Cursor
- **Concept**: Making corrections with Delete
- **Task**: While in Insert mode, delete the character directly under/after the cursor.
- **Solution**:
  ```text
  <Del>
  ```

### Exercise 3: Delete Previous Word
- **Concept**: Making corrections word-by-word
- **Task**: While in Insert mode, you typed a whole word incorrectly. Delete the previous word.
- **Solution**:
  ```text
  CTRL-W
  ```

### Exercise 4: Delete to First Non-Blank
- **Concept**: Erasing the current line's text up to the indent
- **Task**: While in Insert mode, delete all text on the current line before the cursor, keeping the indentation.
- **Solution**:
  ```text
  CTRL-U
  ```

### Exercise 5: Move Word Left in Insert Mode
- **Concept**: Cursor movement without leaving Insert mode
- **Task**: Move the cursor one word to the left without pressing `<Esc>`.
- **Solution**:
  ```text
  <C-Left>
  ```

### Exercise 6: Move to End of Line in Insert Mode
- **Concept**: Cursor movement without leaving Insert mode
- **Task**: Jump the cursor to the end of the current line while staying in Insert mode.
- **Solution**:
  ```text
  <End>
  ```

### Exercise 7: Move to Start of Line in Insert Mode
- **Concept**: Cursor movement without leaving Insert mode
- **Task**: Jump the cursor to the beginning of the current line while staying in Insert mode.
- **Solution**:
  ```text
  <Home>
  ```

### Exercise 8: Move Word Right in Insert Mode
- **Concept**: Cursor movement without leaving Insert mode
- **Task**: Move the cursor one word to the right without leaving Insert mode.
- **Solution**:
  ```text
  <C-Right>
  ```

### Exercise 9: Enable Bracket Matching
- **Concept**: Showing matches
- **Task**: Execute the command to make Vim briefly jump to a matching opening bracket when you type a closing bracket.
- **Solution**:
  ```text
  :set showmatch<Enter>
  ```

### Exercise 10: Adjust Match Display Time
- **Concept**: Match time configuration
- **Task**: Change the time Vim waits on the matching bracket to 1.5 seconds (15 tenths of a second).
- **Solution**:
  ```text
  :set matchtime=15<Enter>
  ```

### Exercise 11: Complete Word Backward
- **Concept**: General Completion
- **Task**: While in Insert mode, complete the current word by searching backward for a match.
- **Solution**:
  ```text
  CTRL-P
  ```

### Exercise 12: Complete Word Forward
- **Concept**: General Completion
- **Task**: While in Insert mode, complete the current word by searching forward for a match.
- **Solution**:
  ```text
  CTRL-N
  ```

### Exercise 13: Complete File Name
- **Concept**: Completing Specific Items
- **Task**: While in Insert mode, search the current directory to auto-complete a file name.
- **Solution**:
  ```text
  CTRL-X CTRL-F
  ```

### Exercise 14: Complete Whole Line
- **Concept**: Completing Specific Items
- **Task**: While in Insert mode, auto-complete a whole line that matches what you've typed so far.
- **Solution**:
  ```text
  CTRL-X CTRL-L
  ```

### Exercise 15: Complete Macro Definition
- **Concept**: Completing Specific Items
- **Task**: While in Insert mode, complete a macro definition (searches current and included files).
- **Solution**:
  ```text
  CTRL-X CTRL-D
  ```

### Exercise 16: Complete Tags
- **Concept**: Completing Specific Items
- **Task**: While in Insert mode, trigger tag completion.
- **Solution**:
  ```text
  CTRL-X CTRL-]
  ```

### Exercise 17: Omni Completion
- **Concept**: Intelligent completion based on file type
- **Task**: While in Insert mode (e.g., editing C code or similar structure), trigger Omni completion to get intelligent members/alternatives.
- **Solution**:
  ```text
  CTRL-X CTRL-O
  ```

### Exercise 18: Repeat Last Insert
- **Concept**: Repeating an insert
- **Task**: While in Insert mode, insert the exact text you typed during your previous Insert mode session.
- **Solution**:
  ```text
  CTRL-A
  ```

### Exercise 19: Repeat Last Insert and Exit
- **Concept**: Repeating an insert and leaving mode
- **Task**: Insert the text of the previous insert and immediately exit Insert mode.
- **Solution**:
  ```text
  CTRL-@
  ```

### Exercise 20: Copy Character from Line Above
- **Concept**: Copying from another line
- **Task**: While in Insert mode, duplicate the character exactly above the cursor.
- **Solution**:
  ```text
  CTRL-Y
  ```

### Exercise 21: Copy Character from Line Below
- **Concept**: Copying from another line
- **Task**: While in Insert mode, duplicate the character exactly below the cursor.
- **Solution**:
  ```text
  CTRL-E
  ```

### Exercise 22: Insert Register Contents
- **Concept**: Inserting a register
- **Task**: While in Insert mode, insert the contents of register 'v'.
- **Solution**:
  ```text
  CTRL-R v
  ```

### Exercise 23: Insert Register Literally
- **Concept**: Inserting a register without interpreting control characters
- **Task**: While in Insert mode, insert the contents of register 'a' literally, so special characters like `<BS>` aren't executed.
- **Solution**:
  ```text
  CTRL-R CTRL-R a
  ```

### Exercise 24: Create an Insert Mode Abbreviation
- **Concept**: Abbreviations
- **Task**: Create an abbreviation so that typing "ad" in Insert mode expands to "advertisement".
- **Solution**:
  ```text
  :iabbrev ad advertisement<Enter>
  ```

### Exercise 25: Create a Global Abbreviation for Typos
- **Concept**: Fixing typing mistakes
- **Task**: Create an abbreviation (for both Insert and Command-line mode) that automatically fixes "teh" to "the".
- **Solution**:
  ```text
  :abbreviate teh the<Enter>
  ```

### Exercise 26: List Abbreviations
- **Concept**: Listing defined abbreviations
- **Task**: View all currently defined abbreviations.
- **Solution**:
  ```text
  :abbreviate<Enter>
  ```

### Exercise 27: Delete an Abbreviation
- **Concept**: Deleting Abbreviations
- **Task**: Remove the abbreviation for "@f".
- **Solution**:
  ```text
  :unabbreviate @f<Enter>
  ```

### Exercise 28: Insert Escape Literal
- **Concept**: Entering special characters
- **Task**: While in Insert mode, insert an actual Escape character instead of exiting Insert mode.
- **Solution**:
  ```text
  CTRL-V <Esc>
  ```

### Exercise 29: Insert Character by Decimal Code
- **Concept**: Entering special characters
- **Task**: While in Insert mode, insert the character with decimal code 127.
- **Solution**:
  ```text
  CTRL-V 127
  ```

### Exercise 30: Insert Character by Hexadecimal Code
- **Concept**: Entering special characters
- **Task**: While in Insert mode, insert the character with hex code 7f.
- **Solution**:
  ```text
  CTRL-V x7f
  ```

### Exercise 31: Insert Digraph
- **Concept**: Digraphs
- **Task**: While in Insert mode, use the digraph feature to insert a copyright symbol (character sequence Co).
- **Solution**:
  ```text
  CTRL-K Co
  ```

### Exercise 32: List Available Digraphs
- **Concept**: Finding digraphs
- **Task**: Display the table of all available digraphs in Vim.
- **Solution**:
  ```text
  :digraphs<Enter>
  ```

### Exercise 33: Define Custom Digraph
- **Concept**: Defining digraphs
- **Task**: Define a custom digraph so that `a"` maps to the decimal character 228 (ä).
- **Solution**:
  ```text
  :digraph a" 228<Enter>
  ```

### Exercise 34: Execute Normal Mode Command Temporarily
- **Concept**: Normal mode commands in Insert mode
- **Task**: While in Insert mode, quickly execute the Normal mode command `D` (delete to end of line) and immediately return to Insert mode.
- **Solution**:
  ```text
  CTRL-O D
  ```

### Exercise 35: Execute Complex Normal Command Temporarily
- **Concept**: Normal mode commands in Insert mode
- **Task**: While in Insert mode, delete up to the third word and save it into register `g`, without permanently leaving Insert mode.
- **Solution**:
  ```text
  CTRL-O "g3dw
  ```
