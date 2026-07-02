# Neovim Expert Regex Mastery (Volume 2): Multiline, Stateful & Buffer Queries with 100 New Exercises (101–200)

Welcome to Volume 2! Having completed the first 100 exercises, you are now ready for advanced, next-level Vim/Neovim regex concepts. 

This document introduces **new expert knowledge** and provides another **100 practice exercises** (numbered 101 to 200) targeting:
1. **Multiline Regex (`\_` syntax)**: Matching and refactoring blocks of text spanning multiple lines.
2. **Stateful Substitutions**: Maintaining counters, indices, or history dictionaries across matches using Vimscript variables.
3. **Buffer Queries inside `\=`**: Querying other lines of the document dynamically using `search()`, `getline()`, and `nextnonblank()`.
4. **Nested/Secondary Regex Parsing**: Running regex operations inside the replacement block using `matchstr()`, `matchlist()`, and `substitute()`.
5. **Vimscript Helper Functions**: Delegating complex multi-line logic to loaded Vimscript/Lua functions.

Open this file in Neovim (`nvim REGEXP_EXPERT_PRACTICE_VOL2.md`) and run the commands directly in the **Practice Block** under each exercise!

---

## New Expert Knowledge Reference

### A. Multiline Atoms (`\_`)
By default, standard atoms in Vim do not match across lines. Prepend a `_` to match across newlines:
- `\_.`: Matches any character, **including** a newline.
- `\_s`: Matches any whitespace character, **including** a newline.
- `\_[^>]*`: Matches any character that is not `>` across multiple lines.

### B. Stateful Counter Techniques
Because `:s` runs sequentially, you can initialize a global variable and modify it inside your `\=` expression to create running counts, auto-incrementing IDs, or historical logs:
```vim
:let g:count = 0
:%s/placeholder/\=eval('g:count + 1') . '_val'/g
```

### C. Buffer Position Queries
Within your `\=` expression, you can check other lines in the file to determine the replacement:
- `nextnonblank({lnum})`: Returns the line number of the first non-blank line on or after `{lnum}`.
- `search({pattern}, {flags})`: Searches the buffer for a pattern (use `'n'` for no cursor movement) to check if a configuration exists.

---

## Section 1: Multiline Regex Mastery (`\_` syntax) (101–115)

Master structural transformations that cross line boundaries.

### Exercise 101: Collapsing Multiline SQL Inserts
* **Goal**: Merge multi-line SQL statements into single-line formats.
* **Practice Block**:
  ```text
  INSERT INTO users 
  VALUES (
    1, 'Alice'
  );
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vINSERT INTO users \_s*VALUES \(\_[^)]+\);/\=substitute(submatch(0), '\n\s*', ' ', 'g')/g
  ```
  </details>

### Exercise 102: Removing Multiline Block Comments
* **Goal**: Delete entire C-style block comments spanning multiple lines.
* **Practice Block**:
  ```text
  result = 42;
  /* 
     This is a comment
     that spans lines
  */
  return result;
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\/\*\_[^*]*\*\/ //g
  ```
  </details>

### Exercise 103: Parsing Multiline HTML Divs to JSON
* **Goal**: Convert a multiline HTML div block into a single line JSON structure.
* **Practice Block**:
  ```text
  <div class="user">
    <name>Alice</name>
    <role>Admin</role>
  </div>
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\<div class\="user"\>\_s*\<name\>(\w+)\<\/name\>\_s*\<role\>(\w+)\<\/role\>\_s*\<\/div\>/{"name": "\1", "role": "\2"}/g
  ```
  </details>

### Exercise 104: Merging Split Variable Declarations
* **Goal**: Join variables declared across multiple lines into a single line.
* **Practice Block**:
  ```text
  let 
  username 
  = 
  "bob";
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vlet\_s*(\w+)\_s*\=\_s*(\"[^\"]+\")\s*;/\=printf("let %s = %s;", submatch(1), submatch(2))/g
  ```
  </details>

### Exercise 105: Extracting Block Configs
* **Goal**: Match a block starts with `[config]` and ends with `[end]` across multiple lines, and replace with empty space.
* **Practice Block**:
  ```text
  [config]
  port=80
  host=localhost
  [end]
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\[config\]\_s*\_[^[]*\[end\]\n//g
  ```
  </details>

### Exercise 106: Capitalizing Block Headers
* **Goal**: Convert text inside multiline brackets `[header ... ]` to uppercase.
* **Practice Block**:
  ```text
  [header
  database
  config]
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\[header\_s*\_[^]]*\]/\=toupper(submatch(0))/g
  ```
  </details>

### Exercise 107: Joining Split Paragraphs
* **Goal**: Concatenate lines inside a paragraph separated by single newlines, leaving double newlines intact.
* **Practice Block**:
  ```text
  This is a paragraph
  that is split.

  This is another.
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\w+)\n(\w+)/\1 \2/g
  ```
  </details>

### Exercise 108: Restructuring Multiline JSON Array
* **Goal**: Flatten a multiline JSON list of items into a single line array `[1, 2, 3]`.
* **Practice Block**:
  ```text
  array = [
    1,
    2,
    3
  ]
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\[\_s*(\d+)\_s*,\_s*(\d+)\_s*,\_s*(\d+)\_s*\]/[\1, \2, \3]/g
  ```
  </details>

### Exercise 109: Formatting Multiline Function Signatures
* **Goal**: Format a function signature declared on multiple lines into a clean single line.
* **Practice Block**:
  ```text
  def run(
    arg1,
    arg2
  ):
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vdef run\(\_s*(\w+),\_s*(\w+)\_s*\):/def run(\1, \2):/g
  ```
  </details>

