# Chapter 23: Editing other files — Practice Worksheet

## Introduction
This worksheet provides practical exercises to master editing non-ordinary files in Vim, as covered in Chapter 23 of the Vim User Manual. You will learn to handle different file formats (DOS, Mac, Unix), edit files over the network, use encryption, manipulate binary files, and work with compressed archives transparently.

## Quick Reference
- `:set fileformat?` : Check current file format.
- `:set fileformats=unix,dos` : Set the order of formats Vim tries.
- `:edit ++ff=unix file.txt` : Force editing a file in Unix format.
- `gf` : Open the URL under the cursor.
- `CTRL-W f` : Open URL under cursor in a new window.
- `vim -x file.txt` : Start editing a file with encryption.
- `:X` : Encrypt the current file.
- `vim -n file.txt` : Edit without a swap file.
- `vim -b datafile` : Start editing a binary file.
- `:set display=uhex` : Display unprintable characters in hex.
- `ga` : Show ascii, hex, and octal value of character under cursor.
- `g CTRL-G` : Show byte position.
- `2345go` : Go to byte 2345.
- `:%!xxd` : Convert binary file to hex dump.
- `:%!xxd -r` : Convert hex dump back to binary.

## Exercises

### Exercise 1: Check Current File Format
**Concept**: Knowing the current line-break format of the file.
**Task**: Check the file format of the currently opened file.
```vim
:set fileformat?
```

### Exercise 2: Configure File Format Detection
**Concept**: Configuring Vim to automatically detect Unix and DOS formats.
**Task**: Tell Vim to try Unix format first, then MS-DOS format when editing new files.
```vim
:set fileformats=unix,dos
```

### Exercise 3: Enable Mac Format Detection
**Concept**: Mac format (`<CR>` only) is not checked by default on Unix.
**Task**: Append "mac" to the list of formats Vim tries to detect.
```vim
:set fileformats+=mac
```

### Exercise 4: Overrule Format (Unix)
**Concept**: Forcing Vim to treat a file as a specific format, overriding auto-detection.
**Task**: Edit `file.txt` forcing the format to Unix.
```vim
:edit ++ff=unix file.txt
```

### Exercise 5: Overrule Format (DOS)
**Concept**: Viewing the raw `^M` characters in a DOS file by forcing Unix format, or just forcing DOS format.
**Task**: Edit `data.csv` forcing the format to MS-DOS.
```vim
:edit ++ff=dos data.csv
```

### Exercise 6: Overrule Format (Mac)
**Concept**: Overruling format to handle old Mac text files.
**Task**: Edit `script.sh` forcing the format to Mac.
```vim
:edit ++ff=mac script.sh
```

### Exercise 7: Overrule Format (Long form)
**Concept**: Using the full option name to overrule the format.
**Task**: Edit `notes.txt` forcing the format to Unix using the long argument name.
```vim
:edit ++fileformat=unix notes.txt
```

### Exercise 8: Convert DOS to Unix
**Concept**: Changing the line endings of an existing file.
**Task**: Change the format of the current DOS file to Unix and save it.
```vim
:set fileformat=unix
:write
```

### Exercise 9: Convert Unix to DOS
**Concept**: Changing line endings for compatibility with older Windows software.
**Task**: Change the format of the current Unix file to DOS and save it.
```vim
:set fileformat=dos
:write
```

### Exercise 10: Open URL Under Cursor
**Concept**: Downloading and editing a file referred to by a URL in the text.
**Task**: With the cursor on an ftp:// URL, open that file in Vim.
```vim
gf
```

### Exercise 11: Open URL in New Window
**Concept**: Opening a network file without replacing the current buffer.
**Task**: With the cursor on a URL, open the file in a new split window.
```vim
<C-w>f
```

### Exercise 12: Edit File over FTP
**Concept**: Using netrw plugin to edit files remotely.
**Task**: Open `README` from the public Vim ftp server directly.
```vim
:edit ftp://ftp.vim.org/pub/vim/README
```

### Exercise 13: Edit File over SCP
**Concept**: Securely editing a remote file via SSH/SCP.
**Task**: Edit `config.yml` in your home directory on a remote server `myserver`.
```vim
:edit scp://myserver/config.yml
```

