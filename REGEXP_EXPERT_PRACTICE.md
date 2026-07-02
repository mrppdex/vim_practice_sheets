# Neovim Expert Regex Mastery: \v & \= with 100 Exercises

Welcome to the ultimate playground for Vim/Neovim regex wizards. This file contains **100 exercises** ranging from advanced to expert, designed to teach you how to write clean, powerful substitutions using:
1. **Very Magic Mode (`\v`)**: Clean regex syntax similar to PCRE/Perl/Python without leaning tower of backslashes.
2. **Expression Replacements (`\=`)**: Evaluating Vimscript expressions, variables, lists, dictionaries, editor state, and external processes in the replacement text.

Open this file in Neovim (`nvim REGEXP_EXPERT_PRACTICE.md`), read the explanations, and practice the commands in the **Practice Block** under each exercise!

---

## Quick Reference: Vim Expressions inside `\=`

When your substitution replacement starts with `\=`, Vim evaluates the remaining text as a Vimscript expression:
- `submatch(0)`: The entire matched string.
- `submatch(1)` to `submatch(9)`: Captures from groups `(...)`.
- `toupper(str)`, `tolower(str)`: Case conversion.
- `strlen(str)`, `strpart(str, start, len)`: String inspections.
- `substitute(str, pat, sub, flags)`: Inner/nested regex.
- `line('.')`, `col('.')`: Current line/column of the match.
- `getline(lnum)`: Get line text.
- `char2nr(char)`, `nr2char(num)`: ASCII conversions.
- `split(str, pat)`, `join(list, sep)`: List manipulation.
- `map(list, expr)`, `filter(list, expr)`: Functional list transformations.
- `getenv(var)`, `expand(expr)`: System env and file path expansions.
- `system(cmd)`: Execute shell commands and grab output.

---

## Section 1: Very Magic (`\v`) Refactoring Mastery (1–15)

In `\v` mode, all characters except `a-z`, `A-Z`, `0-9`, and `_` are treated as special regex symbols. No more escaping `(`, `)`, `{`, `}`, `+`, `?`, or `|`.

### Exercise 1: Swapping Function Arguments
* **Goal**: Swap the two arguments in `swap_args(x, y)` to `swap_args(y, x)`.
* **Practice Block**:
  ```text
  result = swap_args(first_param, second_param)
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vswap_args\(([^,]+),\s*([^)]+)\)/swap_args(\2, \1)/g
  ```
  </details>

### Exercise 2: Extracting Domain Names from URLs
* **Goal**: Strip the protocol, `www.`, and paths, leaving only the domain name.
* **Practice Block**:
  ```text
  http://www.google.com/search?q=vim
  https://github.com/neovim/neovim
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vhttps?:\/\/(www\.)?([^/]+).*/\2/g
  ```
  </details>

### Exercise 3: Normalizing ISO Dates
* **Goal**: Convert dates from `YYYY-MM-DD` to `DD.MM.YYYY`.
* **Practice Block**:
  ```text
  Release date: 2026-06-27
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\d{4})-(\d{2})-(\d{2})/\3.\2.\1/g
  ```
  </details>

### Exercise 4: Formatting Phone Numbers
* **Goal**: Standardize ten-digit raw numbers to `+1 (XXX) XXX-XXXX`.
* **Practice Block**:
  ```text
  Phone: 1234567890
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\d{3})(\d{3})(\d{4})/1 (\1) \2-\3/g
  ```
  </details>

### Exercise 5: Swapping CSS Property-Value Pairs
* **Goal**: Swap the property and value, separated by a colon.
* **Practice Block**:
  ```text
  color: #ff0000;
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\w+):\s*([^;]+);/\2: \1;/g
  ```
  </details>

### Exercise 6: Deduplicating Consecutive Repeated Words
* **Goal**: Remove consecutive duplicate words.
* **Practice Block**:
  ```text
  This is the the perfect example of of regex.
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\w+)\s+\1/\1/g
  ```
  </details>

### Exercise 7: Converting Markdown Links to HTML Anchor Tags
* **Goal**: Change `[Text](URL)` to `<a href="URL">Text</a>`.
* **Practice Block**:
  ```text
  Check [Neovim](https://neovim.io) now.
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\[([^\]]+)\]\(([^)]+)\)/<a href="\2">\1<\/a>/g
  ```
  </details>

### Exercise 8: CSV Column Reordering (Swap 2nd and 3rd Columns)
* **Goal**: Change `id,first,last,email` to `id,last,first,email`.
* **Practice Block**:
  ```text
  101,John,Doe,john@example.com
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v([^,]+),([^,]+),([^,]+),([^,]+)/\1,\3,\2,\4/g
  ```
  </details>