### Exercise 110: Deleting Trailing Empty Lines between Blocks
* **Goal**: Remove multiple consecutive empty lines, replacing them with a single empty line.
* **Practice Block**:
  ```text
  Block A


  Block B
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\n{3,}/\n\n/g
  ```
  </details>

### Exercise 111: Extracting Code inside HTML Scripts
* **Goal**: Strip HTML `<script>` tags but preserve the multiline code inside them.
* **Practice Block**:
  ```text
  <script>
    const x = 10;
    console.log(x);
  </script>
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\<script\>\_s*(\_[^<]+)\_s*\<\/script\>/\1/g
  ```
  </details>

### Exercise 112: Double Newline to Single Paragraph
* **Goal**: Replace all double newlines with a special tag `<p>`.
* **Practice Block**:
  ```text
  First block.

  Second block.
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\n\n/<p>/g
  ```
  </details>

### Exercise 113: Formatting Multiline CSS Blocks
* **Goal**: Compress a multiline CSS selector and properties into a single line.
* **Practice Block**:
  ```text
  .selector {
    color: red;
  }
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\.selector\_s*\{\_s*([^}]+)\_s*\}/\.selector { \1 }/g
  ```
  </details>

### Exercise 114: Stripping XML Document Headers
* **Goal**: Find and strip the entire multiline header tag `<header> ... </header>` block.
* **Practice Block**:
  ```text
  title>Doc</title>
  </header>
  <body>Content</body>
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\<header\>\_[^<]*\<title\>\_[^<]*\<\/title\>\_s*\<\/header\>\_s*//g
  ```
  </details>

### Exercise 115: Swapping Two Multiline Paragraphs
* **Goal**: Swap two blocks separated by a blank line.
* **Practice Block**:
  ```text
  [Block1]
  dataA

  [Block2]
  dataB
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\[[^\]]+\]\_s*[^[^\n]+)\n\n(\[[^\]]+\]\_s*.*)/\2\r\r\1/g
  ```
  </details>

---

## Section 2: Stateful Substitutions with Global Variables and Counters (116–130)

Track occurrences and build sequences dynamically across line operations.

### Exercise 116: Auto-incrementing Identifiers
* **Goal**: Replace the word `ID_VAR` on each line with a running counter starting at 1.
* **Practice Block**:
  ```text
  user: ID_VAR
  user: ID_VAR
  user: ID_VAR
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " First: :let g:cnt = 0
  " Then: :s/ID_VAR/\=eval('g:cnt + 1')/
  ```
  </details>

### Exercise 117: Incrementing Hex Counters
* **Goal**: Replace `HEX_VAL` placeholders with hex format running counter (e.g. `0x01`, `0x02`).
* **Practice Block**:
  ```text
  addr: HEX_VAL
  addr: HEX_VAL
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " First: :let g:cnt = 0
  " Then: :s/HEX_VAL/\=printf("0x%02x", eval('g:cnt + 1'))/
  ```
  </details>

### Exercise 118: Stateful Word Occurrences
* **Goal**: Append occurrence index to matching word (e.g. first `log` becomes `log_1`, second becomes `log_2`).
* **Practice Block**:
  ```text
  system log and database log
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " First: :let g:cnt = 0
  " Then: :s/log/\='log_' . eval('g:cnt + 1')/g
  ```
  </details>

### Exercise 119: Counting Vowels Accumulative
* **Goal**: Replace each vowel with its cumulative count across the line.
* **Practice Block**:
  ```text
  abc def
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " First: :let g:cnt = 0
  " Then: :s/[aeiou]/\=eval('g:cnt + 1')/g
  ```
  </details>

### Exercise 120: Dynamic Fibonnaci Sequence Generator
* **Goal**: Replace placeholders `FIB` with the running Fibonacci sequence.
* **Practice Block**:
  ```text
  fib: FIB, fib: FIB, fib: FIB, fib: FIB
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " First: :let g:f1 = 0 | let g:f2 = 1
  " Then: :s/FIB/\=eval('g:f1 + g:f2') . (eval('let tmp=g:f1 | let g:f1=g:f2 | let g:f2=tmp+g:f2')*0)/g
  ```
  </details>

### Exercise 121: Prefixing Alternate List Bullets
* **Goal**: Replace list markers `*` with `[A]` on odd lines and `[B]` on even lines using stateful counts.
* **Practice Block**:
  ```text
  * Item
  * Item
  * Item
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " First: :let g:flag = 0
  " Then: :s/\*/\=eval('g:flag == 0 ? "[A]" : "[B]"') . (eval('let g:flag = !g:flag')*0)/
  ```
  </details>

### Exercise 122: Tracking Maximum Price Value
* **Goal**: Replace prices with a running maximum price seen so far.
* **Practice Block**:
  ```text
  Price: $10, Price: $25, Price: $15
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " First: :let g:max_val = 0
  " Then: :s/\v\$(\d+)/\=printf("$%d", eval('max([g:max_val, submatch(1)])')) . (eval('let g:max_val = max([g:max_val, submatch(1)])')*0)/g
  ```
  </details>

### Exercise 123: Accumulating Sum in Column values
* **Goal**: Replace integers with the running sum of all integers seen so far.
* **Practice Block**:
  ```text
  score: 10
  score: 25
  score: 5
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " First: :let g:sum = 0
  " Then: :s/\v\d+/\=eval('g:sum + submatch(0)') . (eval('let g:sum += submatch(0)')*0)/
  ```
  </details>

