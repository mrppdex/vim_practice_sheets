# Advanced Vim & Neovim Commands Tutorial and Practice

This tutorial focuses on using advanced command-line combinations in Vim, specifically the Global command (`:g`), executing commands on visual selections, and using `:normal`.

---

## 1. The Global Command (`:g`)

### Explanation
The global command allows you to execute an Ex command on every line that matches a pattern.
Syntax: `:[range]g/pattern/cmd`
Inverse (matches lines that DO NOT contain pattern): `:[range]v/pattern/cmd` or `:[range]g!/pattern/cmd`

**Examples:**
* Delete all lines containing "TODO": `:%g/TODO/d`
* Delete all blank lines: `:%g/^\s*$/d`
* Append text to lines containing "Error": `:%g/Error/s/$/ <--- CHECK THIS/`

### Goal
1. Delete all lines in the practice area that contain the word "DEBUG".
2. On every line containing "TODO", execute a normal mode command to add `- [ ] ` to the beginning of the line (Hint: `:%g/TODO/normal I- [ ] `)

### Practice Area 1
```text
INFO: Application started successfully
DEBUG: Variable x initialized to 5
TODO: Implement user authentication
INFO: Connecting to database...
DEBUG: SQL Query executed in 12ms
TODO: Add indexes to database tables
ERROR: Connection failed
DEBUG: Retrying connection...
TODO: Setup error alerting
INFO: Shutting down.
```

<details>
<summary><b>Show Solution</b></summary>

```vim
" 1. Delete lines containing DEBUG
:%g/DEBUG/d

" 2. Add checkbox to TODOs
:%g/TODO/normal I- [ ] 
```

</details>

---

## 2. Using `:normal` across multiple lines

### Explanation
The `:normal` command allows you to run normal mode keystrokes from the command line. This is exceptionally powerful when combined with a visual selection or the global command.
You can use `:'<,'>normal ...` to execute a series of normal-mode commands on every line in a visual selection.

**Example:**
If you visually select a block of text and type `:normal A;`, Vim will append a semicolon to the end of every selected line.

### Goal
1. Visually select the list of items (`Vj...`).
2. Use `:normal` to wrap each item in quotes and add a comma at the end. (Hint: `:normal I"`, then `A",`)

### Practice Area 2
```text
apple
banana
cherry
date
elderberry
fig
grape
```

<details>
<summary><b>Show Solution</b></summary>

```vim
" Visually select the lines (Vj...), then:
:'<,'>normal I"
:'<,'>normal A",
```

</details>

---

## 3. Advanced Macros over Visual Selections

### Explanation
You can record a macro and then apply it to multiple lines simultaneously. Instead of pressing `@@` repeatedly, you can select the lines and use `:normal @a` (assuming you recorded into register `a`).

**Steps:**
1. Record your macro on the first line: `qa` ... do things ... `q`.
2. Visually select the rest of the lines: `Vj...`
3. Apply the macro: `:'<,'>normal @a`

### Goal
1. On the first line, record a macro into register `q` that converts `key: value` into `{"key": "value"}`.
   *(Hint: `0i{` `e` `a"` `0` `l` `i"` `f:` `w` `i"` `A"}`)*
2. Visually select the remaining lines and execute `:'<,'>normal @q`.

### Practice Area 3
```text
name: John Doe
email: john@example.com
role: admin
status: active
```

<details>
<summary><b>Show Solution</b></summary>

```vim
" 1. Record macro on first line (example keystrokes):
qa0i{"<Esc>ea"<Esc>lce"<Esc>pa": "<Esc>A",<Esc>q
" (There are many ways to write this macro!)

" 2. Visually select the rest and apply
:'<,'>normal @a
```

</details>

---

## 4. Combining `:g` with `:normal` and macros

### Explanation
You can get incredibly creative. Want to run a macro only on lines that contain a specific word? Use the global command!
Syntax: `:%g/pattern/normal @q`

### Goal
1. Record a macro (in register `a`) that adds an HTML comment `<!-- FIXME -->` at the end of a line.
2. Run this macro ONLY on lines containing `class="deprecated"`.

### Practice Area 4
```html
<div class="active">Current feature</div>
<div class="deprecated">Old feature 1</div>
<div class="testing">Beta feature</div>
<div class="deprecated">Old feature 2</div>
<div class="active">Another current feature</div>
```

<details>
<summary><b>Show Solution</b></summary>

```vim
" 1. Record macro on any line
qaA <!-- FIXME --><Esc>q

" 2. Apply it via global command
:%g/class="deprecated"/normal @a
```

</details>

---

## 5. Using the `!` (filter) command

### Explanation
Vim allows you to filter text through an external command line utility.
Syntax: `:'<,'>!command`
This takes the visually selected lines, sends them to `stdin` of the external command, and replaces the lines with the command's `stdout`.

**Examples:**
* Sort selected lines: `:'<,'>!sort`
* Sort and keep unique: `:'<,'>!sort -u`
* Reverse line order: `:'<,'>!tac` (or `tail -r` on macOS)

### Goal
Visually select the names below and sort them alphabetically.

### Practice Area 5
```text
Zebra
Apple
Monkey
Banana
Giraffe
Elephant
```

<details>
<summary><b>Show Solution</b></summary>

```vim
" Visually select the lines, then type:
!sort

" The command line will look like this:
:'<,'>!sort
```

</details>