### Exercise 9: Converting YAML to JSON-like Key-Value
* **Goal**: Convert key-value pairs from `key: value` to `"key": "value"`.
* **Practice Block**:
  ```text
  status: active
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\w+):\s*(\w+)/"\1": "\2"/g
  ```
  </details>

### Exercise 10: Extracting IP Addresses from Log Entry
* **Goal**: Delete everything in the log line except the IP address.
* **Practice Block**:
  ```text
  [2026-06-27] INFO connection from 192.168.1.105 on port 80
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v.*(\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}).*/\1/g
  ```
  </details>

### Exercise 11: Converting String Quotes
* **Goal**: Convert double quotes to single quotes.
* **Practice Block**:
  ```text
  greeting = "Hello, World!"
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v"([^"]+)"/'\1'/g
  ```
  </details>

### Exercise 12: Expanding 3-Digit Hex Colors
* **Goal**: Convert 3-digit CSS hex codes to 6-digit hex codes (e.g. `#f0a` -> `#ff00aa`).
* **Practice Block**:
  ```text
  background: #f0a;
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v#([0-9a-f])([0-9a-f])([0-9a-f])\b/#\1\1\2\2\3\3/g
  ```
  </details>

### Exercise 13: Positive Lookahead
* **Goal**: Match words that are followed immediately by a semicolon, and append `_ending` to them.
* **Practice Block**:
  ```text
  foo bar; baz
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\w+)(;)@=/\1_ending/g
  ```
  </details>

### Exercise 14: Positive Lookbehind
* **Goal**: Match numbers only if they are preceded by `ID:` (separated by spaces) and increment them by placing `No.` in front.
* **Practice Block**:
  ```text
  ID: 4567, Code: 99
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(ID:\s+)@<=\d+/No.&/g
  ```
  </details>

### Exercise 15: Negative Lookahead
* **Goal**: Match all occurrences of `log` that are NOT followed by `.err` and change them to `log.out`.
* **Practice Block**:
  ```text
  log.err, log, log.err, log
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vlog(\.err)@!/log.out/g
  ```
  </details>

---

## Section 2: Basic Numeric and Math Operations with `\=` (16–30)

Perform arithmetic directly inside your substitutions!

### Exercise 16: Incrementing Integers
* **Goal**: Increment all integers in the text by 1.
* **Practice Block**:
  ```text
  Count: 41, Index: 99
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\d+/\=submatch(0) + 1/g
  ```
  </details>

### Exercise 17: Decrementing Integers
* **Goal**: Decrement all integers in the text by 5.
* **Practice Block**:
  ```text
  Items: 10, Retries: 5
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\d+/\=submatch(0) - 5/g
  ```
  </details>

### Exercise 18: Doubling Integers
* **Goal**: Double every integer.
* **Practice Block**:
  ```text
  Base score: 50, Multiplier: 2
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\d+/\=submatch(0) * 2/g
  ```
  </details>

### Exercise 19: Division (Halving Values)
* **Goal**: Halve the values.
* **Practice Block**:
  ```text
  Timeout: 120, Speed: 60
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\d+/\=submatch(0) / 2/g
  ```
  </details>

### Exercise 20: Adding 10% Tax to Prices
* **Goal**: Parse the dollar amounts and multiply them by 1.1 (add 10% tax).
* **Practice Block**:
  ```text
  Price: $100, Fee: $50
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\$(\d+)/\=printf("$%d", submatch(1) * 1.1)/g
  ```
  </details>

### Exercise 21: Fahrenheit to Celsius
* **Goal**: Convert degrees Fahrenheit (F) to Celsius (C) using `(F - 32) * 5 / 9`.
* **Practice Block**:
  ```text
  Temp: 104F
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\d+)F/\=string((submatch(1) - 32) * 5 / 9) . 'C'/g
  ```
  </details>

### Exercise 22: Sequence Offsets
* **Goal**: Shift all sequence index numbers by +10.
* **Practice Block**:
  ```text
  seq_0, seq_1, seq_2
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vseq_(\d+)/\='seq_' . (submatch(1) + 10)/g
  ```
  </details>

### Exercise 23: Timestamp Running Offset
* **Goal**: Add 3600 seconds (1 hour) to Unix timestamps.
* **Practice Block**:
  ```text
  start: 1719460000, end: 1719463600
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\d{10}/\=submatch(0) + 3600/g
  ```
  </details>

### Exercise 24: Squaring Values
* **Goal**: Square every number in the sequence.
* **Practice Block**:
  ```text
  sides: 3, 4, 5
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\d+/\=submatch(0) * submatch(0)/g
  ```
  </details>