### Exercise 124: Custom Unique ID Generator (Random Offset)
* **Goal**: Generate IDs that increment by random steps of 1 to 5.
* **Practice Block**:
  ```text
  id: ID, id: ID
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " First: :let g:id = 1000
  " Then: :s/ID/\=eval('g:id + (rand() % 5 + 1)') . (eval('let g:id += (rand() % 5 + 1)')*0)/g
  ```
  </details>

### Exercise 125: Unique Element Mapping Dictionary
* **Goal**: Replace categories with unique integer codes dynamically assigned on discovery.
* **Practice Block**:
  ```text
  cat: fruit, cat: veg, cat: fruit, cat: meat
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " First: :let g:dict = {} | let g:id = 0
  " Then: :s/\vcat:\s*(\w+)/\='code: ' . (has_key(g:dict, submatch(1)) ? g:dict[submatch(1)] : eval('extend(g:dict, {submatch(1): g:id+1})')[submatch(1)]) . (has_key(g:dict, submatch(1)) ? 0 : (eval('let g:id+=1')*0))/g
  ```
  </details>

### Exercise 126: Numbering Non-Empty Lines Only
* **Goal**: Add running line numbers only to lines containing text.
* **Practice Block**:
  ```text
  first

  second
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " First: :let g:cnt = 0
  " Then: :g/./s/\v^/\=eval('g:cnt + 1') . ': '/ | let g:cnt += 1
  ```
  </details>

### Exercise 127: Injecting a Rotating Server Host list
* **Goal**: Replace `SERVER_HOST` with a rotating server name from the list `['srv1', 'srv2', 'srv3']`.
* **Practice Block**:
  ```text
  target: SERVER_HOST
  target: SERVER_HOST
  target: SERVER_HOST
  target: SERVER_HOST
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " First: :let g:srv = ['srv1', 'srv2', 'srv3'] | let g:idx = 0
  " Then: :s/SERVER_HOST/\=g:srv[g:idx % len(g:srv)] . (eval('let g:idx += 1')*0)/
  ```
  </details>

### Exercise 128: Generating Incremental Bracket Indexes
* **Goal**: Replace bullets `*` with indices starting at `[000]`, `[010]`, `[020]` (increment by 10).
* **Practice Block**:
  ```text
  * One
  * Two
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " First: :let g:idx = 0
  " Then: :s/\*/\=printf("[%03d]", g:idx) . (eval('let g:idx += 10')*0)/
  ```
  </details>

### Exercise 129: Generating Odd Index Labels
* **Goal**: Label matching elements with consecutive odd numbers (1, 3, 5).
* **Practice Block**:
  ```text
  elem, elem, elem
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " First: :let g:idx = 1
  " Then: :s/elem/\='elem' . g:idx . (eval('let g:idx += 2')*0)/g
  ```
  </details>

### Exercise 130: Stateful String concatenation history
* **Goal**: Append all previously matched variables on the line to each match.
* **Practice Block**:
  ```text
  var: A, var: B, var: C
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " First: :let g:hist = []
  " Then: :s/\vvar:\s*(\w+)/\='history: ' . join(extend(g:hist, [submatch(1)]), '-')/g
  ```
  </details>

---

## Section 3: Buffer Queries & Cross-Line Logic (131–145)

Interact dynamically with the context of other lines in the file.

### Exercise 131: Check Next Non-Blank Line
* **Goal**: Append content of the next non-blank line of the document to the current line.
* **Practice Block**:
  ```text
  start_process

  next_block_data
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Cursor on start_process:
  :s/start_process/\=submatch(0) . '_' . getline(nextnonblank(line('.')+1))/
  ```
  </details>

### Exercise 132: Conditional Substitute based on Global Search
* **Goal**: Replace `port = 80` with `port = 443` only if the file contains the keyword `ssl = true` somewhere in the document.
* **Practice Block**:
  ```text
  ssl = true
  port = 80
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vport \= 80/\=search('ssl \= true', 'n') != 0 ? 'port = 443' : 'port = 80'/
  ```
  </details>

### Exercise 133: Prepend Header Section Title to Match
* **Goal**: Prepend the section header name (line starting with `#`) immediately preceding the match.
* **Practice Block**:
  ```text
  # DATABASE_CONFIG
  port: 3306
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Search backward for header line:
  :s/\vport: (\d+)/\=getline(search('^#', 'bn')) . '_' . submatch(1)/
  ```
  </details>

### Exercise 134: Counting Specific Pattern Matches in Buffer
* **Goal**: Replace `TOTAL_ERRORS` with the total count of error occurrences in the entire file.
* **Practice Block**:
  ```text
  Log contains TOTAL_ERRORS.
  ERROR on line 12
  ERROR on line 55
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Search count method:
  :s/TOTAL_ERRORS/\=len(filter(getline(1, '$'), 'v:val =~# "ERROR"'))/
  ```
  </details>

### Exercise 135: Pulling Variable Assignment from File
* **Goal**: Replace `local_var = GET_GLOBAL_VAL` with the value assigned to `GLOBAL_VAL` somewhere else in the document.
* **Practice Block**:
  ```text
  GLOBAL_VAL = "database_uri_prod"
  local_var = GET_GLOBAL_VAL
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Fetch value from matching line:
  :s/GET_GLOBAL_VAL/\=split(getline(search('GLOBAL_VAL', 'n')), '=')[1]/
  ```
  </details>

