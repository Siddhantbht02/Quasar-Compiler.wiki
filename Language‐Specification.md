# Quasar Language Specification

<div align="center">

**Complete reference for the Quasar programming language**

[🏠 Home](Home) | [🏗️ Architecture](Compiler-Architecture) | [📝 Examples](Code-Examples)

</div>

---

## Table of Contents

1. [Overview](#overview)
2. [Lexical Structure](#lexical-structure)
3. [Data Types](#data-types)
4. [Variables and Constants](#variables-and-constants)
5. [Operators](#operators)
6. [Expressions](#expressions)
7. [Control Flow](#control-flow)
8. [Built-in Functions](#built-in-functions)
9. [Grammar Reference](#grammar-reference)

---

## Overview

Quasar is a statically-typed, procedural programming language with C-like syntax. It is designed to be simple, expressive, and easy to parse, making it ideal for educational purposes and demonstrating compiler construction principles.

### Design Philosophy

- **Static typing** for compile-time error detection
- **Familiar syntax** similar to C, Java, and JavaScript
- **Simple but complete** feature set
- **Clear semantics** without ambiguity

---

## Lexical Structure

### Identifiers

Identifiers are used for variable and constant names.

**Rules:**
- Must start with a letter (`a-z`, `A-Z`) or underscore (`_`)
- Can contain letters, digits (`0-9`), and underscores
- Case-sensitive

**Valid Examples:**
```
my_variable
counter1
_temp
TotalCount
```

**Invalid Examples:**
```
123abc       // Cannot start with digit
my-var       // Hyphens not allowed
if           // Reserved keyword
```

### Keywords

The following are reserved keywords and cannot be used as identifiers:

| Category | Keywords |
|----------|----------|
| **Declarations** | `let`, `const` |
| **Control Flow** | `if`, `else`, `while`, `for`, `break`, `continue`, `return` |
| **Types** | `Int`, `Dub`, `Bool` |
| **I/O** | `print` |
| **Literals** | `true`, `false` |

### Literals

#### Integer Literals
```quasar
42
0
-17
1000
```

#### Boolean Literals
```quasar
true
false
```

#### String Literals
Enclosed in double quotes, used primarily with `print` statements:
```quasar
"Hello, World!"
"Result: "
"Calculation complete."
```

### Comments

Single-line comments start with `//`:
```quasar
// This is a comment
let x = 10;  // Inline comment
```

---

## Data Types

Quasar supports three primitive data types:

| Type | Description | Example Values |
|------|-------------|----------------|
| `Int` | 32-bit signed integer | `42`, `-17`, `0` |
| `Dub` | Double-precision floating-point | `3.14`, `-0.5` |
| `Bool` | Boolean value | `true`, `false` |

### Type Notes

- **Static typing**: All variables have a fixed type determined at compile time
- **Type inference**: Types can be inferred from initialization values
- **No implicit conversion**: Type conversions must be explicit (future feature)

---

## Variables and Constants

### Variable Declaration

Variables are declared using the `let` keyword and are mutable:

```quasar
let x = 10;              // With initialization
let y: Int;              // With type annotation
let counter = 0;         // Type inferred as Int
let flag = true;         // Type inferred as Bool
```

### Constant Declaration

Constants are declared using the `const` keyword and must be initialized:

```quasar
const PI = 3.14;
const MAX_SIZE = 100;
const IS_DEBUG = false;
```

**Rules:**
- Constants must be initialized at declaration
- Constants cannot be reassigned
- Constants follow the same naming rules as variables

### Scope Rules

Variables and constants have block scope:

```quasar
let x = 10;              // Global scope

if (x > 5) {
    let y = 20;          // Block scope
    const Z = 30;        // Block scope
}
// y and Z are not accessible here
```

---

## Operators

### Arithmetic Operators

| Operator | Description | Example | Result |
|----------|-------------|---------|--------|
| `+` | Addition | `5 + 3` | `8` |
| `-` | Subtraction | `10 - 4` | `6` |
| `*` | Multiplication | `6 * 7` | `42` |
| `/` | Division | `15 / 3` | `5` |
| `%` | Modulo | `17 % 5` | `2` |

### Relational Operators

| Operator | Description | Example | Result |
|----------|-------------|---------|--------|
| `==` | Equal to | `5 == 5` | `true` |
| `!=` | Not equal to | `5 != 3` | `true` |
| `<` | Less than | `3 < 5` | `true` |
| `>` | Greater than | `5 > 3` | `true` |
| `<=` | Less than or equal | `5 <= 5` | `true` |
| `>=` | Greater than or equal | `5 >= 3` | `true` |

### Logical Operators

| Operator | Description | Example | Behavior |
|----------|-------------|---------|----------|
| `&&` | Logical AND | `true && false` | Short-circuits on false |
| `\|\|` | Logical OR | `true \|\| false` | Short-circuits on true |
| `!` | Logical NOT | `!true` | Returns opposite |

**Short-circuit Evaluation:**
```quasar
if (x > 0 && y / x > 10) {  // Safe: y/x only evaluated if x > 0
    // ...
}
```

### Assignment Operators

| Operator | Description | Example | Equivalent |
|----------|-------------|---------|------------|
| `=` | Simple assignment | `x = 5` | - |
| `+=` | Add and assign | `x += 3` | `x = x + 3` |
| `-=` | Subtract and assign | `x -= 2` | `x = x - 2` |
| `*=` | Multiply and assign | `x *= 4` | `x = x * 4` |
| `/=` | Divide and assign | `x /= 2` | `x = x / 2` |
| `%=` | Modulo and assign | `x %= 3` | `x = x % 3` |

### Increment/Decrement Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `++` | Increment (prefix) | `++x` |
| `++` | Increment (postfix) | `x++` |
| `--` | Decrement (prefix) | `--x` |
| `--` | Decrement (postfix) | `x--` |

**Difference between prefix and postfix:**
```quasar
let x = 5;
let y = ++x;  // x = 6, y = 6 (increment first)

let a = 5;
let b = a++;  // a = 6, b = 5 (use value first, then increment)
```

### Operator Precedence

From highest to lowest:

1. `!`, `++`, `--` (prefix)
2. `*`, `/`, `%`
3. `+`, `-`
4. `<`, `>`, `<=`, `>=`
5. `==`, `!=`
6. `&&`
7. `||`
8. `=`, `+=`, `-=`, `*=`, `/=`, `%=`

**Use parentheses** for clarity when precedence is ambiguous.

---

## Expressions

Expressions produce values and can be used wherever values are expected.

### Arithmetic Expressions
```quasar
let result = (10 + 5) * 3 - 2;
let average = (a + b + c) / 3;
```

### Boolean Expressions
```quasar
let isValid = (x > 0) && (x < 100);
let canProceed = isReady || hasPermission;
```

### Mixed Expressions
```quasar
let score = base_score + (bonus * multiplier) % max_bonus;
```

---

## Control Flow

### If-Else Statements

```quasar
if (condition) {
    // statements
}

if (condition) {
    // statements
} else {
    // statements
}

if (condition1) {
    // statements
} else if (condition2) {
    // statements
} else {
    // statements
}
```

**Example:**
```quasar
if (score >= 90) {
    print "Grade: A";
} else if (score >= 80) {
    print "Grade: B";
} else {
    print "Grade: C or below";
}
```

### While Loops

```quasar
while (condition) {
    // statements
}
```

**Example:**
```quasar
let count = 0;
while (count < 10) {
    count = count + 1;
}
```

### For Loops

C-style for loops with initialization, condition, and update:

```quasar
for (initialization; condition; update) {
    // statements
}
```

**Example:**
```quasar
for (let i = 0; i < 10; i = i + 1) {
    print "Iteration";
}
```

### Break Statement

Exits the innermost loop immediately:

```quasar
for (let i = 0; i < 100; i = i + 1) {
    if (i == 50) {
        break;  // Exit loop when i reaches 50
    }
}
```

### Continue Statement

Skips to the next iteration of the innermost loop:

```quasar
for (let i = 0; i < 10; i = i + 1) {
    if (i % 2 == 0) {
        continue;  // Skip even numbers
    }
    print "Odd number";
}
```

---

## Built-in Functions

### Print Statement

Outputs a string literal to standard output:

```quasar
print "Hello, World!";
print "Result: ";
print "Calculation complete.";
```

**Limitations:**
- Only accepts string literals (not variables or expressions)
- No string concatenation
- Automatically adds newline

### Return Statement

Terminates program execution and returns an integer exit code:

```quasar
return 0;       // Success
return 1;       // Error
return result;  // Return calculated value
```

**Notes:**
- Can appear anywhere in the program
- Immediately terminates execution
- Return value is passed to the host system

---

## Grammar Reference

### BNF-Style Grammar

```bnf
Program       ::= StatementList

StatementList ::= Statement StatementList
                | ε

Statement     ::= Declaration
                | Assignment
                | IfStatement
                | WhileLoop
                | ForLoop
                | BreakStatement
                | ContinueStatement
                | ReturnStatement
                | PrintStatement

Declaration   ::= 'let' Identifier '=' Expression ';'
                | 'let' Identifier ':' Type ';'
                | 'const' Identifier '=' Expression ';'

Assignment    ::= Identifier AssignOp Expression ';'
                | Identifier '++' ';'
                | Identifier '--' ';'

AssignOp      ::= '=' | '+=' | '-=' | '*=' | '/=' | '%='

IfStatement   ::= 'if' '(' Expression ')' Block
                | 'if' '(' Expression ')' Block 'else' Block
                | 'if' '(' Expression ')' Block 'else' IfStatement

WhileLoop     ::= 'while' '(' Expression ')' Block

ForLoop       ::= 'for' '(' ForInit ';' Expression ';' ForUpdate ')' Block

Block         ::= '{' StatementList '}'

Expression    ::= LogicalOrExpr

LogicalOrExpr ::= LogicalAndExpr ('||' LogicalAndExpr)*

LogicalAndExpr ::= EqualityExpr ('&&' EqualityExpr)*

EqualityExpr  ::= RelationalExpr (('==' | '!=') RelationalExpr)*

RelationalExpr ::= AdditiveExpr (('<' | '>' | '<=' | '>=') AdditiveExpr)*

AdditiveExpr  ::= MultiplicativeExpr (('+' | '-') MultiplicativeExpr)*

MultiplicativeExpr ::= UnaryExpr (('*' | '/' | '%') UnaryExpr)*

UnaryExpr     ::= ('!' | '++' | '--') UnaryExpr
                | PostfixExpr

PostfixExpr   ::= PrimaryExpr ('++' | '--')?

PrimaryExpr   ::= Identifier
                | IntegerLiteral
                | BooleanLiteral
                | '(' Expression ')'

Type          ::= 'Int' | 'Dub' | 'Bool'
```

---

## Best Practices

1. **Use meaningful names**: `userCount` instead of `x`
2. **Declare constants for magic numbers**: `const MAX_USERS = 100;`
3. **Initialize variables**: Avoid using uninitialized variables
4. **Use parentheses**: Make operator precedence explicit
5. **Keep functions small**: Break complex logic into smaller parts
6. **Add comments**: Explain why, not what

---

## Language Limitations

Current implementation limitations:

- No functions (other than built-in)
- No arrays or data structures
- String literals only for `print`
- No string concatenation
- Limited type system (no user-defined types)
- No standard library

These may be addressed in future versions.

---

[🏠 Back to Home](Home) | [Next: Compiler Architecture →](Compiler-Architecture)