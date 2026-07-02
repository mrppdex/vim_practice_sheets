# Chapter 41: Write a Vim script — Practice Worksheet

## Introduction
Vim script (VimL) is the powerful language used to customize Vim, create plugins, and define complex commands. This worksheet covers the fundamentals of Vim scripting, from variables and expressions to writing full plugins, using functions, handling exceptions, and more.

## Quick Reference
- Variables: `:let var = 1`, `:unlet var`
- Variable scopes: `s:` (script), `g:` (global), `b:` (buffer), `w:` (window), `v:` (Vim special)
- Conditionals: `:if`, `:elseif`, `:else`, `:endif`
- Loops: `:while`, `:for`, `:continue`, `:break`
- Execution: `:execute "command"`, `eval()`
- Defining Functions: `:function Name(args) ... :endfunction` (Must start with Capital letter)
- Lists: `[1, 2, 3]`, `add()`, `extend()`
- Dictionaries: `{'key': 'value'}`, `dict.key`
- Exceptions: `:try`, `:catch /pattern/`, `:finally`, `:endtry`

## Exercises

### Exercise 1
**Title:** Setting a Variable
**Concept:** Variables and assignment
**Task:** Set a global variable named `my_counter` to the decimal number 10.
**Solution:**
```vim
:let g:my_counter = 10<CR>
```

### Exercise 2
**Title:** Hexadecimal Variables
**Concept:** Numbers
**Task:** Set a variable `hex_val` to the hexadecimal equivalent of 31.
**Solution:**
```vim
:let hex_val = 0x1f<CR>
```

### Exercise 3
**Title:** Deleting a Variable
**Concept:** Deleting variables safely
**Task:** Delete the variable `my_counter` without raising an error if it doesn't exist.
**Solution:**
```vim
:unlet! g:my_counter<CR>
```

### Exercise 4
**Title:** String Variables and Escape Characters
**Concept:** Strings
**Task:** Set a variable `my_name` to `"Alice"`, including the literal double quotes around the name.
**Solution:**
```vim
:let my_name = "\"Alice\""<CR>
```

### Exercise 5
**Title:** Single-Quote Strings
**Concept:** Strings
**Task:** Set a variable `path` to the string `C:\new\path` without needing to escape backslashes.
**Solution:**
```vim
:let path = 'C:\new\path'<CR>
```

### Exercise 6
**Title:** Environment Variables
**Concept:** Expressions
**Task:** Echo the value of the `$USER` environment variable.
**Solution:**
```vim
:echo $USER<CR>
```

### Exercise 7
**Title:** Option Values
**Concept:** Expressions
**Task:** Echo a string that says `Tabstop is X` where X is the current value of the `tabstop` option.
**Solution:**
```vim
:echo "Tabstop is" &tabstop<CR>
```

### Exercise 8
**Title:** Mathematics
**Concept:** Math expressions
**Task:** Echo the result of 10 modulo 3.
**Solution:**
```vim
:echo 10 % 3<CR>
```

### Exercise 9
**Title:** String Concatenation
**Concept:** Expressions
**Task:** Concatenate the strings `"foo"` and `"bar"` and assign them to variable `foobar`.
**Solution:**
```vim
:let foobar = "foo" . "bar"<CR>
```

### Exercise 10
**Title:** Ternary Operator
**Concept:** Conditional Expressions
**Task:** Set a variable `size` to `"big"` if variable `i` is greater than 5, otherwise `"small"`.
**Solution:**
```vim
:let size = i > 5 ? "big" : "small"<CR>
```

### Exercise 11
**Title:** Simple If Statement
**Concept:** Conditionals
**Task:** Write an `if` statement that echoes `"yes"` if the variable `num` is exactly equal to 5.
**Solution:**
```vim
:if num == 5<CR>
:  echo "yes"<CR>
:endif<CR>
```

### Exercise 12
**Title:** Case-Sensitive String Comparison
**Concept:** Logic operations
**Task:** Write an `if` statement that echoes `"match"` if the string variable `str` equals `"Hello"` case-sensitively, ignoring the `ignorecase` option.
**Solution:**
```vim
:if str ==# "Hello"<CR>
:  echo "match"<CR>
:endif<CR>
```

### Exercise 13
**Title:** Regex Matching
**Concept:** Logic operations
**Task:** Check if the variable `str` contains a space character using regex matching operator. If so, echo `"space"`.
**Solution:**
```vim
:if str =~ " "<CR>
:  echo "space"<CR>
:endif<CR>
```

### Exercise 14
**Title:** While Loop
**Concept:** Looping
**Task:** Write a `while` loop that runs as long as variable `i` is less than 3, echoing `i` and incrementing it by 1.
**Solution:**
```vim
:let i = 0<CR>
:while i < 3<CR>
:  echo i<CR>
:  let i += 1<CR>
:endwhile<CR>
```

### Exercise 15
**Title:** For Loop with Range
**Concept:** Looping
**Task:** Use a `for` loop and the `range()` function to echo numbers from 1 to 5.
**Solution:**
```vim
:for i in range(1, 5)<CR>
:  echo i<CR>
:endfor<CR>
```

