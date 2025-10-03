# Build Guide

Step-by-step instructions to build and run the Quasar Compiler project.
🏠 [Home](Home) | 📖 [Language](Language Specification) | 🏗️ [Architecture](Compiler Architecture) | 📝 [Examples](Code Examples)

---

### **Table of Contents**

1.  [Overview](#overview)
2.  [System Requirements](#system-requirements)
3.  [Setting Up the Environment](#setting-up-the-environment)
4.  [Cloning the Repository](#cloning-the-repository)
5.  [Building the Quasar Compiler](#building-the-quasar-compiler)
6.  [Compiling and Running a Quasar Program](#compiling-and-running-a-quasar-program)
7.  [Troubleshooting Common Build Issues](#troubleshooting-common-build-issues)

---

### **1.0 Overview**

This guide provides comprehensive instructions for setting up your development environment, building the Quasar Compiler from its source code, and then using the compiler to translate and execute Quasar language programs. The compiler is designed to operate within a **32-bit MinGW environment**, which is crucial for generating compatible 32-bit x86 assembly code.

Following this guide ensures that you can successfully compile the compiler itself, and then use it to demonstrate the full compilation pipeline from Quasar source code to executable assembly.

---

### **2.0 System Requirements**

Ensure your system meets the following prerequisites before proceeding with the build process.

#### **2.1 Operating System**

* **Primary Development Target:** Windows (using MinGW or MSYS2 for a Unix-like environment).
* **Secondary Support:** Linux, macOS (may require specific 32-bit development packages and libraries).

#### **2.2 Essential Tools**

* **GCC (GNU Compiler Collection):** Version 7.0 or newer. Crucial for compiling the C source files and linking the final executable. Must support 32-bit compilation (`-m32` flag).
* **Flex:** Version 2.6 or newer. The lexical analyzer generator.
* **Bison:** Version 3.0 or newer. The parser generator.
* **Git:** For cloning the project repository.
* **Make (Optional but Recommended):** For automating the build process if a `Makefile` is provided (which is recommended for this project).

#### **2.3 Environment Specific Notes**

* **Windows:**
    * **MSYS2:** Highly recommended. Provides a Unix-like environment on Windows, including `bash`, `make`, `gcc` (with MinGW-w64 toolchains), `flex`, and `bison`.
    * **Installation:** When installing `MSYS2`, ensure you select and install the `mingw-w64-i686-gcc`, `flex`, and `bison` packages.

* **Linux/macOS:**
    * **32-bit Support:** You may need to install specific packages for 32-bit development. For Debian/Ubuntu, this often includes `gcc-multilib`. For macOS, the Xcode command line tools are usually sufficient, but explicit 32-bit libraries might be tricky depending on the OS version.

---

### **3.0 Setting Up the Environment**

#### **3.1 Install Git**

If you don't have Git installed, download it from [git-scm.com](https://git-scm.com/downloads) and follow the installation instructions.

#### **3.2 Install MSYS2 (Windows Only)**

1.  Download the `msys2-x86_64-...exe` installer from [msys2.org](https://www.msys2.org/).
2.  Run the installer and follow the prompts.
3.  After installation, open the **MSYS2 MinGW 32-bit** terminal (start menu entry).
4.  Update MSYS2 packages:
    ```bash
    pacman -Syu
    ```
    You might need to close and reopen the terminal and run `pacman -Su` again.
5.  Install the required build tools:
    ```bash
    pacman -S --needed base-devel mingw-w64-i686-toolchain flex bison
    ```
    Confirm installation by typing `Y` when prompted.

#### **3.3 Install Build Tools (Linux/macOS)**

* **Linux (Debian/Ubuntu):**
    ```bash
    sudo apt update
    sudo apt install build-essential flex bison git gcc-multilib
    ```
* **macOS:**
    ```bash
    xcode-select --install
    brew install flex bison git
    ```
    *(Note: Ensure your `PATH` includes the brewed Flex/Bison if they aren't the system defaults.)*

---

### **4.0 Cloning the Repository**

Navigate to your desired directory and clone the Quasar Compiler repository using Git.

```bash
git clone [https://github.com/Siddhantbht02/Compiler.git](https://github.com/Siddhantbht02/Compiler.git)
cd Compiler
5.0 Building the Quasar Compiler
This section details the manual steps to build the compiler executable (a.exe or compiler.exe).

Step 1: Generate Parser and Scanner Source Files
Bison and Flex are used to generate C source files (y.tab.c, y.tab.h, lex.yy.c) from their respective grammar and lexical specifications. These generated files contain the core logic for the lexical and syntax analysis phases.

Bash

bison -dy compiler-src/parser.y
flex compiler-src/scanner.l
bison -dy compiler-src/parser.y: Generates y.tab.c (parser implementation) and y.tab.h (token definitions) from parser.y.

flex compiler-src/scanner.l: Generates lex.yy.c (lexer implementation) from scanner.l.

Step 2: Compile the Quasar Compiler
All generated and hand-written C source files are compiled and linked together to create the compiler executable.

Bash

gcc -m32 -o compiler.exe y.tab.c lex.yy.c compiler-src/symtab.c compiler-src/semantic.c compiler-src/ast_printer.c compiler-src/icg.c compiler-src/codegen.c compiler-src/main.c
-m32: Ensures that the compiler itself is built as a 32-bit executable, which is consistent with the target assembly.

-o compiler.exe: Specifies the output executable name as compiler.exe.

The subsequent arguments list all .c files required for the compilers core logic.

6.0 Compiling and Running a Quasar Program
Once the compiler.exe has been successfully built, you can use it to translate your Quasar source code.

Step 1: Place Your Quasar Source File
Ensure your Quasar program file (e.g., input.lang or any file from the examples/ directory) is accessible from where you run compiler.exe. For simplicity, you can copy an example file to the root of your project or modify main.c to specify a different path.

Default behavior assumes input.lang is in the same directory as compiler.exe or a path is provided if main.c is modified.

Step 2: Run the Quasar Compiler
Execute the compiler.exe. This will read your Quasar source file, perform all compilation phases, and generate the 32-bit x86 assembly file (output.s).

Bash

./compiler.exe
Input: input.lang (or specified file)

Output: output.s (32-bit x86 assembly code)

Step 3: Build the Final Executable
The generated output.s assembly file needs to be assembled and linked with a C host program (compiler-src/main.c) to create a runnable native executable. The main.c acts as a simple wrapper to call the compiled Quasar code.

Bash

gcc -m32 -o final_program.exe compiler-src/main.c output.s
-m32: Essential for linking 32-bit assembly with a 32-bit C wrapper.

-o final_program.exe: Specifies the name of the final executable.

compiler-src/main.c: The C program that interacts with your compiled Quasar code.

output.s: The assembly file generated by your compiler.exe.

Step 4: Execute the Quasar Program
Run the final_program.exe to see the result of your Quasar code.

Bash

./final_program.exe
This will print any output generated by print statements in your Quasar code and return the value specified by your return statement to the system.

7.0 Troubleshooting Common Build Issues
"command not found: bison" / "command not found: flex":

Solution: Ensure Flex and Bison are correctly installed and their executables are in your system's PATH. For MSYS2, make sure you're in the "MinGW 32-bit" terminal.

"fatal error: ...: No such file or directory":

Solution: Double-check file paths. Make sure you are running commands from the project root and that compiler-src/ prefix is correctly used for source files.

"undefined reference to yyerror" / "undefined reference to yylex":

Solution: This typically means y.tab.c or lex.yy.c were not included in your gcc compilation command (Step 2 of "Building the Quasar Compiler").

"ld: cannot find -lXXX":

Solution: Missing libraries. For 32-bit builds on Linux, ensure gcc-multilib or similar packages are installed.

"invalid register name for 'mov'":

Solution: This indicates an issue in the code generation phase (codegen.c), likely an incorrect assembly instruction or operand format. Verify the AT&T syntax.

"Segmentation fault (core dumped)":

Solution: This is a runtime error. It could stem from issues in your compiler (e.g., incorrect AST traversal, symbol table corruption) or in the generated assembly code (e.g., stack imbalance, invalid memory access). Use a debugger (like gdb) on compiler.exe or final_program.exe to trace the execution.