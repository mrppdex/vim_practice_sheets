# Chapter 90: Installing Vim — Practice Worksheet

## Introduction
This worksheet provides practical exercises based on Vim User Manual Chapter 90: Installing Vim. It covers compiling from source, configuring installation options, dealing with Windows vs. Unix differences, upgrading securely, and resolving common installation issues.

## Quick Reference
- **Compile and Test:** `make`, `make test`, `make install`
- **Dry-run Install:** `make -n install`
- **Configure Features:** `./configure --with-features=huge --disable-gui`
- **Verify Runtime:** `:echo $VIMRUNTIME`, `vim -V`
- **Key Mappings Fix:** `:set t_kb=^V<BS>`, `:set t_kD=^V<Del>`

## Exercises

### Exercise 1: Identify Installation Directories
**Concept:** Unix system-wide vs. single user installation paths.
**Task:** Identify the typical base directory for a system-wide Unix installation, and the subdirectories where files go for a single-user installation in `$HOME`.
**Solution:**
```text
System-wide base directory: /usr/local
Single user subdirectories: bin and shared/vim (under the home directory)
```

### Exercise 2: Download Location for Binaries
**Concept:** Precompiled binaries availability.
**Task:** What URL should you visit to find precompiled binaries for Unix systems if you don't want to compile from source?
**Solution:**
```text
http://www.vim.org/binaries.html
```

### Exercise 3: Dependencies for Compiling
**Concept:** Compiling from sources requirements.
**Task:** List the three main requirements needed to compile and install Vim from source on a Unix system.
**Solution:**
```text
- A C compiler (GCC preferred)
- The GZIP program (or bzip2 depending on the archive)
- The Vim source and runtime archives
```

### Exercise 4: Extracting a Large bz2 Archive
**Concept:** Unpacking the bz2 source archive.
**Task:** Write the pipeline command to decompress and extract the `vim-6.1.tar.bz2` archive in one step using `bzip2` and `tar`.
**Solution:**
```bash
bzip2 -d -c path/vim-6.1.tar.bz2 | tar xf -
```

### Exercise 5: Extracting Split gzip Archives
**Concept:** Unpacking multiple gz source and runtime archives.
**Task:** Write the pipeline commands to extract the split source and runtime files (`vim-6.1-src1.tar.gz`, `vim-6.1-rt1.tar.gz`).
**Solution:**
```bash
gzip -d -c path/vim-6.1-src1.tar.gz | tar xf -
gzip -d -c path/vim-6.1-rt1.tar.gz | tar xf -
```

### Exercise 6: Prepare Compilation Directory
**Concept:** Setting up a workspace for compilation.
**Task:** Create a top-level directory named `vim` in your home directory and navigate into it.
**Solution:**
```bash
mkdir ~/vim
cd ~/vim
```

### Exercise 7: Compile with Default Features
**Concept:** Basic compilation.
**Task:** Assuming you are in the `vim61/src` directory and your environment is set up properly, run the command that runs configure and compiles everything with default options.
**Solution:**
```bash
make
```

### Exercise 8: Test the Compilation
**Concept:** Running the built-in test suite.
**Task:** Before installing, run the command to execute the test scripts to verify the compiled Vim works correctly.
**Solution:**
```bash
make test
```

### Exercise 9: Interpret Test Output
**Concept:** Understanding `make test` results.
**Task:** What message should you expect to see at the end of the test output if the compilation was successful?
**Solution:**
```text
test results:
ALL DONE
```

### Exercise 10: Configure Makefile for Home Directory Install
**Concept:** Installing Vim locally via `Makefile` editing.
**Task:** When editing the `Makefile` to install Vim in your home directory, what specific line must you search for and uncomment?
**Solution:**
```text
Remove the '#' at the start of:
#prefix = $(HOME)
```

### Exercise 11: Execute the Installation
**Concept:** Installing the compiled binaries and runtime files.
**Task:** Run the command to move all the relevant compiled files to the right place on your system.
**Solution:**
```bash
make install
```

### Exercise 12: Verify Runtime Files inside Vim
**Concept:** Checking installation integrity from within Vim.
**Task:** Open Vim and run two simple Ex commands to check if Vim can successfully locate its runtime files.
**Solution:**
```vim
:help
:syntax enable
```

### Exercise 13: Check the VIMRUNTIME Variable
**Concept:** Inspecting the runtime path.
**Task:** Write the Ex command to print out the directory where Vim is currently looking for runtime files.
**Solution:**
```vim
:echo $VIMRUNTIME
```

### Exercise 14: Verbose Startup
**Concept:** Debugging Vim startup issues.
**Task:** Start Vim from the terminal with an argument that displays what happens during startup to help debug runtime path issues.
**Solution:**
```bash
vim -V
```

### Exercise 15: Configure Custom Install Prefix
**Concept:** Using configure script options.
**Task:** Run the `configure` script to explicitly set the top directory where Vim should be installed to `/opt/vim`.
**Solution:**
```bash
./configure --prefix=/opt/vim
```

### Exercise 16: Compile Minimal Vim
**Concept:** Restricting features during compilation.
**Task:** Run the `configure` script to compile Vim with many features disabled (minimal profile).
**Solution:**
```bash
./configure --with-features=tiny
```