### Exercise 25: Hexadecimal Addition
* **Goal**: Parse hexadecimal numbers and add 16 (0x10) to them, outputting them back in hex format.
* **Practice Block**:
  ```text
  Offset: 0x10, Base: 0x20
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v0x([0-9a-fA-F]+)/\=printf("0x%x", str2nr(submatch(1), 16) + 16)/g
  ```
  </details>

### Exercise 26: Megabytes to Kilobytes
* **Goal**: Convert values in MB to KB (multiply by 1024).
* **Practice Block**:
  ```text
  Size: 4MB, Cache: 16MB
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\d+)MB/\=(submatch(1) * 1024) . 'KB'/g
  ```
  </details>

### Exercise 27: Modulo Check (Odd/Even Flagging)
* **Goal**: Label ID values as either `(EVEN)` or `(ODD)` depending on modulo 2.
* **Practice Block**:
  ```text
  ID 14, ID 27
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vID (\d+)/\='ID ' . submatch(1) . (submatch(1) % 2 == 0 ? ' (EVEN)' : ' (ODD)')/g
  ```
  </details>

### Exercise 28: Minutes to Hours & Minutes
* **Goal**: Convert total minutes to `Xh Ym` format.
* **Practice Block**:
  ```text
  duration: 145 minutes
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\d+) minutes/\=printf("%dh %dm", submatch(1) / 60, submatch(1) % 60)/g
  ```
  </details>

### Exercise 29: Percentage Discounts
* **Goal**: Subtract 20% discount from the price.
* **Practice Block**:
  ```text
  Original Price: $80
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\$(\d+)/\=printf("$%d", submatch(1) * 8 / 10)/g
  ```
  </details>

### Exercise 30: Basic Multi-digit Indexing Sequence
* **Goal**: Add sequence indices starting from 1 to list bullets (`*`).
* **Practice Block**:
  ```text
  * Item
  * Item
  * Item
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " We can use line('.') to generate dynamic counters.
  " Let's subtract 1 from line('.') assuming we are on the first list line.
  :s/\v\*/\=line('.') - 355 . '.'/g
  ```
  *Note: Replace 355 with the line number of the first bullet in your file.*
  </details>

---

## Section 3: Advanced String Formatting with `printf()` and `submatch()` (31–45)

Format inputs into clean templates, base notations, and aligned tables.

### Exercise 31: Zero-Padding Numbers
* **Goal**: Pad integers to be exactly 4 digits wide, filled with leading zeros.
* **Practice Block**:
  ```text
  ID: 7, ID: 124
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\d+/\=printf("%04d", submatch(0))/g
  ```
  </details>

### Exercise 32: Floating Point Precision
* **Goal**: Format floats to exactly two decimal places.
* **Practice Block**:
  ```text
  Val: 3.1, Cost: 24.9542
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\d+\.\d+/\=printf("%.2f", str2float(submatch(0)))/g
  ```
  </details>

### Exercise 33: Integer to Hexadecimal
* **Goal**: Convert decimal integers to capitalized 2-digit Hex format (e.g. 15 -> 0F).
* **Practice Block**:
  ```text
  red: 255, green: 10, blue: 0
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\d+/\=printf("%02X", submatch(0))/g
  ```
  </details>

### Exercise 34: Space Padding for Column Alignment
* **Goal**: Right-pad variable names with spaces to a total of 15 characters to align their comments.
* **Practice Block**:
  ```text
  x = 10 # comment
  longer_variable = 20 # comment
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\w+)\s*\=\s*(\d+)\s*#/\=printf("%-15s = %-3d #", submatch(1), submatch(2))/g
  ```
  </details>

### Exercise 35: Octal Conversion Formatting
* **Goal**: Convert file permissions from decimal IDs to octal string representations.
* **Practice Block**:
  ```text
  perm: 511
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\d+/\=printf("%o", submatch(0))/g
  ```
  </details>

### Exercise 36: Commas in Thousand Boundaries
* **Goal**: Insert commas into large values. (For simplicity, we can format integers into floats first or use string operations).
* **Practice Block**:
  ```text
  Balance: 1000000
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\d+/\=substitute(submatch(0), '\v\d{1,3}%(\d{3})@=(%(\d{3})*\b)@=', '&,', 'g')/g
  ```
  </details>

### Exercise 37: Standardizing Currency Display
* **Goal**: Ensure all price figures are formatted as `$X.XX`.
* **Practice Block**:
  ```text
  Price: 5, Price: 12.5
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\d+(\.\d+)?/\=printf("$%.2f", str2float(submatch(0)))/g
  ```
  </details>

### Exercise 38: RGB to Hex Color Codes
* **Goal**: Transform `rgb(R, G, B)` to `#RRGGBB` format.
* **Practice Block**:
  ```text
  color: rgb(255, 128, 0)
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vrgb\((\d+),\s*(\d+),\s*(\d+)\)/\=printf("#%02x%02x%02x", submatch(1), submatch(2), submatch(3))/g
  ```
  </details>