### Exercise 16
**Title:** Executing a Command String
**Concept:** Execution
**Task:** Use `:execute` to run a normal command that types `gg` to go to the top of the file.
**Solution:**
```vim
:execute "normal gg"<CR>
```

### Exercise 17
**Title:** Calling a Function
**Concept:** Functions
**Task:** Call the built-in function `search()` to search for `"Date: "` without wrapping (`"W"`).
**Solution:**
```vim
:call search("Date: ", "W")<CR>
```

### Exercise 18
**Title:** Defining a Basic Function
**Concept:** Function Definition
**Task:** Define a function `SayHello` that takes no arguments and echoes `"Hello"`.
**Solution:**
```vim
:function SayHello()<CR>
:  echo "Hello"<CR>
:endfunction<CR>
```

### Exercise 19
**Title:** Function Arguments
**Concept:** Function Definition
**Task:** Define a function `Add(num1, num2)` that returns the sum of its two arguments.
**Solution:**
```vim
:function Add(num1, num2)<CR>
:  return a:num1 + a:num2<CR>
:endfunction<CR>
```

### Exercise 20
**Title:** Variable Number of Arguments
**Concept:** Function Definition
**Task:** Define a function `ShowAll(...)` that loops over `a:0` and echoes each extra argument using `a:{index}`.
**Solution:**
```vim
:function ShowAll(...)<CR>
:  let index = 1<CR>
:  while index <= a:0<CR>
:    echo a:{index}<CR>
:    let index += 1<CR>
:  endwhile<CR>
:endfunction<CR>
```

### Exercise 21
**Title:** Range Functions
**Concept:** Function Ranges
**Task:** Define a function `CountLines() range` that calculates the total number of lines in the range it is called on, using `a:lastline` and `a:firstline`.
**Solution:**
```vim
:function CountLines() range<CR>
:  echo a:lastline - a:firstline + 1<CR>
:endfunction<CR>
```

### Exercise 22
**Title:** Function References
**Concept:** Function References
**Task:** Assign a reference of the function `Add` to a variable `MyFunc` and call it with arguments 2 and 3.
**Solution:**
```vim
:let MyFunc = function('Add')<CR>
:echo call(MyFunc, [2, 3])<CR>
```

### Exercise 23
**Title:** Creating and Appending to a List
**Concept:** Lists
**Task:** Create an empty list `my_list` and use the `add()` function to append the string `"apple"`.
**Solution:**
```vim
:let my_list = []<CR>
:call add(my_list, "apple")<CR>
```

### Exercise 24
**Title:** Iterating over a List
**Concept:** Lists and For Loops
**Task:** Write a `for` loop that iterates over a list `["red", "blue"]` assigning each to variable `color` and echoing it.
**Solution:**
```vim
:for color in ["red", "blue"]<CR>
:  echo color<CR>
:endfor<CR>
```

### Exercise 25
**Title:** Dictionary Creation
**Concept:** Dictionaries
**Task:** Create a dictionary `colors` with keys `"red"` and `"blue"`, mapped to values `1` and `2`.
**Solution:**
```vim
:let colors = {'red': 1, 'blue': 2}<CR>
```

### Exercise 26
**Title:** Dictionary Object Functions
**Concept:** Dictionaries and Objects
**Task:** Define a function `person.say_name() dict` that echoes `self.name`.
**Solution:**
```vim
:function person.say_name() dict<CR>
:  echo self.name<CR>
:endfunction<CR>
```

### Exercise 27
**Title:** Try and Catch Exceptions
**Concept:** Exceptions
**Task:** Write a `try` block that attempts to read `"missing.txt"`, catching an error matching `E484:` and echoing `"Not found"`.
**Solution:**
```vim
:try<CR>
:  read missing.txt<CR>
:catch /E484:/<CR>
:  echo "Not found"<CR>
:endtry<CR>
```

### Exercise 28
**Title:** The Finally Clause
**Concept:** Exceptions
**Task:** Write a `try` block that echoes `"Try"`, followed by a `finally` block that echoes `"Cleanup"`.
**Solution:**
```vim
:try<CR>
:  echo "Try"<CR>
:finally<CR>
:  echo "Cleanup"<CR>
:endtry<CR>
```

### Exercise 29
**Title:** Appending Comments to Commands
**Concept:** Various remarks
**Task:** Map `<F2>` to `o#include` and append a comment `" insert include` on the same line safely.
**Solution:**
```vim
:map <F2> o#include|" insert include<CR>
```

### Exercise 30
**Title:** Script-Local Mapping
**Concept:** Plugin writing
**Task:** Define a script-local mapping for `<SID>Add` that calls a script-local function `s:Add()`.
**Solution:**
```vim
:noremap <SID>Add :call <SID>Add()<CR>
```

### Exercise 31
**Title:** Filetype Plugin Settings
**Concept:** Filetype plugins
**Task:** Within a filetype plugin, securely set the `textwidth` option to 70 only for the current buffer.
**Solution:**
```vim
:setlocal textwidth=70<CR>
```

### Exercise 32
**Title:** Autoloading Functions
**Concept:** Library scripts
**Task:** Call an autoloaded function named `myfunc` from a script named `mylib.vim` located in the `autoload` directory.
**Solution:**
```vim
:call mylib#myfunc()<CR>
```
