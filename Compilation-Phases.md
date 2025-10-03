# Quasar Compilation Phases

🏠 [Home](Home) | 🏗️ [Architecture](Compiler Architecture) | 📖 [Language](Language Specification) | 📝 [Examples](Code Examples)

---

## Table of Contents

1. [Overview](#overview)  
2. [Phase 1: Lexical Analysis](#phase-1-lexical-analysis)  
3. [Phase 2: Syntax Analysis & AST Generation](#phase-2-syntax-analysis--ast-generation)  
4. [Phase 3: Semantic Analysis](#phase-3-semantic-analysis)  
5. [Phase 4: Intermediate Code Generation](#phase-4-intermediate-code-generation)  
6. [Phase 5: Final Code Generation](#phase-5-final-code-generation)  

---

## Overview

The Quasar Compiler transforms source code into an executable program through a sequence of five distinct phases. Each phase takes the output of the previous one, performs a specific transformation or analysis, and passes its result to the next. This modular pipeline ensures a clean separation of concerns, making the compiler easier to design, implement, and debug.

This document provides an in-depth look at the responsibilities, inputs, processes, and outputs of each individual phase.

---

## Phase 1: Lexical Analysis

The first phase of the compiler is responsible for breaking down the raw source code text into a stream of meaningful tokens.

- **Module:** `scanner.l`  
- **Tool:** Flex (A lexical analyzer generator)

|   |   |
| :--- | :--- |
| **Input** | A raw stream of characters from the `input.lang` source file. |
| **Process** | The lexer uses a set of regular expressions to identify and categorize sequences of characters into tokens. Whitespace, newlines, and comments are discarded. Each recognized lexeme is converted into a token with a type (`KEYWORD`, `IDENTIFIER`, `INTEGER_LITERAL`) and sometimes a value. |
| **Output** | A linear stream of tokens representing the code vocabulary. |

### Example Transformation

**Input Code (`input.lang`):**
// Calculate result
let result = 10 + 20;

text

**Output Token Stream:**
[KEYWORD_LET] [IDENTIFIER, "result"] [OPERATOR_ASSIGN] [INT_LIT, 10] [OPERATOR_PLUS] [INT_LIT, 20] [SEMICOLON]

text

---

## Phase 2: Syntax Analysis & AST Generation

This phase validates the grammatical structure of the token stream and organizes it into a tree.

- **Module:** `parser.y`  
- **Tool:** Bison (A parser generator)

|   |   |
| :--- | :--- |
| **Input** | Stream of tokens from the Lexical Analyzer |
| **Process** | The parser applies Quasar grammar rules. On success, it builds an **Abstract Syntax Tree (AST)** that represents hierarchy and operator precedence. Errors in token sequence produce syntax errors. |
| **Output** | A complete Abstract Syntax Tree (AST). |

### Example Transformation

**Input Tokens:**
[KEYWORD_LET] [IDENTIFIER, "result"] [OPERATOR_ASSIGN] [INT_LIT, 10] [OPERATOR_PLUS] [INT_LIT, 20] [SEMICOLON]

text

**Output AST (Conceptual):**
VAR_DECL ("result")
|
ASSIGNMENT (=)
/
IDENTIFIER BINARY_OP (+)
/
INT_LIT(10) INT_LIT(20)

text

---

## Phase 3: Semantic Analysis

Checks the AST for logical and contextual correctness based on language rules.

- **Modules:** `semantic.c`, `symtab.c`  

|   |   |
| :--- | :--- |
| **Input** | Abstract Syntax Tree (AST) |
| **Process** | AST walker validates: <br> **1. Scope management** (variable visibility) <br> **2. Type checking** (valid types in operations) <br> **3. Declaration analysis** (variables declared before use). <br> Each node is annotated with its type. |
| **Output** | A validated, type-annotated AST. Compilation halts on errors. |

### Example Transformation

**Input Node:**
BINARY_OP (+) with children: INT_LIT(10), INT_LIT(20)

text

**Output Annotated Node:**
BINARY_OP (+), computed_type: Int

text

---

## Phase 4: Intermediate Code Generation

Converts the AST into a simpler intermediate representation.

- **Module:** `icg.c`

|   |   |
| :--- | :--- |
| **Input** | Validated AST |
| **Process** | AST walker outputs **Three-Address Code (TAC)** with temporaries. Complex expressions become stepwise TAC. Control flow becomes labels and jumps. |
| **Output** | Linear list of TAC instructions (quadruples). |

### Example Transformation

**Source:**  
result = (10 + 20) * 3;

text

**TAC Output:**
t0 = 10 + 20
t1 = t0 * 3
result = t1

text

---

## Phase 5: Final Code Generation

Generates assembly code for the target architecture.

- **Module:** `codegen.c`

|   |   |
| :--- | :--- |
| **Input** | TAC instructions |
| **Process** | Performs: <br> **1. Instruction Selection** (map TAC to assembly) <br> **2. Register Allocation** (use CPU registers like `%eax`) <br> **3. Address Generation** (emit operand syntax, data, and text sections). Function prologue and epilogue are added. |
| **Output** | A complete assembly file `output.s`. |

### Example Transformation

**Input TAC:**  
t0 = 10 + 20

text

**Output Assembly (`output.s`):**
text
movl $10, %eax
addl $20, %eax
movl %eax, t0