### Exercise 39: Zero-Padding IP Addresses
* **Goal**: Format IPv4 octets to have leading zeros (e.g. `192.168.1.5` -> `192.168.001.005`).
* **Practice Block**:
  ```text
  IP: 192.168.1.5
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\d+)\.(\d+)\.(\d+)\.(\d+)/\=printf("%03d.%03d.%03d.%03d", submatch(1), submatch(2), submatch(3), submatch(4))/g
  ```
  </details>

### Exercise 40: Left-Padding Strings
* **Goal**: Left-pad names to be exactly 10 characters wide.
* **Practice Block**:
  ```text
  User: Alice
  User: Bob
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vUser:\s*(\w+)/\=printf("User: %10s", submatch(1))/g
  ```
  </details>

### Exercise 41: Scientific Notation Formatting
* **Goal**: Convert big integer literals to scientific exponential strings (`%e`).
* **Practice Block**:
  ```text
  Value: 300000000
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\d+/\=printf("%.1e", str2float(submatch(0)))/g
  ```
  </details>

### Exercise 42: Human-readable Byte Counts
* **Goal**: Convert raw byte values to Megabytes (MB) with 2 decimals.
* **Practice Block**:
  ```text
  bytes: 5242880
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\d+)/\=printf("%.2f MB", str2float(submatch(1)) / 1024 / 1024)/g
  ```
  </details>

### Exercise 43: Time Segment Padding
* **Goal**: Pad single-digit hours/minutes/seconds to `HH:MM:SS`.
* **Practice Block**:
  ```text
  time: 9:5:2
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\d+):(\d+):(\d+)/\=printf("%02d:%02d:%02d", submatch(1), submatch(2), submatch(3))/g
  ```
  </details>

### Exercise 44: Formatting String Variables to Shell Headers
* **Goal**: Format a string into a padded uppercase header banner.
* **Practice Block**:
  ```text
  Title: setup database
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vTitle:\s*(.*)/\=printf("=== %s ===", toupper(submatch(1)))/g
  ```
  </details>

### Exercise 45: Bracket-Indexed Number Lists
* **Goal**: Change list items starting with numbers `X.` to `[00X]`.
* **Practice Block**:
  ```text
  1. Initialize
  2. Configure
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\d+)\./\=printf("[%03d]", submatch(1))/g
  ```
  </details>

---

## Section 4: Case Manipulation & String Processing (`toupper`, `tolower`, `strpart`, `strlen`) (46–60)

Manipulate characters, lengths, cases, and substrings.

### Exercise 46: Capitalizing First Letters of Words
* **Goal**: Capitalize only the first letter of each word.
* **Practice Block**:
  ```text
  hello neovim editor
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\w+)/\=toupper(strpart(submatch(0), 0, 1)) . tolower(strpart(submatch(0), 1))/g
  ```
  </details>

### Exercise 47: snake_case to camelCase
* **Goal**: Convert words containing underscores to camelCase.
* **Practice Block**:
  ```text
  local_user_name
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v_([a-z])/\=toupper(submatch(1))/g
  ```
  </details>

### Exercise 48: camelCase to snake_case
* **Goal**: Convert camelCase words to snake_case.
* **Practice Block**:
  ```text
  localUserName
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v([a-z])([A-Z])/\1_\.tolower(submatch(2))/g
  ```
  </details>

### Exercise 49: kebab-case to PascalCase
* **Goal**: Convert dash-separated words to PascalCase (Capitalized words, no separators).
* **Practice Block**:
  ```text
  server-config-manager
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(^|-)([a-z])/\=toupper(submatch(2))/g
  ```
  </details>

### Exercise 50: Reversing String Characters
* **Goal**: Reverse all letters inside a word.
* **Practice Block**:
  ```text
  reverse_me
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\w+/\=join(reverse(split(submatch(0), '\zs')), '')/g
  ```
  </details>

### Exercise 51: Truncating Descriptions with Ellipsis
* **Goal**: Truncate strings longer than 10 characters to exactly 10 characters followed by `...`.
* **Practice Block**:
  ```text
  Description: CompleteDatabaseBackupSystem
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vDescription:\s*(\w+)/\='Description: ' . (strlen(submatch(1)) > 10 ? strpart(submatch(1), 0, 10) . '...' : submatch(1))/g
  ```
  </details>

### Exercise 52: Password Masking
* **Goal**: Mask passwords leaving only the first and last characters exposed.
* **Practice Block**:
  ```text
  secret_pass = "mySecurePassword123"
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v"(\w)(\w+)(\w)"/\='"' . submatch(1) . repeat('*', strlen(submatch(2))) . submatch(3) . '"'/g
  ```
  </details>