### Exercise 136: Context checking: Check if Current Line is inside Block
* **Goal**: Append `[INBLOCK]` to match if the line is preceded by a block marker `{` and not closed yet.
* **Practice Block**:
  ```text
  {
    config_entry
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Check if '{' is closer than '}' searching backwards:
  :s/config_entry/\=submatch(0) . (search('{', 'bn') > search('}', 'bn') ? ' [INBLOCK]' : '')/
  ```
  </details>

### Exercise 137: Dynamic Relative Reference offset calculation
* **Goal**: Replace `JUMP_TARGET` with the line offset index pointing to the line containing `target_marker`.
* **Practice Block**:
  ```text
  jump to JUMP_TARGET
  empty line
  target_marker
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/JUMP_TARGET/\='line_' . (search('target_marker', 'n') - line('.'))/
  ```
  </details>

### Exercise 138: Parsing Line count of Function block
* **Goal**: Replace `func_length` with the number of lines between the current function definition and its `end` statement.
* **Practice Block**:
  ```text
  function run()
    echo 1
  end " func_length
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/func_length/\=(line('.') - search('^function', 'bn')) . '_lines'/
  ```
  </details>

### Exercise 139: Dynamic Comment Header Generator
* **Goal**: Replace `<header_banner>` with a string containing comment dashes matching the exact length of the line above.
* **Practice Block**:
  ```text
  Welcome to Setup Manager
  <header_banner>
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\<header_banner\>/\=repeat('-', strlen(getline(line('.')-1)))/
  ```
  </details>

### Exercise 140: Checking if line belongs to odd/even paragraphs
* **Goal**: Label the line with the number of paragraphs preceding it.
* **Practice Block**:
  ```text
  Para1

  Para2
  active_line
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Count blank lines preceding the cursor:
  :s/active_line/\='active_line_para_' . (len(filter(getline(1, line('.')), 'v:val == ""')) + 1)/
  ```
  </details>

### Exercise 141: Reference relative key-value
* **Goal**: Replace `VALUE_BELOW` with key-value pair of the line below.
* **Practice Block**:
  ```text
  key: VALUE_BELOW
  sub_key: target
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/VALUE_BELOW/\=split(getline(line('.')+1), ': ')[1]/
  ```
  </details>

### Exercise 142: Prepend preceding line indentation
* **Goal**: Make current line match the exact indentation spaces of the preceding non-blank line.
* **Practice Block**:
  ```text
    parent_block
  child_block
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v^(\s*)child_block/\=matchstr(getline(line('.')-1), '^\s*') . 'child_block'/
  ```
  </details>

### Exercise 143: Matching surrounding line bounds
* **Goal**: Replace `BOUNDS` with line index boundaries of the current block.
* **Practice Block**:
  ```text
  [start_block]
  BOUNDS
  [end_block]
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/BOUNDS/\=printf("from %d to %d", search('start_block', 'bn'), search('end_block', 'n'))/
  ```
  </details>

### Exercise 144: Retrieving First Match in Document
* **Goal**: Replace `<first_import>` with the name of the first import package declared in the file.
* **Practice Block**:
  ```text
  import sys
  import os
  needed: <first_import>
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\<first_import\>/\=split(getline(search('^import', 'n')), ' ')[1]/
  ```
  </details>

### Exercise 145: Absolute Character Offset
* **Goal**: Replace `CHAR_OFFSET` with the absolute byte offset of the current cursor position in the file.
* **Practice Block**:
  ```text
  offset: CHAR_OFFSET
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/CHAR_OFFSET/\=line2byte(line('.')) + col('.')/
  ```
  </details>

---

## Section 4: Advanced Substring Extraction and Regex Matching within `\=` (146–160)

Nest regex evaluation strings using `matchstr()` and `matchlist()` inside substitutions.

### Exercise 146: Extracting Regex matches dynamically
* **Goal**: Extract and replace an input line with only the digits contained inside brackets.
* **Practice Block**:
  ```text
  data: text [ID: 998] name
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(.*)/\=matchstr(submatch(1), '\d\+')/
  ```
  </details>

### Exercise 147: Dynamic sub-parsing of capture group
* **Goal**: Split variable declaration using nested `matchlist()` within `\=`.
* **Practice Block**:
  ```text
  assign: host=localhost
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vassign:\s*(.*)/\=printf("key is %s, val is %s", matchlist(submatch(1), '\v(\w+)\=(\w+)')[1], matchlist(submatch(1), '\v(\w+)\=(\w+)')[2])/
  ```
  </details>

### Exercise 148: Extracting Ext Name via matchstr
* **Goal**: Extract only the extension name of a filename.
* **Practice Block**:
  ```text
  file: manifest.json
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vfile:\s*(.*)/\='ext: ' . matchstr(submatch(1), '\v\.\zs\w+$/')/
  ```
  </details>

### Exercise 149: Double Regex Evaluation
* **Goal**: Find IP blocks and replace their last octet with `xxx` using nested substitution.
* **Practice Block**:
  ```text
  ip: 192.168.1.5
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vip:\s*([0-9.]+)/\=substitute(submatch(1), '\v\d+$', 'xxx', '')/
  ```
  </details>

### Exercise 150: Removing Non-Alphanumeric Chars
* **Goal**: Strip all non-alphanumeric characters from matched name using nested substitution.
* **Practice Block**:
  ```text
  code: @user-name#info!
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vcode:\s*(.*)/\='clean: ' . substitute(submatch(1), '\v[^a-zA-Z0-9]', '', 'g')/
  ```
  </details>