### Exercise 17: Compile Maximum Features Vim
**Concept:** Enabling all possible features during compilation.
**Task:** Run the `configure` script to compile Vim with most features enabled.
**Solution:**
```bash
./configure --with-features=huge
```

### Exercise 18: Enable Interpreters
**Concept:** Adding language interpreter support.
**Task:** Run the `configure` script to enable the Perl interface for Vim.
**Solution:**
```bash
./configure --enable-perlinterp
```

### Exercise 19: Disable GUI and X-Windows
**Concept:** Speeding up console Vim startup.
**Task:** Run the `configure` script to disable both the GUI interface and X-windows features so Vim doesn't try connecting to the X server.
**Solution:**
```bash
./configure --disable-gui --without-x
```

### Exercise 20: List All Configure Options
**Concept:** Finding available compilation features.
**Task:** Run the command to see the entire list of options and features that can be passed to the configure script.
**Solution:**
```bash
./configure --help
```

### Exercise 21: MS-Windows Zip Archive Types
**Concept:** Choosing the right Windows binary.
**Task:** Which zip archive should you download for a 32-bit MS-Windows console version to use on Win NT/2000/XP?
**Solution:**
```text
vim61w32.zip
```

### Exercise 22: MS-Windows OLE Version
**Concept:** Understanding Windows OLE support.
**Task:** What is the specific archive name for the MS-Windows GUI version that includes OLE support for interfacing with other applications, and what is its main drawback?
**Solution:**
```text
Archive: gvim61ole.zip
Drawback: Uses more memory.
```

### Exercise 23: Installing on MS-Windows
**Concept:** MS-Windows manual zip installation.
**Task:** After extracting the `gvim61.zip` and `vim61rt.zip` files into `c:\vim\vim61`, what program do you run from that directory to carry out the installation setup?
**Solution:**
```cmd
install
```

### Exercise 24: Deleting Old Unix Runtime Files
**Concept:** Manual cleanup of old Unix versions.
**Task:** Write the shell command to forcefully remove the old Vim 5.8 runtime files located in `/usr/local/share/vim/vim58`.
**Solution:**
```bash
rm -rf /usr/local/share/vim/vim58
```

### Exercise 25: Install Test Version Safely
**Concept:** Trying new versions without overwriting old ones.
**Task:** Run the `configure` command to prepare a new compilation of Vim that will be named `vim6` so it doesn't overwrite your existing `vim` binary.
**Solution:**
```bash
./configure --with-vim-name=vim6
```

### Exercise 26: Dry-run the Installation
**Concept:** Safely checking what files will be copied.
**Task:** Before running `make install`, execute the command to perform a dry run and check that no valuable existing files will be overwritten.
**Solution:**
```bash
make -n install
```

### Exercise 27: Switch to New Version
**Concept:** Promoting a test version to default.
**Task:** After testing your new `/usr/local/bin/vim6` installation, rename the binary to replace the standard `vim` executable.
**Solution:**
```bash
mv /usr/local/bin/vim6 /usr/local/bin/vim
```

### Exercise 28: Configure Vim for Non-Root User
**Concept:** Installing without system privileges.
**Task:** You do not have root privileges. Run the configuration command to install Vim in `$HOME/vim`.
**Solution:**
```bash
./configure --prefix=$HOME
```

### Exercise 29: Check Terminal Type
**Concept:** Fixing color and display issues.
**Task:** The colors are wrong on your Unix screen. Write the shell command to check your terminal settings.
**Solution:**
```bash
echo $TERM
```

### Exercise 30: Fix Backspace Key
**Concept:** Manual keycode mapping.
**Task:** Your Backspace key isn't working correctly. Write the exact Vim command to manually map the backspace terminal code, pressing CTRL-V then the Backspace key.
**Solution:**
```vim
:set t_kb=^V<BS>
```

### Exercise 31: Fix Delete Key
**Concept:** Manual keycode mapping for Delete.
**Task:** Your Delete key isn't working correctly. Write the exact Vim command to manually map the delete terminal code, pressing CTRL-V then the Delete key.
**Solution:**
```vim
:set t_kD=^V<Del>
```

### Exercise 32: RedHat Missing Features
**Concept:** Package manager caveats.
**Task:** You are using RedHat Linux and your Vim lacks syntax highlighting. What specific RPM package name should you look for to install a fully featured Vim?
**Solution:**
```text
Vim-enhanced-version.rpm
```

### Exercise 33: Uninstalling via Make
**Concept:** Automated removal of compiled Vim.
**Task:** If you still have the source files you used to compile Vim, what command can you run in the source directory to completely uninstall Vim?
**Solution:**
```bash
make uninstall
```

### Exercise 34: Uninstalling Windows GUI Vim
**Concept:** Removing Vim on MS-Windows.
**Task:** What program should you run to uninstall Vim if you installed it using the self-installing archive (`gvim61.exe`)?
**Solution:**
```cmd
uninstall-gui
```

### Exercise 35: Uninstalling Windows Zip Vim
**Concept:** Removing registry entries for Zip installations.
**Task:** What program should you run to uninstall Vim's registry entries if you installed it using the manual zip archives?
**Solution:**
```cmd
uninstal
```