### Exercise 53: Counting and Appending Variable String Lengths
* **Goal**: Append the length of variables inside parentheses next to them.
* **Practice Block**:
  ```text
  var: count, var: identifier
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vvar:\s*(\w+)/\='var: ' . submatch(1) . '(' . strlen(submatch(1)) . ')'/g
  ```
  </details>

### Exercise 54: Shifting Alphabet by +1 (Simple Caesar Cipher)
* **Goal**: Shift all characters in a string forward by 1 letter in the alphabet (e.g. `abc` -> `bcd`).
* **Practice Block**:
  ```text
  secret
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v[a-z]/\=nr2char(char2nr(submatch(0)) + 1)/g
  ```
  </details>

### Exercise 55: Capitalizing Vowels Only
* **Goal**: Convert only vowels (a, e, i, o, u) to uppercase.
* **Practice Block**:
  ```text
  developer resources
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v[aeiou]/\=toupper(submatch(0))/g
  ```
  </details>

### Exercise 56: Lowercasing Except First Three Letters
* **Goal**: Lowercase all characters in matched words except the first three.
* **Practice Block**:
  ```text
  CONFIG_SETTING
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\w+/\=strpart(submatch(0), 0, 3) . tolower(strpart(submatch(0), 3))/g
  ```
  </details>

### Exercise 57: Swapping Case of Characters
* **Goal**: Invert the case of all letters (uppercase becomes lowercase, lowercase becomes uppercase).
* **Practice Block**:
  ```text
  NeOViM
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " We can match each char and invert its case
  :s/\v[a-zA-Z]/\=submatch(0) =~# '[a-z]' ? toupper(submatch(0)) : tolower(submatch(0))/g
  ```
  </details>

### Exercise 58: Sorting Characters of Words
* **Goal**: Sort characters within matched words alphabetically.
* **Practice Block**:
  ```text
  cba fed
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\w+/\=join(sort(split(submatch(0), '\zs')), '')/g
  ```
  </details>

### Exercise 59: Extracting Basenames from File Paths
* **Goal**: Extract filename without its path or extension using string length/subtraction.
* **Practice Block**:
  ```text
  path: /usr/local/bin/run.sh
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vpath:\s*([^ ]+)\/([^/.]+)\.(\w+)/\='path: ' . submatch(2)/g
  ```
  </details>

### Exercise 60: Title Casing Sentences (Excluding Prepositions)
* **Goal**: Capitalize words in a string, skipping small words (e.g. `the`, `of`, `and`).
* **Practice Block**:
  ```text
  zen of neovim and the art of text editing
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v(\w+)/\=index(['the', 'of', 'and'], submatch(1)) != -1 ? submatch(1) : toupper(strpart(submatch(1), 0, 1)) . strpart(submatch(1), 1)/g
  ```
  </details>

---

## Section 5: List/Array Processing & Dictionary Mappings inside `\=` (61–75)

Harness the power of list methods (`split`, `join`, `sort`, `filter`, `map`) and dictionary structures directly in search and replace.

### Exercise 61: Sorting List Items Alphabetically
* **Goal**: Sort list items in a comma-separated list on a single line.
* **Practice Block**:
  ```text
  fruits: cherry,banana,apple
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v: (.*)/\=': ' . join(sort(split(submatch(1), ',')), ',')/g
  ```
  </details>

### Exercise 62: Reversing List Items
* **Goal**: Reverse order of comma-separated items in a string list.
* **Practice Block**:
  ```text
  stack: bottom,middle,top
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v: (.*)/\=': ' . join(reverse(split(submatch(1), ',')), ',')/g
  ```
  </details>

### Exercise 63: Removing Duplicates from Comma-Separated Line Lists
* **Goal**: De-duplicate list items on a line.
* **Practice Block**:
  ```text
  tags: vim,git,vim,bash
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v: (.*)/\=': ' . join(uniq(sort(split(submatch(1), ','))), ',')/g
  ```
  </details>

### Exercise 64: Squaring Lists of Integers
* **Goal**: Square every number in the comma-separated list.
* **Practice Block**:
  ```text
  input: 2,3,4,5
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v: (.*)/\=': ' . join(map(split(submatch(1), ','), 'v:val * v:val'), ',')/g
  ```
  </details>

### Exercise 65: Summing List Elements
* **Goal**: Sum up all numeric elements in a comma-separated list and replace with the total.
* **Practice Block**:
  ```text
  prices: 10,20,5,15
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vprices:\s*([0-9,]+)/\='total: ' . eval(substitute(submatch(1), ',', '+', 'g'))/g
  ```
  </details>

