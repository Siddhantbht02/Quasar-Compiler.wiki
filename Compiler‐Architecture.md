# Compiler Architecture

<div align="center">

**Technical overview of the Quasar Compiler's design and implementation**

[🏠 Home](Home) | [📖 Language](Language-Specification) | [🔧 Phases](Compilation-Phases)

</div>

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture Diagram](#architecture-diagram)
3. [Design Principles](#design-principles)
4. [Module Structure](#module-structure)
5. [Data Structures](#data-structures)
6. [Compilation Pipeline](#compilation-pipeline)
7. [Technologies Used](#technologies-used)

---

## Overview

The Quasar Compiler implements a **classic five-phase compilation pipeline**, transforming high-level Quasar source code into executable 32-bit x86 assembly code. The architecture follows the **separation of concerns** principle, where each phase is independent and communicates through well-defined interfaces.

### Key Characteristics

- **Modular Design**: Each compilation phase is a separate module
- **Single-Pass Processing**: Each phase processes its input once
- **Intermediate Representations**: Multiple IRs bridge source and target
- **Symbol Table**: Centralized symbol management across phases
- **Error Handling**: Comprehensive error detection and reporting

---

## Architecture Diagram

```
┌─────────────────┐
│  input.lang     │  Source Code (Quasar Language)
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────────────────┐
│              PHASE 1: LEXICAL ANALYSIS              │
│                    (scanner.l)                      │
│  • Pattern matching with regular expressions        │
│  • Token generation                                 │
│  • Whitespace and comment removal                  │
└────────┬────────────────────────────────────────────┘
         │
         │ Token Stream
         ▼
┌─────────────────────────────────────────────────────┐
│         PHASE 2: SYNTAX ANALYSIS & PARSING          │
│                    (parser.y)                       │
│  • Grammar validation                               │
│  • AST construction                                 │
│  • Syntax error detection                           │
└────────┬────────────────────────────────────────────┘
         │
         │ Abstract Syntax Tree (AST)
         ▼
┌─────────────────────────────────────────────────────┐
│            PHASE 3: SEMANTIC ANALYSIS               │
│              (semantic.c, symtab.c)                 │
│  • Type checking                                    │
│  • Scope resolution                                 │
│  • Declaration validation                           │
│  • AST annotation                                   │
└────────┬────────────────────────────────────────────┘
         │
         │ Annotated AST + Symbol Table
         ▼
┌─────────────────────────────────────────────────────┐
│      PHASE 4: INTERMEDIATE CODE GENERATION          │
│                     (icg.c)                         │
│  • AST traversal                                    │
│  • TAC instruction generation                       │
│  • Control flow management                          │
│  • Temporary variable allocation                   │
└────────┬────────────────────────────────────────────┘
         │
         │ Three-Address Code (TAC)
         ▼
┌─────────────────────────────────────────────────────┐
│           PHASE 5: CODE GENERATION                  │
│                   (codegen.c)                       │
│  • TAC to assembly translation                      │
│  • Register allocation                              │
│  • Data section generation                          │
│  • x86 instruction selection                        │
└────────┬────────────────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│   output.s      │  32-bit x86 Assembly (AT&T syntax)
└─────────────────┘
```

---

## Design Principles

### 1. Modularity

Each compilation phase is implemented as an independent module with clear responsibilities:

```
scanner.l       → Lexical Analysis
parser.y        → Syntax Analysis
semantic.c      → Semantic Validation
icg.c           → IR Generation
codegen.c       → Target Code Generation
```

### 2. Separation of Concerns

- **Front-end** (Phases 1-3): Language-specific, source analysis
- **Middle-end** (Phase 4): Language and machine-independent optimization
- **Back-end** (Phase 5): Machine-specific code generation

### 3. Information Flow

Each phase:
1. Receives input from the previous phase
2. Performs its specialized transformation
3. Passes enriched output to the next phase
4. Maintains phase-specific data structures

### 4. Error Handling Strategy

- **Lexical errors**: Invalid tokens, malformed literals
- **Syntax errors**: Grammar violations, missing semicolons
- **Semantic errors**: Type mismatches, undeclared variables
- **Code generation errors**: Unsupported operations

---

## Module Structure

### File Organization

```
quasar-compiler/
├── scanner.l              # Flex lexical analyzer specification
├── parser.y               # Bison parser grammar specification
├── symtab.c / symtab.h    # Symbol table implementation
├── semantic.c / semantic.h # Semantic analysis engine
├── ast_printer.c / ast_printer.h  # AST visualization (debug)
├── icg.c / icg.h          # Intermediate code generator
├── codegen.c / codegen.h  # Assembly code generator
├── main.c                 # Host wrapper program
├── input.lang             # Source code input
└── output.s               # Generated assembly output
```

### Module Dependencies

```
┌──────────────┐
│   main.c     │  (Host program)
└──────┬───────┘
       │
       ▼
┌──────────────────────────────────────┐
│  y.tab.c (from parser.y)             │
│  ├─ Calls lexer (lex.yy.c)           │
│  ├─ Builds AST                        │
│  └─ Invokes semantic analysis         │
└──────┬───────────────────────────────┘
       │
       ├─→ symtab.c    (Symbol Table)
       ├─→ semantic.c  (Type Checking)
       ├─→ icg.c       (TAC Generation)
       └─→ codegen.c   (Assembly Output)
```

---

## Data Structures

### 1. Token Structure

```c
typedef struct {
    int type;          // Token type (IDENTIFIER, NUMBER, etc.)
    char* lexeme;      // Actual text
    int line;          // Line number for error reporting
    union {
        int int_val;
        double dub_val;
        char* str_val;
    } value;
} Token;
```

### 2. Abstract Syntax Tree (AST)

```c
typedef enum {
    NODE_PROGRAM,
    NODE_DECLARATION,
    NODE_ASSIGNMENT,
    NODE_IF_STMT,
    NODE_WHILE_LOOP,
    NODE_FOR_LOOP,
    NODE_BINARY_OP,
    NODE_UNARY_OP,
    NODE_IDENTIFIER,
    NODE_LITERAL,
    // ... more node types
} ASTNodeType;

typedef struct ASTNode {
    ASTNodeType type;
    DataType data_type;        // Annotated during semantic analysis
    union {
        struct {               // For binary operations
            struct ASTNode* left;
            struct ASTNode* right;
            char* op;
        } binary;
        struct {               // For declarations
            char* name;
            struct ASTNode* init;
        } declaration;
        // ... more node-specific data
    } data;
    int line_number;
} ASTNode;
```

### 3. Symbol Table

```c
typedef struct Symbol {
    char* name;
    DataType type;
    int scope_level;
    int is_const;
    int is_initialized;
    struct Symbol* next;  // For chaining
} Symbol;

typedef struct SymbolTable {
    Symbol* symbols[HASH_SIZE];
    struct SymbolTable* parent;  // For nested scopes
    int scope_level;
} SymbolTable;
```

### 4. Three-Address Code (TAC)

```c
typedef enum {
    TAC_ADD, TAC_SUB, TAC_MUL, TAC_DIV, TAC_MOD,
    TAC_ASSIGN,
    TAC_LABEL,
    TAC_GOTO,
    TAC_IFZ,      // If zero (conditional jump)
    TAC_PARAM,
    TAC_CALL,
    TAC_RETURN,
    // ... more opcodes
} TACOpcode;

typedef struct TACInstruction {
    TACOpcode op;
    char* arg1;
    char* arg2;
    char* result;
    struct TACInstruction* next;
} TACInstruction;
```

### 5. Assembly Instruction

```c
typedef struct AsmInstruction {
    char* mnemonic;        // e.g., "movl", "addl"
    char* operand1;
    char* operand2;
    char* comment;         // Optional comment
    struct AsmInstruction* next;
} AsmInstruction;
```

---

## Compilation Pipeline

### Phase Flow

```
Source → Tokens → AST → Annotated AST → TAC → Assembly
```

### Data Transformations

| Input | Phase | Output |
|-------|-------|--------|
| Raw text | Lexer | Token stream |
| Tokens | Parser | Abstract Syntax Tree |
| AST | Semantic Analyzer | Typed AST + Symbol Table |
| Typed AST | ICG | Three-Address Code |
| TAC | Code Generator | x86 Assembly |

### Intermediate Representations

1. **Token Stream**: Linear sequence of lexical units
2. **AST**: Hierarchical program structure
3. **Annotated AST**: AST with type information
4. **TAC**: Linearized three-address instructions
5. **Assembly**: Machine-specific instructions

---

## Technologies Used

### Core Technologies

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Lexer Generator** | Flex 2.6+ | Pattern matching and tokenization |
| **Parser Generator** | Bison 3.0+ | Grammar validation and AST building |
| **Implementation Language** | C (C99) | Core compiler logic |
| **Target Architecture** | x86 (32-bit) | Generated assembly code |
| **Assembly Syntax** | AT&T | Output format |
| **Build System** | GCC, MinGW | Compilation and linking |

### Why These Technologies?

- **Flex**: Industry-standard lexer generator with excellent performance
- **Bison**: Powerful LALR parser generator with semantic action support
- **C**: Low-level control, portable, traditional compiler implementation language
- **x86**: Widely understood, well-documented instruction set
- **AT&T Syntax**: Standard for Unix-like systems

---

## Design Decisions

### 1. Static Typing

**Decision**: Enforce static typing with compile-time checking

**Rationale**:
- Catch errors early
- Enable optimization
- Simplify code generation

### 2. Single-Pass Semantic Analysis

**Decision**: Perform all semantic checks in one AST traversal

**Rationale**:
- Simplicity
- Efficiency
- Sufficient for the language's requirements

### 3. TAC as Intermediate Representation

**Decision**: Use Three-Address Code instead of bytecode or other IRs

**Rationale**:
- Simple to generate from AST
- Easy to translate to assembly
- Enables future optimization passes
- Educational clarity

### 4. Stack-Based Register Allocation

**Decision**: Use simple register allocation with stack spillover

**Rationale**:
- Straightforward implementation
- Sufficient for educational purposes
- Future enhancement opportunity

### 5. No Optimization Phase

**Decision**: Direct translation from TAC to assembly without optimization

**Rationale**:
- Focus on correctness first
- Clear code generation patterns
- Optimization can be added later

---

## Performance Characteristics

### Time Complexity

| Phase | Complexity | Notes |
|-------|-----------|-------|
| Lexical Analysis | O(n) | Linear scan of input |
| Parsing | O(n) | LALR parsing |
| Semantic Analysis | O(n) | Single AST traversal |
| ICG | O(n) | Single AST traversal |
| Code Generation | O(m) | m = number of TAC instructions |

where n = size of source code

### Space Complexity

- **AST**: O(n) - proportional to program size
- **Symbol Table**: O(v) - v = number of variables
- **TAC**: O(n) - linearized representation
- **Assembly**: O(n) - similar to TAC size

---

## Extension Points

The architecture is designed to accommodate future enhancements:

1. **Optimization Phase**: Insert between ICG and Code Generation
2. **Additional Types**: Extend type system in semantic analysis
3. **Functions**: Add call stack management
4. **Arrays**: Extend memory model
5. **Multiple Backends**: Abstract code generation interface

---

## System Requirements

### Development Environment

- **Operating System**: Windows (MinGW), Linux, macOS
- **Compiler**: GCC 7.0+ with 32-bit support
- **Tools**: Flex 2.6+, Bison 3.0+
- **Memory**: Minimal (< 100MB for compilation)

### Runtime Requirements

- **32-bit execution environment** or compatibility layer
- **C Standard Library**: For printf and system calls

---

[🏠 Back to Home](Home) | [← Language Spec](Language-Specification) | [Next: Compilation Phases →](Compilation-Phases)