### Exercise 151: Parsing URL Queries using matchlist
* **Goal**: Parse parameter string `q=val` and extract `val`.
* **Practice Block**:
  ```text
  url?query=neovim
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vurl\?(.*)/\='search: ' . matchlist(submatch(1), '\vquery\=(\w+)')[1]/
  ```
  </details>

### Exercise 152: Parsing Structured CSV
* **Goal**: Parse a comma-separated row inside substitution, and convert only the middle column to uppercase.
* **Practice Block**:
  ```text
  csv: 101,active,system
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vcsv:\s*(.*)/\=printf("id=%s, state=%s", split(submatch(1), ',')[0], toupper(split(submatch(1), ',')[1]))/
  ```
  </details>

### Exercise 153: Substring Extraction by Offset
* **Goal**: Match dynamic token and return only the characters from index 4 to 8.
* **Practice Block**:
  ```text
  token: abcdefghijk
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vtoken:\s*(.*)/\='subset: ' . strpart(submatch(1), 3, 5)/
  ```
  </details>

### Exercise 154: Substring Word Wrap Check
* **Goal**: Find description and append line breaks dynamically every 5 characters.
* **Practice Block**:
  ```text
  desc: abcdefghij
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vdesc:\s*(\w+)/=substitute(submatch(1), '\v\w{5}', '&\r', 'g')/
  ```
  </details>

### Exercise 155: Conditional Match check using match()
* **Goal**: Check if a matched string contains digits, and flag it as `[NUM]` or `[ALPHA]`.
* **Practice Block**:
  ```text
  input: system24, input: database
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vinput:\s*(\w+)/\=match(submatch(1), '\v\d') != -1 ? submatch(1) . ' [NUM]' : submatch(1) . ' [ALPHA]'/g
  ```
  </details>

### Exercise 156: Capturing first match indices
* **Goal**: Retrieve the character offset of the first vowel inside matching word.
* **Practice Block**:
  ```text
  index: crypt, index: trace
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vindex:\s*(\w+)/\=submatch(1) . '@' . match(submatch(1), '\v[aeiou]')/g
  ```
  </details>

### Exercise 157: Merging nested lookups
* **Goal**: Extract number inside string, multiply by 10, then replace.
* **Practice Block**:
  ```text
  key: value_45_val
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vkey:\s*(.*)/\='val: ' . (matchstr(submatch(1), '\v\d+') * 10)/
  ```
  </details>

### Exercise 158: Checking bracket count
* **Goal**: Count how many parentheses are in matched string.
* **Practice Block**:
  ```text
  brackets: (a)b(c)d
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vbrackets:\s*(.*)/\='count: ' . len(split(submatch(1), '\v\(')) - 1/
  " Cleaner version using substitute count:
  :s/\vbrackets:\s*(.*)/\='count: ' . (strlen(submatch(1)) - strlen(substitute(submatch(1), '\v\(', '', 'g')))/
  ```
  </details>

### Exercise 159: Safe String Slicing with Bounds
* **Goal**: Safe extract 5 characters starting at index 2, regardless of length.
* **Practice Block**:
  ```text
  data: ok
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vdata:\s*(.*)/\='slice: ' . strpart(submatch(1), 1, 5)/
  ```
  </details>

### Exercise 160: Extracting Key from JSON String Literal
* **Goal**: Parse literal json string block and extract key values.
* **Practice Block**:
  ```text
  json: {"status": "ok"}
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vjson:\s*(.*)/\='status is ' . matchlist(submatch(1), '\v"status":\s*"(\w+)"')[1]/
  ```
  </details>

---

## Section 5: Complex Refactoring with Vimscript Helper Functions (161–175)

Delegate complex logic to loaded functions inside the evaluation block.

### Exercise 161: Load and Call Custom Rot13 Function
* **Goal**: Define custom function `g:Rot13()` and use it to encrypt a matched string.
* **Setup**:
  ```vim
  function! g:Rot13(str)
    return tr(a:str, 'a-zA-Z', 'n-za-mN-ZA-M')
  endfunction
  ```
* **Practice Block**:
  ```text
  crypt: hello
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Load function in Vim command line first:
  " :function! g:Rot13(str) | return tr(a:str, 'a-zA-Z', 'n-za-mN-ZA-M') | endfunction
  :s/\vcrypt:\s*(\w+)/\='crypt: ' . g:Rot13(submatch(1))/
  ```
  </details>

### Exercise 162: Load and Call Factorial Function
* **Goal**: Load a recursive factorial function and substitute values with their factorials.
* **Setup**:
  ```vim
  function! g:Fact(n)
    return a:n <= 1 ? 1 : a:n * g:Fact(a:n - 1)
  endfunction
  ```
* **Practice Block**:
  ```text
  number: 5
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Load Fact function first:
  " :function! g:Fact(n) | return a:n <= 1 ? 1 : a:n * g:Fact(a:n - 1) | endfunction
  :s/\vnumber:\s*(\d+)/\='factorial: ' . g:Fact(submatch(1))/
  ```
  </details>

### Exercise 163: Dynamic String Masking helper
* **Goal**: Mask email addresses into `u***@domain.com` format using a custom function.
* **Setup**:
  ```vim
  function! g:MaskEmail(email)
    let parts = split(a:email, '@')
    return strpart(parts[0], 0, 1) . '***@' . parts[1]
  endfunction
  ```
* **Practice Block**:
  ```text
  email: admin@domain.com
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " :function! g:MaskEmail(email) | let parts = split(a:email, '@') | return strpart(parts[0], 0, 1) . '***@' . parts[1] | endfunction
  :s/\vemail:\s*([a-zA-Z0-9@.]+)/\='email: ' . g:MaskEmail(submatch(1))/
  ```
  </details>

