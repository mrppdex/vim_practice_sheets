# Advanced Vim & Neovim Regex Tutorial and Practice

This document contains a series of exercises to help you master advanced search and replace operations in Vim and Neovim, specifically focusing on `\v` (very magic), case manipulation, evaluating expressions with `\=`, and lookarounds.

For each section, there is an **Explanation**, a **Goal**, and a **Practice Area**. Use your Vim commands directly in this file to solve the exercises!

---

## 1. The "Very Magic" Switch (`\v`)

### Explanation
Vim's default regular expression engine (often called "magic" mode) requires you to escape many standard regex characters, such as `()`, `{}`, `+`, `?`, and `|`. This can lead to "leaning toothpick syndrome" (lots of `\`).

By prefixing your search with `\v`, you activate "very magic" mode. In this mode, all characters except `a-zA-Z0-9` and `_` have a special meaning, making Vim's regex behave much closer to Perl/Python/JavaScript.

**Example:**
* Without `\v`: `:%s/\(\d\{2\}\)-\(\d\{2\}\)/\2\/\1/g`
* With `\v`: `:%s/\v(\d{2})-(\d{2})/\2\/\1/g`

### Goal
Convert all dates in the practice area from `DD-MM-YYYY` to `YYYY/MM/DD`.
*Hint:* Use capture groups `()` and backreferences `\1`, `\2`, `\3`.

### Practice Area 1
```text
Event A: 15-08-2023
Event B: 01-12-2024
Event C: 28-02-2025
```

<details>
<summary><b>Show Solution</b></summary>

```vim
:%s/\v(\d{2})-(\d{2})-(\d{4})/\3\/\2\/\1/g
```

</details>

---

## 2. Changing Case in Replacements (`\U`, `\u`, `\L`, `\l`, `\E`)

### Explanation
Vim allows you to modify the case of your replacement text using special sequences:
* `\u` : make the next character uppercase
* `\U` : make all following characters uppercase
* `\l` : make the next character lowercase
* `\L` : make all following characters lowercase
* `\E` : end case modification (turns off `\U` and `\L`)

**Example:**
To capitalize the first letter of every word: `:%s/\v<[a-z]/\u&/g`
(Note: `<` matches start of word, `&` inserts the matched text).

### Goal
1. Convert the `snake_case` variables into `SCREAMING_SNAKE_CASE`.
2. Convert the `camelCase` variables into `PascalCase` (Capitalize the first letter).

### Practice Area 2
```text
snake_case_vars:
database_connection_string
user_authentication_token
api_endpoint_url

camelCaseVars:
loginHandler
fetchData
updateUserRecord
```

<details>
<summary><b>Show Solution</b></summary>

```vim
" 1. Convert snake_case to SCREAMING_SNAKE_CASE (for the first block)
:'<,'>s/\v[a-z_]+/\U&/g

" 2. Convert camelCase to PascalCase (for the second block)
:'<,'>s/\v^[a-z]/\u&/g
```

</details>

---

## 3. Using Functions/Expressions in Substitutions (`\=`)

### Explanation
Vim is extremely powerful: you can evaluate a Vimscript expression for your replacement text! If the replacement string starts with `\=`, Vim treats the rest as an expression.
To access the matched text, use the `submatch()` function. `submatch(0)` is the full match, `submatch(1)` is the first capture group, etc.

**Examples:**
* Increment numbers by 1: `:%s/\d\+/\=submatch(0) + 1/g`
* Multiply numbers by 10: `:%s/\d\+/\=submatch(0) * 10/g`
* Uppercase strings (alternative to `\U`): `:%s/\v[a-z]+/\=toupper(submatch(0))/g`

### Goal
1. Increase all prices in the list by 15%. (Hint: Multiply by 1.15. If dealing with floats, you might need `printf("%.2f", submatch(0) * 1.15)`)
2. Increment all the User IDs by 100.

### Practice Area 3
```text
Prices:
Apples: $2.00
Bananas: $1.50
Cherries: $5.00

User IDs:
User id=45
User id=12
User id=99
```

<details>
<summary><b>Show Solution</b></summary>

