# Chapter 27: Search commands and patterns — Practice Worksheet

## Introduction
Vim provides powerful search capabilities that go far beyond simple word matching. In this chapter, you'll learn how to customize search behavior using options, offsets, and complex regular expressions. You'll master case sensitivity, file wrapping, repeating matches, alternatives, character ranges, and even matching across line breaks.

## Quick Reference
- **Case**: `:set ignorecase`, `:set smartcase`, `\c` (ignore), `\C` (match)
- **Wrapping**: `:set wrapscan` (default), `:set nowrapscan`
- **Offsets**: 
  - `/{pattern}/n` (n lines down)
  - `/{pattern}/e` (end of match)
  - `/{pattern}/b+n` (begin + n chars)
  - `//e` (repeat with new offset), `//` (repeat, remove offset)
  - `?{pattern}?e` (backward search with offset)
- **Multiples**: `*` (0 or more), `\+` (1 or more), `\=` (0 or 1)
- **Counts**: `\{n,m}` (n to m times), `\{-n,m}` (as few as possible)
- **Alternatives**: `\|` (OR), `\&` (AND in same place), `\(...\)` (grouping)
- **Ranges/Classes**: `[a-z]`, `[^a-z]`, `\d` (digit), `\s` (whitespace), `\i` (identifier)
- **Line Breaks**: `\n` (newline), `\_s` (whitespace or newline), `\_.` (any char or newline)

## Exercises

### 1. Enable Ignore Case
- **Concept:** Ignoring case globally.
- **Task:** Turn on the setting that makes all subsequent searches ignore case differences.
- **Solution:**
  ```vim
  :set ignorecase<CR>
  ```

### 2. Disable Ignore Case
- **Concept:** Making searches case-sensitive globally.
- **Task:** Turn off the ignorecase setting so that searches strictly match case.
- **Solution:**
  ```vim
  :set noignorecase<CR>
  ```

### 3. Smart Case Search
- **Concept:** Smart case sensitivity.
- **Task:** Enable both ignorecase and smartcase so searches are case-insensitive unless you type an uppercase letter.
- **Solution:**
  ```vim
  :set ignorecase smartcase<CR>
  ```

### 4. Case Insensitive Search Override
- **Concept:** Forcing case insensitivity for a single pattern.
- **Task:** Search for the word "hello" ignoring case, without changing global settings.
- **Solution:**
  ```vim
  /\chello<CR>
  ```

### 5. Case Sensitive Search Override
- **Concept:** Forcing case sensitivity for a single pattern.
- **Task:** Search for the word "Hello" matching case strictly, regardless of global settings.
- **Solution:**
  ```vim
  /\CHello<CR>
  ```

### 6. Disable Wrap Scan
- **Concept:** Stopping search at the end of the file.
- **Task:** Turn off the setting that wraps the search around to the beginning of the file.
- **Solution:**
  ```vim
  :set nowrapscan<CR>
  ```

### 7. Enable Wrap Scan
- **Concept:** Wrapping search around the file end.
- **Task:** Turn on the setting that wraps the search back to the top when hitting the bottom.
- **Solution:**
  ```vim
  :set wrapscan<CR>
  ```

### 8. Line Offset Forward
- **Concept:** Offsetting the cursor by lines after a search match.
- **Task:** Search for "default" and place the cursor at the beginning of the 2nd line *after* the match.
- **Solution:**
  ```vim
  /default/2<CR>
  ```

### 9. Line Offset Backward
- **Concept:** Negative line offset.
- **Task:** Search for "const" and place the cursor at the beginning of the 2nd line *before* the match.
- **Solution:**
  ```vim
  /const/-2<CR>
  ```

### 10. End Character Offset
- **Concept:** Placing the cursor at the end of a match.
- **Task:** Search for "const" and place the cursor on its last character (the "t").
- **Solution:**
  ```vim
  /const/e<CR>
  ```

### 11. End Character Offset Plus
- **Concept:** Positive character offset from the end of a match.
- **Task:** Search for "const" and place the cursor 1 character *after* the end of the match.
- **Solution:**
  ```vim
  /const/e+1<CR>
  ```

### 12. End Character Offset Minus
- **Concept:** Negative character offset from the end of a match.
- **Task:** Search for "const" and place the cursor 1 character *before* the end of the match (on the "s").
- **Solution:**
  ```vim
  /const/e-1<CR>
  ```

### 13. Begin Character Offset
- **Concept:** Positive character offset from the beginning of a match.
- **Task:** Search for "const" and place the cursor 2 characters *after* the beginning of the match (on the "n").
- **Solution:**
  ```vim
  /const/b+2<CR>
  ```

### 14. Repeat Search with New Offset
- **Concept:** Repeating the last search but changing its offset.
- **Task:** Without typing the pattern again, repeat the previous search but place the cursor at the end of the match.
- **Solution:**
  ```vim
  //e<CR>
  ```

### 15. Repeat Search Removing Offset
- **Concept:** Repeating the last search but clearing any previous offset.
- **Task:** Repeat the previous search and place the cursor at the normal start of the match.
- **Solution:**
  ```vim
  //<CR>
  ```

### 16. Backward Search with Offset
- **Concept:** Applying offsets to backward searches.
- **Task:** Search backwards for "const" and place the cursor 2 characters before the end of the match.
- **Solution:**
  ```vim
  ?const?e-2<CR>
  ```

### 17. Match Zero or More
- **Concept:** The `*` quantifier.
- **Task:** Search for the letter "a" followed by zero or more "b"s (matches "a", "ab", "abb").
- **Solution:**
  ```vim
  /ab*<CR>
  ```