### Exercise 14: Read File over HTTP
**Concept**: Downloading read-only content via HTTP using wget underneath.
**Task**: Open a webpage source code read-only in Vim.
```vim
:edit http://example.com/index.html
```

### Exercise 15: Start Encrypted Session
**Concept**: Protecting file contents with a symmetric key.
**Task**: Start Vim from the command line to edit a new encrypted file called `secret.txt`.
```bash
vim -x secret.txt
```

### Exercise 16: Encrypt an Existing Buffer
**Concept**: Applying encryption to a file you are already editing in plaintext.
**Task**: Prompt for an encryption key for the current file.
```vim
:X
```

### Exercise 17: Remove Encryption
**Concept**: Decrypting a file permanently.
**Task**: Disable encryption for the current file so it saves as plaintext next time.
```vim
:set key=
```

### Exercise 18: Edit Securely Without Swap (Command Line)
**Concept**: Preventing the plaintext swap file from being written to disk while editing an encrypted file.
**Task**: Start Vim from the command line to edit `secret.txt` encrypted, without using a swap file.
```bash
vim -x -n secret.txt
```

### Exercise 19: Disable Swap File in Session
**Concept**: Disabling the swap file for the current buffer to increase security (or reduce disk writes).
**Task**: Turn off the swap file for the local buffer.
```vim
:setlocal noswapfile
```

### Exercise 20: Start Binary Editing
**Concept**: Editing a binary file without Vim corrupting it with newline insertions or format conversions.
**Task**: Start Vim from the command line to edit `datafile.bin` in binary mode.
```bash
vim -b datafile.bin
```

### Exercise 21: Display Unprintable Characters in Hex
**Concept**: Making raw binary bytes visible on the screen.
**Task**: Change the display setting to show unprintable characters in hexadecimal format.
```vim
:set display=uhex
```

### Exercise 22: Show Character Value
**Concept**: Inspecting the exact value of a byte.
**Task**: Show the ASCII, Hex, and Octal value of the character currently under the cursor.
```vim
ga
```

### Exercise 23: Disable Line Wrapping for Binary
**Concept**: Binary files lack normal line breaks; wrapping makes them messy.
**Task**: Turn off line wrapping.
```vim
:set nowrap
```

### Exercise 24: View Byte Position
**Concept**: Finding exact byte offsets in a binary file.
**Task**: Display the current byte position and total bytes in the file.
```vim
g<C-g>
```

### Exercise 25: Jump to Byte Offset
**Concept**: Navigating to a specific byte address in binary mode.
**Task**: Jump exactly to the 2345th byte in the file.
```vim
2345go
```

### Exercise 26: Jump to Another Byte Offset
**Concept**: Practicing byte navigation.
**Task**: Jump to the 100th byte in the file.
```vim
100go
```

### Exercise 27: Create Hex Dump
**Concept**: Using the external `xxd` tool to edit binary files comfortably.
**Task**: Filter the entire buffer through `xxd` to convert it to a hex dump.
```vim
:%!xxd
```

### Exercise 28: Revert Hex Dump to Binary
**Concept**: Applying changes made in the hex dump back to raw binary bytes.
**Task**: Filter the entire buffer through `xxd -r` to convert it back to binary.
```vim
:%!xxd -r
```

### Exercise 29: Replace a Byte in Hex Mode
**Concept**: Modifying binary data correctly.
**Task**: Enter replace mode to change a byte value in the hex dump representation without shifting data.
```vim
R
```

### Exercise 30: Edit Compressed File (gzip)
**Concept**: The gzip plugin handles decompression/compression automatically.
**Task**: Open a gzipped archive `archive.txt.gz` directly in Vim.
```bash
vim archive.txt.gz
```

### Exercise 31: Edit Compressed File (bzip2)
**Concept**: Vim supports multiple compression algorithms.
**Task**: Open a bzip2 compressed file `data.csv.bz2` directly.
```bash
vim data.csv.bz2
```

### Exercise 32: Overrule Encoding
**Concept**: Besides fileformat, encoding can also be overruled using the `++` syntax.
**Task**: Edit `file.txt` forcing the encoding to be overruled (e.g. using `++enc=utf-8`).
```vim
:edit ++enc=utf-8 file.txt
```