```vim
" 1. Increase prices by 15% (select the block and run)
:'<,'>s/\v\$\zs\d+\.\d+/\=printf("%.2f", submatch(0) * 1.15)/g

" 2. Increment IDs by 100 (select the block and run)
:'<,'>s/\vid\=\zs\d+/\=submatch(0) + 100/g
```

</details>

---

## 4. Setting Match Boundaries (`\zs` and `\ze`)

### Explanation
Sometimes you only want to replace a part of your match, but you need the surrounding context to find it. Instead of using capture groups and backreferencing them, you can use `\zs` (start of match) and `\ze` (end of match).
Everything before `\zs` and after `\ze` is matched but **not** replaced.

**Example:**
Change "foo" to "bar" ONLY if it is preceded by "my_":
`:%s/\vmy_\zsfoo/bar/g`

### Goal
1. Change the value inside the quotes of `status="pending"` to `completed`, without replacing the word `status=` or the quotes.
2. In the CSS, change the color `#000000` to `#ffffff` ONLY for the `.dark-mode` class.

### Practice Area 4
```html
<div status="pending" id="task1">Task 1</div>
<div status="active" id="task2">Task 2</div>
<div status="pending" id="task3">Task 3</div>

<style>
.light-mode { color: #000000; }
.dark-mode { color: #000000; }
.print-mode { color: #000000; }
</style>
```

<details>
<summary><b>Show Solution</b></summary>

```vim
" 1. Change status pending to completed
:%s/\vstatus\="p\zsending\ze"/completed/g
" Alternatively: :%s/\vstatus\="\zspending\ze"/completed/g

" 2. Change color for .dark-mode
:%s/\v\.dark-mode.*color: \zs#000000\ze/#ffffff/g
```

</details>

---

## 5. Lookarounds (`\@=`, `\@<=`, `\@!`, `\@<!`)

### Explanation
While `\zs` and `\ze` are fantastic, sometimes you need true lookarounds. Vim has its own syntax for these (placed *after* the item they apply to):
* `\@=` : Positive Lookahead (matches if the preceding atom matches next)
* `\@!` : Negative Lookahead
* `\@<=` : Positive Lookbehind
* `\@<!` : Negative Lookbehind

*Note: With `\v` (very magic), lookarounds often work like `(pat)@=`.*

**Example Negative Lookahead:**
Find "foo" that is NOT followed by "bar": `/\vfoo(bar)@!`

### Goal
1. Find all instances of "apple" that are **not** followed by " pie", and change them to "orange".
2. Find all instances of the word "Error" that are preceded by "Critical: " and change them to "FATAL_ERROR".

### Practice Area 5
```text
I like apple pie.
An apple a day keeps the doctor away.
This is an apple pie recipe.
Grab an apple from the basket.

Warning: Error occurred on line 5.
Critical: Error connecting to database.
Info: Error logs cleared.
Critical: Error in user auth module.
```

<details>
<summary><b>Show Solution</b></summary>

```vim
" 1. apple not followed by pie
:%s/\vapple( pie)@!/orange/g

" 2. Error preceded by Critical:
:%s/\v(Critical: )@<=Error/FATAL_ERROR/g
```

</details>

---

## 6. Advanced Combo: Regex, Submatch, and Case Manipulation

### Explanation
Let's combine what we've learned! You can use `\=` to execute a script that uses string functions or format operations, combined with `\v` for clean searching.

### Goal
You have a list of messy Git commit messages. Some start with `feat:`, some with `Fix:`, some with `CHORE:`.
Write a single search and replace command that:
1. Finds the tag at the start of the line (e.g., `feat`, `Fix`, `CHORE`).
2. Converts the tag to completely uppercase.
3. Appends ` [JIRA-123]` after the colon.

*Hint:* You can use `\=toupper(submatch(1)) . ': [JIRA-123]'` (in Vimscript, `.` is string concatenation).

### Practice Area 6
```text
feat: added login page
Fix: resolved null pointer exception
docs: updated readme file
CHORE: bumped dependencies
```

<details>
<summary><b>Show Solution</b></summary>

```vim
:%s/\v^([a-zA-Z]+):/\=toupper(submatch(1)) . ': [JIRA-123]'/g
```

</details>