### 18. Match One or More
- **Concept:** The `\+` quantifier.
- **Task:** Search for the letter "a" followed by one or more "b"s (matches "ab", "abb", but not "a").
- **Solution:**
  ```vim
  /ab\+<CR>
  ```

### 19. Match Optional Item
- **Concept:** The `\=` quantifier.
- **Task:** Search for "folder" or "folders" (an optional "s").
- **Solution:**
  ```vim
  /folders\=<CR>
  ```

### 20. Grouping Multiples
- **Concept:** Applying a quantifier to a group of characters.
- **Task:** Search for the sequence "ab" repeating one or more times (matches "ab", "abab").
- **Solution:**
  ```vim
  /\(ab\)\+<CR>
  ```

### 21. Match Specific Range Count
- **Concept:** The `\{n,m}` count quantifier.
- **Task:** Search for an "a" followed by between 3 and 5 "b"s (matches "abbb", "abbbb", "abbbbb").
- **Solution:**
  ```vim
  /ab\{3,5}<CR>
  ```

### 22. Match Exact Count
- **Concept:** The `\{n}` count quantifier.
- **Task:** Search for exactly 3 digits in a row using predefined ranges.
- **Solution:**
  ```vim
  /\d\{3}<CR>
  ```

### 23. Match Minimal Amount (Non-Greedy)
- **Concept:** The `\{-}` minimal match quantifier.
- **Task:** Search for an "a", followed by any characters as few as possible, then a "b" (matches "axb" in "axbxb").
- **Solution:**
  ```vim
  /a.\{-}b<CR>
  ```

### 24. Alternatives (OR)
- **Concept:** The `\|` operator.
- **Task:** Search for either "foo" or "bar".
- **Solution:**
  ```vim
  /foo\|bar<CR>
  ```

### 25. Alternatives Grouped
- **Concept:** Grouping alternatives to apply a quantifier.
- **Task:** Search for a sequence made of any combination of "foo" or "bar" repeated 1 or more times (matches "foobar", "barfoo").
- **Solution:**
  ```vim
  /\(foo\|bar\)\+<CR>
  ```

### 26. Alternatives (AND)
- **Concept:** The `\&` operator.
- **Task:** Search for "forever" and "..." occurring in the same place (matches "for" in "forever").
- **Solution:**
  ```vim
  /forever\&...<CR>
  ```

### 27. Character Ranges
- **Concept:** The `[]` character range construct.
- **Task:** Search for any lowercase letter from "a" to "f" or digit from "0" to "9".
- **Solution:**
  ```vim
  /[0-9a-f]<CR>
  ```

### 28. Complemented Range
- **Concept:** The `[^]` complemented range construct.
- **Task:** Search for a string enclosed in double quotes (a quote, followed by any number of non-quote characters, followed by a quote).
- **Solution:**
  ```vim
  /"[^"]*"<CR>
  ```

### 29. Predefined Range (Digits)
- **Concept:** Predefined character ranges.
- **Task:** Search for a sequence of 1 or more digits.
- **Solution:**
  ```vim
  /\d\+<CR>
  ```

### 30. Predefined Range (Whitespace)
- **Concept:** Matching whitespace.
- **Task:** Search for one or more whitespace characters (`<Tab>` or `<Space>`).
- **Solution:**
  ```vim
  /\s\+<CR>
  ```

### 31. Character Class (Identifier)
- **Concept:** Character classes depending on Vim options.
- **Task:** Search for one or more identifier characters (`isident`).
- **Solution:**
  ```vim
  /\i\+<CR>
  ```

### 32. Character Class (File Name)
- **Concept:** File name character class.
- **Task:** Search for a sequence of characters that can form a valid file name (`isfname`).
- **Solution:**
  ```vim
  /\f\+<CR>
  ```

### 33. Matching a Line Break
- **Concept:** The `\n` item.
- **Task:** Search for the word "the" at the end of a line, immediately followed by the word "word" at the start of the next line.
- **Solution:**
  ```vim
  /the\nword<CR>
  ```

### 34. Matching Whitespace or Line Break
- **Concept:** The `\_s` modified range.
- **Task:** Search for "the", followed by any amount of whitespace *or* line breaks, followed by "word".
- **Solution:**
  ```vim
  /the\_s\+word<CR>
  ```

### 35. Matching Any Character Including Line Break
- **Concept:** The `\_.` modified item.
- **Task:** Search for a double quote, followed by any characters or line breaks, ending with another double quote.
- **Solution:**
  ```vim
  /"\_.\{-}"<CR>
  ```

### 36. Matching Complemented Range with Line Break
- **Concept:** The `\_[]` construct.
- **Task:** Search for a string enclosed in double quotes that might span multiple lines, using a complemented range.
- **Solution:**
  ```vim
  /"\_[^"]*"<CR>
  ```

### 37. Complex: California License Plate
- **Concept:** Combining multiple items.
- **Task:** Search for a standard license plate: 1 digit, 3 uppercase letters, and 3 digits.
- **Solution:**
  ```vim
  /\d\u\{3}\d\{3}<CR>
  ```

### 38. Complex: C Identifier
- **Concept:** Searching for whole words with specific starting characters.
- **Task:** Search for a C identifier (starts with an alphabetic character or underscore `\h`, followed by zero or more word characters `\w`), ensuring it is a whole word using `\<` and `\>`.
- **Solution:**
  ```vim
  /\<\h\w*\><CR>
  ```