### Exercise 66: Filtering Out Odd Numbers
* **Goal**: Remove all odd numbers from a list of integers.
* **Practice Block**:
  ```text
  nums: 1,2,3,4,5,6
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v: (.*)/\=': ' . join(filter(split(submatch(1), ','), 'v:val % 2 == 0'), ',')/g
  ```
  </details>

### Exercise 67: Mapping Codes using a Local Dictionary
* **Goal**: Convert country abbreviations using a look-up dictionary.
* **Practice Block**:
  ```text
  User origin: US, User origin: CA
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vorigin:\s*([A-Z]{2})/\='origin: ' . get({'US': 'United States', 'CA': 'Canada'}, submatch(1), 'Unknown')/g
  ```
  </details>

### Exercise 68: Capitalizing All Items in a List
* **Goal**: Convert all elements of a comma-separated list to uppercase.
* **Practice Block**:
  ```text
  libs: react,vue,angular
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v: (.*)/\=': ' . join(map(split(submatch(1), ','), 'toupper(v:val)'), ',')/g
  ```
  </details>

### Exercise 69: Slicing the First 3 List Items
* **Goal**: Keep only the first 3 items of the list.
* **Practice Block**:
  ```text
  items: A,B,C,D,E,F
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v: (.*)/\=': ' . join(split(submatch(1), ',')[0:2], ',')/g
  ```
  </details>

### Exercise 70: Interleaving Key-Value Lists
* **Goal**: Format keys and values from two separate lines or structured text. Let's merge standard arrays `[K1,K2]` and `[V1,V2]` into `K1=V1, K2=V2`.
* **Practice Block**:
  ```text
  keys: x,y values: 1,2
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vkeys:\s*([^ ]+)\s*values:\s*(.*)/\=join(map(range(0, len(split(submatch(1), ','))-1), 'split(submatch(1), ",")[v:val] . "=" . split(submatch(2), ",")[v:val]'), ', ')/g
  ```
  </details>

### Exercise 71: List-based Translation from Array
* **Goal**: Map number list to Roman numeral equivalents.
* **Practice Block**:
  ```text
  Rank: 1, Rank: 3, Rank: 4
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vRank:\s*(\d)/\='Rank: ' . get(['', 'I', 'II', 'III', 'IV', 'V'], submatch(1), '?')/g
  ```
  </details>