### Exercise 164: Custom HTML Escape helper
* **Goal**: Escape special chars (`<`, `>`) inside matches using a helper.
* **Setup**:
  ```vim
  function! g:HtmlEscape(str)
    return substitute(substitute(a:str, '<', '\&lt;', 'g'), '>', '\&gt;', 'g')
  endfunction
  ```
* **Practice Block**:
  ```text
  raw: <div id="1">
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " :function! g:HtmlEscape(str) | return substitute(substitute(a:str, '<', '\&lt;', 'g'), '>', '\&gt;', 'g') | endfunction
  :s/\vraw:\s*(.*)/\='escaped: ' . g:HtmlEscape(submatch(1))/
  ```
  </details>

### Exercise 165: Roman Numeral Converter Helper
* **Goal**: Convert integers to Roman numerals using custom lookup helper.
* **Setup**:
  ```vim
  function! g:Roman(num)
    let vals = [10, 9, 5, 4, 1]
    let syms = ['X', 'IX', 'V', 'IV', 'I']
    let res = ''
    let n = a:num
    for i in range(len(vals))
      while n >= vals[i]
        let res .= syms[i]
        let n -= vals[i]
      endwhile
    endfor
    return res
  endfunction
  ```
* **Practice Block**:
  ```text
  rank: 8, rank: 14
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Load function, then:
  :s/\vrank:\s*(\d+)/\='roman: ' . g:Roman(submatch(1))/g
  ```
  </details>

### Exercise 166: dynamic word check limit helper
* **Goal**: Truncate sentences and append word count.
* **Practice Block**:
  ```text
  text: this is a very long text input
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " We can write a custom function that joins first 3 words
  " :function! g:TruncWord(str) | return join(split(a:str, ' ')[0:2], ' ') . '...' | endfunction
  :s/\vtext:\s*(.*)/\='summary: ' . g:TruncWord(submatch(1))/
  ```
  </details>

### Exercise 167: Custom CamelCase Converter Helper
* **Goal**: Convert `snake_case` to camelCase handling multiple underscores.
* **Practice Block**:
  ```text
  var_name: db_connection_user_name
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " :function! g:Camel(str) | return substitute(a:str, '\v_([a-z])', '\=toupper(submatch(1))', 'g') | endfunction
  :s/\vvar_name:\s*(\w+)/\='var_name: ' . g:Camel(submatch(1))/
  ```
  </details>

### Exercise 168: Parsing Base64 like Binary encoder helper
* **Goal**: Encode integers to binary string representation.
* **Practice Block**:
  ```text
  val: 5
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " :function! g:Bin(n) | let n = a:n | let res = '' | while n > 0 | let res = (n%2) . res | let n = n/2 | endwhile | return res | endfunction
  :s/\vval:\s*(\d+)/\='bin: ' . g:Bin(submatch(1))/
  ```
  </details>

### Exercise 169: Custom Markdown Table Header Helper
* **Goal**: Parse headers list and output column alignments.
* **Practice Block**:
  ```text
  cols: A,B,C
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " :function! g:TableDash(str) | return '| ' . join(map(split(a:str, ','), '"---"'), ' | ') . ' |' | endfunction
  :s/\vcols:\s*(.*)/\=g:TableDash(submatch(1))/
  ```
  </details>

### Exercise 170: Matching balanced bracket count helper
* **Goal**: Clean unbalanced parentheses from string.
* **Practice Block**:
  ```text
  val: (a))b
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " :function! g:CleanBrackets(str) | return substitute(a:str, '\v[()]', '', 'g') | endfunction
  :s/\vval:\s*(.*)/\='clean: ' . g:CleanBrackets(submatch(1))/
  ```
  </details>

### Exercise 171: Calculating distance between points helper
* **Goal**: Calculate distance `sqrt(x^2 + y^2)` given coordinates string `x,y`.
* **Practice Block**:
  ```text
  coords: 3,4
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " :function! g:Distance(str) | let pts = split(a:str, ',') | return string(sqrt(pts[0]*pts[0] + pts[1]*pts[1])) | endfunction
  :s/\vcoords:\s*(.*)/\='dist: ' . g:Distance(submatch(1))/
  ```
  </details>

### Exercise 172: Dynamic Slugify Helper
* **Goal**: Generate dynamic clean url slugs (lowercase, dash separated, alphanumeric only).
* **Practice Block**:
  ```text
  title: Setup Database Connection!
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " :function! g:Slug(str) | return substitute(substitute(tolower(a:str), '[^a-z0-9 ]', '', 'g'), ' ', '-', 'g') | endfunction
  :s/\vtitle:\s*(.*)/\='slug: ' . g:Slug(submatch(1))/
  ```
  </details>

### Exercise 173: Title Case Filter Helper
* **Goal**: Convert string to Title Case ignoring standard articles/prepositions.
* **Practice Block**:
  ```text
  title: the lord of the rings
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Reuse custom logic in helper:
  " :function! g:Title(str) | return join(map(split(a:str, ' '), 'index(["the", "of", "and"], v:val) != -1 ? v:val : toupper(strpart(v:val,0,1)).strpart(v:val,1)'), ' ') | endfunction
  :s/\vtitle:\s*(.*)/\='title: ' . g:Title(submatch(1))/
  ```
  </details>

