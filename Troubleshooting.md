# Troubleshooting Guide

A guide to common issues, errors, and solutions for the Quasar Compiler project.
🏠 [Home](Home) | 📖 [Language](LanguageSpecification) | 🏗️ [Architecture](CompilerArchitecture) | 🔧 [Phases](CompilationPhases)

---

### **Table of Contents**

1.  [Overview](#overview)
2.  [Build-Time Errors](#build-time-errors)
    2.1  [Toolchain Errors: `command not found`](#toolchain-errors-command-not-found)
    2.2  [Linker Errors: `undefined reference`](#linker-errors-undefined-reference)
    2.3  [Assembler Errors: `junk at end of line`](#assembler-errors-junk-at-end-of-line)
3.  [Runtime Errors](#runtime-errors)
    3.1  [Program Hangs or Produces No Output](#program-hangs-or-produces-no-output)
    3.2  [Incorrect Numerical Output](#incorrect-numerical-output)
    3.3  [Silent Crash (Blank Output)](#silent-crash-blank-output)
4.  [General Debugging Tips](#general-debugging-tips)

---

### **1.0 Overview**

This document provides solutions for common problems that may arise while building the Quasar compiler or compiling and running a Quasar program. Errors are categorized into **Build-Time Errors** (problems that occur when compiling the compiler or the final program) and **Runtime Errors** (problems that occur when executing `final_program.exe`).

---

### **2.0 Build-Time Errors**

These errors occur in the terminal when you are running commands like `bison`, `flex`, or `gcc`.

#### **2.1 Toolchain Errors: `command not found`**

* **Error Message:**
    ```
    bash: bison: command not found
    bash: flex: command not found
    bash: gcc: command not found
    ```
* **Cause:** The required build tools (Bison, Flex, or GCC) are either not installed or their locations are not in your system's `PATH` environment variable.
* **Solution:**
    1.  **Ensure Installation:** Verify that you have a complete MinGW toolchain installed, preferably via **MSYS2** as recommended in the [Build Guide](Build-Guide).
    2.  **Use the Correct Terminal:** Always use the **MSYS2 MINGW terminal** (32-bit or 64-bit depending on your installation). This terminal is specifically configured to find the installed tools. The standard Windows Command Prompt (`cmd.exe`) or PowerShell will not work without manual `PATH` configuration.
    3.  **Check `PATH` (if not using MSYS2):** If you are using a different MinGW distribution, you must manually add the `bin` directory of your MinGW installation (e.g., `C:\MinGW\bin`) to your Windows `PATH` environment variable.

#### **2.2 Linker Errors: `undefined reference`**

This is the most common linking error and can have several causes.

* **Error Message 1:**
    ```
    undefined reference to `_my_program`
    ```
* **Cause:** The C code (`main.c`) is trying to call a function named `_my_program`, but the linker cannot find a function with that exact name in the assembly object file (`output.o`). This is usually due to a name mismatch.
* **Solution:**
    1.  Ensure your code generator (`codegen.c`) defines the function with a leading underscore: `.globl _my_program` and `_my_program:`.
    2.  Ensure your C wrapper (`main.c`) declares the function with a leading underscore: `extern int _my_program();`.
    3.  Perform a **clean build** by running `make clean` (or deleting all `.o` and `.exe` files) before rebuilding. This prevents you from linking against an old, incorrect version of `output.o`.

* **Error Message 2:**
    ```
    undefined reference to `printf` (or `display`)
    ```
* **Cause:** Your generated assembly code (`output.s`) is trying to call a C function (like `printf` or a custom `display` function), but the linker is not including the necessary C libraries or object files where that function is defined.
* **Solution:**
    * **Use the correct link command.** Do not link the object files (`.o`) separately. Use the all-in-one command that processes the source files directly, as this signals to GCC to include the C Standard Library automatically:
        ```bash
        # Correct final link command
        gcc -m32 -o final_program.exe main.c output.s
        ```

#### **2.3 Assembler Errors: `junk at end of line`**

* **Error Message:**
    ```
    output.s: Assembler messages:
    output.s:8: Error: bad or irreducible absolute expression
    output.s:8: Error: junk at end of line, first unrecognized character is `,'
    ```
* **Cause:** The `codegen.c` module is generating an assembly file (`output.s`) with invalid syntax. This is almost always caused by trying to declare a variable with spaces in its name (e.g., `.comm hello world, 4, 4`).
* **Solution:**
    * Ensure your `codegen.c` correctly separates **string literals** from **variables and temporaries**. String literals should be placed in a `.rodata` section with simple labels (e.g., `.LC0`), while only valid identifiers (variables, temporaries) should be declared in the `.bss` section.

---

### **3.0 Runtime Errors**

These errors occur after you have successfully built `final_program.exe` and are trying to run it.

#### **3.1 Program Hangs or Produces No Output**

* **Symptom:** You run `./compiler.exe` (or `a.exe`) and the terminal shows a blank, blinking cursor and never finishes.
* **Cause:** This is a classic infinite loop in the lexer (`scanner.l`). The scanner is reaching the end of the input file but does not know how to correctly terminate.
* **Solution:**
    * Ensure the line `%option noyywrap` is present at the top of your `scanner.l` file. This is a directive that tells Flex to handle the end-of-file condition automatically and is the definitive fix for this issue.

#### **3.2 Incorrect Numerical Output**

* **Symptom:** The program runs and prints `Program returned: 0` when you expect a different number (e.g., `90`).
* **Cause:** This indicates a logical bug in the final code generation phase (`codegen.c`).
    * **Cause A (Incorrect Comparison):** Your relational operators (like `>`, `<`, `>=`) may have their operands swapped in the assembly generation, causing `if` statements to evaluate incorrectly. For example, generating code that checks `if (10 > 90)` instead of `if (90 > 10)`.
    * **Cause B (Return Value Overwritten):** There may be a stray instruction at the end of your generated assembly function that overwrites the correct result in the `%eax` register just before returning (e.g., `movl $0, %eax`).
* **Solution:**
    * Carefully inspect the `fprintf` statements in the `switch` block in `codegen.c`, especially for the relational operators (`TAC_GT`, `TAC_GTE`, etc.). Ensure the `cmpl` instruction has its arguments in the correct order.
    * Check the function epilogue (the `end_function:` label). The only instructions after this label should be `leave` and `ret`. Remove any instructions that modify `%eax`.

#### **3.3 Silent Crash (Blank Output)**

* **Symptom:** You run `./final_program.exe` and the terminal immediately goes to a new line with no output at all, not even from `print` statements.
* **Cause:** This is a critical runtime error, usually a **segmentation fault** caused by incorrect **stack alignment**. Modern C functions like `printf` often use SSE instructions that require the stack to be aligned to a 16-byte boundary. When your C `main` calls your assembly function, the stack becomes misaligned.
* **Solution:**
    * In `codegen.c`, at the beginning of your `_my_program` function (right after `movl %esp, %ebp`), add the following line to manually re-align the stack:
        ```assembly
        andl $-16, %esp
        ```
    * At the end of the function, replace `movl %ebp, %esp` and `popl %ebp` with a single `leave` instruction, which correctly restores the stack.

---

### **4.0 General Debugging Tips**

* **Use the `Makefile`:** The provided `Makefile` automates the entire build process. Using `make clean all` is the most reliable way to ensure you are always working with fresh, correctly compiled files and avoiding stale object file issues.
* **Inspect Generated Files:** If you suspect a bug, look at the generated files.
    * Open `output.s` to see if the generated assembly matches your expectations.
    * Open `y.tab.h` to see the integer values assigned to your tokens.
* **Use a Debugger:** You can use `gdb` (the GNU Debugger) to step through your compiler or your final program line by line to find the exact point of failure.
    * To prepare for debugging, compile with the `-g` flag: `gcc -g -m32 -o final_program.exe main.c output.s`.
    * Then run: `gdb final_program.exe`.