### Exercise 72: Normalizing Path Separators
* **Goal**: Replace slash characters `/` with backslashes `\` using split/join.
* **Practice Block**:
  ```text
  winpath: C:/users/bin/run
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vwinpath:\s*(.*)/\='winpath: ' . join(split(submatch(1), '/'), '\')/g
  ```
  </details>

### Exercise 73: Count specific occurrences inside List
* **Goal**: Count how many times the word `err` appears in the tags list.
* **Practice Block**:
  ```text
  logs: ok,ok,err,ok,err
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vlogs:\s*(.*)/\='errors: ' . len(filter(split(submatch(1), ','), 'v:val == "err"'))/g
  ```
  </details>

### Exercise 74: Generating Alphabet Sequence dynamically
* **Goal**: Replace string list `range_d` with sequence `a,b,c,d` generated using `range()`.
* **Practice Block**:
  ```text
  sequence: range_4
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vrange_(\d+)/\=join(map(range(97, 97 + submatch(1) - 1), 'nr2char(v:val)'), ',')/g
  ```
  </details>

### Exercise 75: Finding Maximum Value in List
* **Goal**: Find the largest integer in a list.
* **Practice Block**:
  ```text
  array: 12,45,7,99,23
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v: (.*)/\='max: ' . max(map(split(submatch(1), ','), 'str2nr(v:val)'))/g
  ```
  </details>

---

## Section 6: Context-Aware Editing using Editor State (`line()`, `col()`, `getline()`) (76–85)

Integrate editor coordinates and document state into replacements.

### Exercise 76: Prepending Line Numbers to Lines
* **Goal**: Insert the current line number at the start of the line.
* **Practice Block**:
  ```text
  Line matching test
  Another matching test
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v^/\=line('.') . ': '/
  ```
  </details>

### Exercise 77: Appending Total Lines in Document
* **Goal**: Append total document line count `(of N lines)` to match.
* **Practice Block**:
  ```text
  Document total:
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vtotal:\s*/\='total: (of ' . line('$') . ' lines)'/
  ```
  </details>

### Exercise 78: Checking Previous Line Contents
* **Goal**: Append the text of the line immediately above to the current line.
* **Practice Block**:
  ```text
  header_title
  sub_value
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Position cursor on sub_value line and run:
  :s/\vsub_value/\=getline(line('.')-1) . '_' . submatch(0)/
  ```
  </details>

### Exercise 79: Inserting Character Match Columns
* **Goal**: Append the column index of the match to the match.
* **Practice Block**:
  ```text
  find find find
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vfind/\=submatch(0) . '@' . col('.')/g
  ```
  </details>

### Exercise 80: Line Numbers Relative to Cursor
* **Goal**: Insert relative distance (line count offset) from line 586.
* **Practice Block**:
  ```text
  Relative line
  Relative line
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vRelative line/\='Line offset: ' . (line('.') - 586)/g
  ```
  *Note: Replace 586 with the line number of the first "Relative line" in your buffer.*
  </details>

### Exercise 81: Appending Next Line Text
* **Goal**: Fetch content of the line below and concatenate it.
* **Practice Block**:
  ```text
  base_part
  _suffix
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Run on base_part line:
  :s/\vbase_part/\=submatch(0) . getline(line('.')+1)/
  ```
  </details>

### Exercise 82: Dynamic Arithmetic based on Line Numbers
* **Goal**: Add the line number to the integer values on that line.
* **Practice Block**:
  ```text
  Value: 10
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\d+/\=submatch(0) + line('.')/g
  ```
  </details>

### Exercise 83: Conditional Replace (Odd vs Even Lines)
* **Goal**: Change keyword `toggle` to `ACTIVE` on odd lines, and `INACTIVE` on even lines.
* **Practice Block**:
  ```text
  toggle
  toggle
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vtoggle/\=line('.') % 2 == 1 ? 'ACTIVE' : 'INACTIVE'/g
  ```
  </details>

### Exercise 84: Fetching File Header contents
* **Goal**: Replace the tag `<header_text>` with whatever string is on line 1 of this file.
* **Practice Block**:
  ```text
  Header matches: <header_text>
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\<header_text\>/\=getline(1)/g
  ```
  </details>

### Exercise 85: Character offset from Line End
* **Goal**: Compute length remaining to the end of the line and append it.
* **Practice Block**:
  ```text
  limit: short text
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vshort text/\=submatch(0) . ' (' . (col('$') - col('.')) . ' chars left)'/
  ```
  </details>

---

## Section 7: External State and Dynamic Replacements (`getenv()`, `expand()`, system commands) (86–90)

Inject environment variables, document paths, timestamps, and shell command outputs.

### Exercise 86: Injecting Current Filename
* **Goal**: Replace `<filename>` placeholder with the name of the current file.
* **Practice Block**:
  ```text
  File name: <filename>
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\<filename\>/\=expand('%:t')/g
  ```
  </details>

### Exercise 87: Injecting Absolute Path
* **Goal**: Replace `<filepath>` placeholder with absolute directory path.
* **Practice Block**:
  ```text
  Located: <filepath>
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\<filepath\>/\=expand('%:p:h')/g
  ```
  </details>

### Exercise 88: System User Injection
* **Goal**: Replace `<user>` with the current shell environment USER.
* **Practice Block**:
  ```text
  Author: <user>
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\<user\>/\=getenv('USER')/g
  ```
  </details>

### Exercise 89: Dynamic Date Injection
* **Goal**: Replace `<today>` with current date in `YYYY-MM-DD` format.
* **Practice Block**:
  ```text
  Generated: <today>
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v\<today\>/\=strftime('%Y-%m-%d')/g
  ```
  </details>

### Exercise 90: Pipe through Shell (UUID Generation)
* **Goal**: Replace `<uuid>` placeholder with a fresh shell-generated UUID string.
* **Practice Block**:
  ```text
  uuid: <uuid>
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Note: Mac uses uuidgen, Linux/Docker might use dbus-uuidgen or uuidgen.
  " We use substitute to clean trailing newlines from shell outputs.
  :s/\v\<uuid\>/\=substitute(system('uuidgen'), '\n', '', '')/g
  ```
  </details>

---

## Section 8: Ultra-Hard Multi-Step Refactoring Combos (91–100)

Solve highly complex tasks by chaining multiple regex constructs and functions.

### Exercise 91: HTTP Query Parameters to JSON
* **Goal**: Convert a query string `name=val&key=val` into JSON key-value format `{"name": "val", "key": "val"}`.
* **Practice Block**:
  ```text
  params: user=john&role=admin&active=true
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vparams:\s*(.*)/\=printf("{%s}", join(map(split(submatch(1), '\&'), '"\"" . split(v:val, "=")[0] . "\": \"" . split(v:val, "=")[1] . "\""'), ', '))/g
  ```
  </details>

### Exercise 92: XML/HTML Key-value to JSON Converter
* **Goal**: Convert single line XML attributes `<tag k1="v1" k2="v2" />` to JSON `{"k1": "v1", "k2": "v2"}`.
* **Practice Block**:
  ```text
  attributes: id="102" status="pending" type="sync"
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vattributes:\s*(.*)/\=printf("{%s}", join(map(split(submatch(1), ' '), 'substitute(v:val, "\\v(\\w+)\\=\\\"([^\\\"]+)\\\"", "\\\"\\1\\\": \\\"\\2\\\"", "")'), ", "))/g
  ```
  </details>

### Exercise 93: Aligning Variable Assignments by Equals Sign
* **Goal**: Align `=` signs across all assignment lines dynamically by measuring length.
* **Practice Block**:
  ```text
  a = 1
  longerVarName = 2
  veryLongVariableNameDefinedHere = 3
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Highlight the block and run (max variable length is 31 characters):
  :'<,'>s/\v^([^=]+)\=\s*(.*)/\=printf("%-32s= %s", substitute(submatch(1), '\s*$', '', ''), submatch(2))/
  ```
  </details>

### Exercise 94: Log Line to SQL Insert Statements
* **Goal**: Parse log fields `[DATE] LEVEL MSG` and convert into `INSERT INTO logs VALUES ('DATE', 'LEVEL', 'MSG');`.
* **Practice Block**:
  ```text
  [2026-06-27] ERROR DB_TIMEOUT
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v^\[([^\]]+)\]\s*([A-Z]+)\s*(.*)/\=printf("INSERT INTO logs VALUES ('%s', '%s', '%s');", submatch(1), submatch(2), submatch(3))/g
  ```
  </details>

### Exercise 95: Markdown Table Row to HTML `<tr>`
* **Goal**: Parse pipe separated values `| col1 | col2 |` and convert to `<tr><td>col1</td><td>col2</td></tr>`.
* **Practice Block**:
  ```text
  | Cell A | Cell B |
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\v^\|\s*(.*)\s*\|$/\=printf("<tr><td>%s</td></tr>", join(split(submatch(1), '\s*\|\s*'), "</td><td>"))/
  ```
  </details>

### Exercise 96: Sorting Hex Colors by Brightness
* **Goal**: Compute color grayscale intensity `(R*0.299 + G*0.587 + B*0.114)` and label it next to the hex code.
* **Practice Block**:
  ```text
  hex: #FF0000
  hex: #00FF00
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  " Extract R, G, B channels using hexadecimal base 16 parsing
  :s/\v#([0-9A-Fa-f]{2})([0-9A-Fa-f]{2})([0-9A-Fa-f]{2})/\=submatch(0) . printf(" (brightness: %d)", str2nr(submatch(1),16)*299/1000 + str2nr(submatch(2),16)*587/1000 + str2nr(submatch(3),16)*114/1000)/g
  ```
  </details>

### Exercise 97: CSV Names to Structured JSON with Computed Usernames
* **Goal**: Convert `First,Last` columns to a JSON structure `{"first":"First","last":"Last","username":"flast"}` (username is first letter of first name plus full last name in lowercase).
* **Practice Block**:
  ```text
  record: John,Smith
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vrecord:\s*(\w+),(\w+)/\=printf('{"first": "%s", "last": "%s", "username": "%s"}', submatch(1), submatch(2), tolower(strpart(submatch(1), 0, 1) . submatch(2)))/g
  ```
  </details>

### Exercise 98: Table of Contents Link Generator
* **Goal**: Extract header string `## My Header Title` and replace with Markdown link `* [My Header Title](#my-header-title)` (convert to lowercase and dashes).
* **Practice Block**:
  ```text
  toc: ## Setup Database Connection
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vtoc:\s*##\s*(.*)/\='* [' . submatch(1) . '](#' . substitute(tolower(submatch(1)), '\s\+', '-', 'g') . ')'/g
  ```
  </details>

### Exercise 99: CSS Property Parser to Tailwind
* **Goal**: Convert margins `margin-left: 12px; margin-top: 8px;` to tailwind classes `ml-3 mt-2` (assuming 1unit = 4px).
* **Practice Block**:
  ```text
  css: margin-left: 16px; margin-top: 4px;
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vmargin-(left|top|right|bottom):\s*(\d+)px;/\='m' . strpart(submatch(1), 0, 1) . '-' . (submatch(2)/4)/g
  ```
  </details>

### Exercise 100: Math String Expression Evaluator
* **Goal**: Parse simple mathematical expressions inside brackets `calc[X+Y]` and replace them with the computed result.
* **Practice Block**:
  ```text
  result = calc[45*2] and result2 = calc[100-3]
  ```
* <details><summary><b>Show Solution</b></summary>
  ```vim
  :s/\vcalc\[([^\]]+)\]/\=eval(submatch(1))/g
  ```
  </details>