### Exercise 174: Custom Ceil Rounding Helper
* **Goal**: Round float amounts UP to the nearest integer.
* **Practice Block**:
  ```text
  cost: 4.15
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " :function! g:Ceil(str) | return float2nr(str2float(a:str) + 0.999) | endfunction
  :s/\vcost:\s*([0-9.]+)/\='cost: ' . g:Ceil(submatch(1))/
  ```
  </details>

### Exercise 175: Hex intensity category helper
* **Goal**: Translate hex brightness values to simple string tags (LIGHT, DARK).
* **Practice Block**:
  ```text
  brightness: 250, brightness: 50
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " :function! g:BrightLabel(n) | return a:n > 128 ? 'LIGHT' : 'DARK' | endfunction
  :s/\vbrightness:\s*(\d+)/\=g:BrightLabel(submatch(1))/g
  ```
  </details>

---

## Section 6: Advanced Substitution Flags and Global Cmd Chaining (176–190)

Use ranges, global indicators (`:g`), and print flags to run replacements effectively.

### Exercise 176: Global Substitute Confirm flag
* **Goal**: Replace `foo` with `bar` with confirmation prompt on each match.
* **Practice Block**:
  ```text
  foo test foo
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/foo/bar/gc
  ```
  </details>

### Exercise 177: Substitute print lines flag
* **Goal**: Replace `warn` with `WARNING` and print matched lines to the command history automatically.
* **Practice Block**:
  ```text
  system warn logs
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/warn/WARNING/p
  ```
  </details>

### Exercise 178: Running substitute only on lines matching comment
* **Goal**: Swap `A = B` to `B = A` ONLY on lines that start with comment marker `#`.
* **Practice Block**:
  ```text
  # config = prod
  var = dev
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :g/^#/s/\v(\w+)\s*\=\s*(\w+)/\2 = \1/
  ```
  </details>

### Exercise 179: Global Delete unmatched lines
* **Goal**: Delete all lines that DO NOT contain the word `KEEP_THIS`.
* **Practice Block**:
  ```text
  DELETE_ME_1
  KEEP_THIS_LINE
  DELETE_ME_2
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :g!/KEEP_THIS/d
  " Alternatively:
  :v/KEEP_THIS/d
  ```
  </details>

### Exercise 180: Global comment code blocks
* **Goal**: Insert comment marker `#` at the start of all lines between `start_code` and `end_code`.
* **Practice Block**:
  ```text
  start_code
  import sys
  run()
  end_code
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :g/start_code/,/end_code/s/^/# /
  ```
  </details>

### Exercise 181: Chaining multiple substitutions on a line range
* **Goal**: Replace `foo` with `bar` AND `1` with `2` in a single command chain.
* **Practice Block**:
  ```text
  foo 1
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/foo/bar/g | s/1/2/g
  ```
  </details>

### Exercise 182: Substitute ignoring case case-sensitive override (`\C`)
* **Goal**: Replace `case` with `VALUE` strictly matching case-sensitive uppercase/lowercase bounds.
* **Practice Block**:
  ```text
  Case case CASE
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vcase\C/VALUE/g
  ```
  </details>

### Exercise 183: Reusing the last replacement string
* **Goal**: Replace `target` with the exact same replacement string used in the previous substitution.
* **Practice Block**:
  ```text
  target
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/target/~/g
  ```
  </details>

### Exercise 184: Matching only in specific columns using virtual column range
* **Goal**: Replace character `a` with `X` ONLY if it exists after column 10.
* **Practice Block**:
  ```text
  1234567890a12a
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v%(\%>10v)a/X/g
  ```
  </details>

### Exercise 185: Global normal command integration
* **Goal**: Delete the first word of all lines containing keyword `delete`.
* **Practice Block**:
  ```text
  remove this delete
  keep this row
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :g/delete/normal dw
  ```
  </details>

### Exercise 186: Substituting lines matching range offsets
* **Goal**: Replace text in current line and the next 2 lines.
* **Practice Block**:
  ```text
  target
  target
  target
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :.,.+2s/target/done/g
  ```
  </details>

### Exercise 187: Substituting within markdown code blocks
* **Goal**: Change `var` to `let` ONLY inside markdown code blocks (between ` ``` ` indicators).
* **Practice Block**:
  ```text
  var x = 10;
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Assumes you run on a specific range or:
  " :g/^\s*```/,/^\s*```/s/var/let/g
  ```
  </details>

### Exercise 188: Global command to copy lines matching pattern
* **Goal**: Find all lines starting with `import` and copy them to the end of the file.
* **Practice Block**:
  ```text
  import sys
  print("hello")
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :g/^import/t $
  ```
  </details>

### Exercise 189: Global command to move lines matching pattern
* **Goal**: Find all lines containing `TODO` and move them to the bottom of the file.
* **Practice Block**:
  ```text
  print("hello")
  # TODO: clean this
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :g/TODO/m $
  ```
  </details>

### Exercise 190: Substitute and report match count
* **Goal**: Count matches of `error` without replacing them.
* **Practice Block**:
  ```text
  error warn error
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/error//gn
  ```
  </details>

---

## Section 7: Ultra-Hard Real-World Programming Transitions (191–200)

Solve highly complex industrial conversions in single expressions.

### Exercise 191: CSV to JSON Array of Objects
* **Goal**: Convert a CSV table on a single line into a JSON array of objects.
* **Practice Block**:
  ```text
  table: id,name;101,bob;102,alice
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vtable:\s*([^;]+);([^;]+);(.*)/\=printf('[{"%s": "%s", "%s": "%s"}, {"%s": "%s", "%s": "%s"}]', split(submatch(1), ',')[0], split(submatch(2), ',')[0], split(submatch(1), ',')[1], split(submatch(2), ',')[1], split(submatch(1), ',')[0], split(submatch(3), ',')[0], split(submatch(1), ',')[1], split(submatch(3), ',')[1])/
  ```
  </details>

### Exercise 192: Refactoring JSX Props list to Object Destructuring
* **Goal**: Parse JSX tag attributes `<Component arg1={val1} arg2={val2} />` and convert into `const { arg1, arg2 } = props;`.
* **Practice Block**:
  ```text
  props: name={user.name} role={user.role}
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vprops:\s*(.*)/\=printf("const { %s } = props;", join(map(split(submatch(1), ' '), 'split(v:val, "=")[0]'), ", "))/
  ```
  </details>

### Exercise 193: Stateful UUID mapping dictionary
* **Goal**: Replace duplicate usernames `userA`, `userB`, `userA` with unique running IDs like `id_1`, `id_2`, and reuse the same ID for duplicates.
* **Practice Block**:
  ```text
  assign: userA, userB, userA, userC
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " First: :let g:dict = {} | let g:id = 0
  " Then:
  :s/\vassign:\s*(.*)/\='assign: ' . join(map(split(submatch(1), ',\s*'), 'has_key(g:dict, v:val) ? g:dict[v:val] : eval("extend(g:dict, {v:val : \"id_\" . (g:id+1)})")[v:val] . (has_key(g:dict, v:val) ? "" : eval("let g:id+=1")*0)'), ", ")/
  ```
  </details>

### Exercise 194: Formatting Nested Parentheses Math expressions
* **Goal**: Find expressions like `(1 + (2 * 3))` and replace them with their calculated value.
* **Practice Block**:
  ```text
  math: (1 + (2 * 3))
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vmath:\s*(.*)/\=eval(submatch(1))/
  ```
  </details>

### Exercise 195: CSS inline styles to JS Style Object
* **Goal**: Convert `style="color: red; font-size: 12px;"` to React style object `style={{color: "red", fontSize: "12px"}}`.
* **Practice Block**:
  ```text
  style="color: red; font-size: 12px;"
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Parse properties and convert CSS case style to CamelCase:
  :s/\vstyle\="([^"]+)"/\=printf("style={{%s}}", join(map(split(submatch(1), ';\s*'), 'split(v:val, ": ")[0] . ": \"" . split(v:val, ": ")[1] . "\""'), ", "))/ | s/\v-(\w)/\_toupper(submatch(1))/g
  ```
  </details>

### Exercise 196: Transpiling Python List comprehension to JS map/filter
* **Goal**: Convert `[x * 2 for x in items if x > 5]` to `items.filter(x => x > 5).map(x => x * 2)`.
* **Practice Block**:
  ```text
  result = [x * 2 for x in items if x > 5]
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\[(.*) for x in (\w+) if (.*)\]/\2.filter(x \=\> \3).map(x \=\> \1)/
  ```
  </details>

### Exercise 197: Aligning JSON key-value values
* **Goal**: Align the values of a JSON block based on the maximum key length in that specific block.
* **Practice Block**:
  ```text
  {
    "id": 101,
    "user_name": "bob",
    "active": true
  }
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Select block in visual mode and run:
  " :let g:max_len = max(map(filter(getline("'<", "'>"), 'v:val =~ ":"'), 'strlen(matchstr(v:val, "\\v\"\\w+\""))'))
  " :'<,'>s/\v^\s*("([^"]+)"):\s*(.*)/\=printf("  %-". (g:max_len) ."s: %s", submatch(1), submatch(3))/
  ```
  </details>

### Exercise 198: Dynamic markdown headers sitemap generator
* **Goal**: Generate anchor list `* [Header](#header)` dynamically tracking section hierarchies.
* **Practice Block**:
  ```text
  # Setup
  ## Database
  # Run
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " First: :let g:h1 = 0 | let g:h2 = 0
  " Then:
  :s/\v^(#+)\s*(.*)/\=len(submatch(1)) == 1 ? printf("%d. [%s](#%s)", eval('let g:h1+=1').(eval('let g:h2=0')*0), submatch(2), substitute(tolower(submatch(2)), ' ', '-', 'g')) : printf("  %d.%d. [%s](#%s)", g:h1, eval('let g:h2+=1'), submatch(2), substitute(tolower(submatch(2)), ' ', '-', 'g'))/
  ```
  </details>

### Exercise 199: Transpiling JS arrow function to standard function
* **Goal**: Convert `const run = (arg1, arg2) => { return arg1 + arg2; };` to `function run(arg1, arg2) { return arg1 + arg2; }`.
* **Practice Block**:
  ```text
  const run = (arg1, arg2) => { return arg1 + arg2; };
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vconst (\w+)\s*\=\s*\(([^)]*)\)\s*\=\>\s*(\{.*\}\s*;)/function \1(\2) \3/
  " Remove trailing semicolon from brace:
  :s/\v\}\s*;/\}/
  ```
  </details>

### Exercise 200: Evaluating inline math logs
* **Goal**: Parse text log contains math equations like `log: 12 + 54 = calc` and calculate the value.
* **Practice Block**:
  ```text
  log: 12 + 54 = calc
  log: 100 / 4 = calc
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vlog:\s*(\d+\s*[-+*\/]\s*\d+)\s*\=\s*calc/\='log: ' . submatch(1) . ' = ' . eval(submatch(1))/g
  ```
  </details>
