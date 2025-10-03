# Code Examples

Sample Quasar programs with explanations and expected output.
🏠 [Home](Home) | 📖 [Language](Language Specification) | 🏗️ [Architecture](Compiler Architecture) | 🔧 [Phases](Compilation Phases)

---

### **Table of Contents**

1.  [Overview](#overview)
2.  [Example 1: Simple Arithmetic](#example-1-simple-arithmetic)
3.  [Example 2: If-Else Logic](#example-2-if-else-logic)
4.  [Example 3: For Loop with Break](#example-3-for-loop-with-break)
5.  [Example 4: While Loop with Continue](#example-4-while-loop-with-continue)
6.  [Example 5: Boolean Logic Puzzle](#example-5-boolean-logic-puzzle)

---

### **1.0 Overview**

This section provides a collection of small, illustrative Quasar programs. Each example is designed to showcase specific language features, control flow constructs, or operator behaviors. For each example, you will find:

* The Quasar source code.
* A brief description of what the program demonstrates.
* The expected output to the console when compiled and run.
* The expected return value of the program.

These examples are located in the `examples/` directory of the project repository and can be used to test the functionality of the Quasar Compiler.

---

### **2.0 Example 1: Simple Arithmetic**

This program tests basic arithmetic operators (`+`, `*`) and operator precedence.

* **File:** `examples/01_simple_math.lang`

```quasar
// Test Case 1: Simple Arithmetic
// Focus: Tests basic operators +, *, and precedence.

print "--- Running Test 1: Simple Arithmetic ---";

let a = 5;
let b = 10;
let c = 2;

// According to precedence, multiplication happens before addition:
// result = 5 + (10 * 2)
// result = 5 + 20
// result = 25
let result = a + b * c;

return result;
```

#### **Expected Console Output:**

```
--- Running Test 1: Simple Arithmetic ---
```

#### **Expected Return Value:**

`25`

---

### **3.0 Example 2: If-Else Logic**

This program demonstrates the fundamental `if-else` conditional statement.

* **File:** `examples/02_if_else.lang`

```quasar
// Test Case 2: Conditional Logic
// Focus: Tests the if-else statement.

print "--- Running Test 2: Conditional Logic ---";

let temperature = 15;
let access_code = 0;

if (temperature > 20) {
    // This block is skipped because 15 is not > 20
    access_code = 1;
    print "Temperature is above 20.";
} else {
    // This block is executed
    access_code = -1;
    print "Temperature is 20 or below.";
}

return access_code;
```

#### **Expected Console Output:**

```
--- Running Test 2: Conditional Logic ---
Temperature is 20 or below.
```

#### **Expected Return Value:**

`-1`

---

### **4.0 Example 3: For Loop with Break**

This program illustrates the `for` loop construct and the use of the `break` statement to exit a loop prematurely.

* **File:** `examples/03_loop_break.lang`

```quasar
// Test Case 3: For Loop with a Break
// Focus: Tests the for loop and the break statement.

print "--- Running Test 3: For Loop with Break ---";

let sum = 0;

for (let i = 1; i <= 10; i = i + 1) {
    sum = sum + i; // Adds current 'i' to sum
    print "Adding " + i + " to sum. Current sum: " + sum; // (Hypothetical, as current print only does literals)
    if (i == 5) {
        print "Loop is breaking at i=5";
        break; // Stop the loop when i reaches 5
    }
}

// The loop runs for i = 1, 2, 3, 4, 5.
// Sum = 1 + 2 + 3 + 4 + 5 = 15
return sum;
```

#### **Expected Console Output:**

```
--- Running Test 3: For Loop with Break ---
Loop is breaking at i=5
```

*(Note: The `print "Adding " + i + ...` line is illustrative of intent; the current Quasar `print` only supports string literals.)*

#### **Expected Return Value:**

`15`

---

### **5.0 Example 4: While Loop with Continue**

This program demonstrates a `while` loop and the `continue` statement, which skips the remainder of the current loop iteration.

* **File:** `examples/04_loop_continue.lang`

```quasar
// Test Case 4: While Loop with Continue
// Focus: Tests the while loop and the continue statement.

print "--- Running Test 4: While Loop with Continue ---";

let counter = 0;
let total_iterations_processed = 0; // Counts iterations where `total_iterations_processed` is incremented

while (counter < 10) {
    counter = counter + 1; // Increment counter in every iteration

    // Skip the rest of the loop for odd numbers
    // This means total_iterations_processed is only incremented for even numbers
    if ((counter % 2) != 0) { // If counter is odd
        print "Skipping odd number: " + counter; // (Hypothetical, as current print only does literals)
        continue;
    }

    // This line only runs for even numbers
    total_iterations_processed = total_iterations_processed + 1;
    print "Processed even number: " + counter; // (Hypothetical, as current print only does literals)
}

// The loop runs for i = 1 to 10.
// total_iterations_processed counts: 2, 4, 6, 8, 10 (5 numbers)
return total_iterations_processed;
```

#### **Expected Console Output:**

```
--- Running Test 4: While Loop with Continue ---
```

*(Note: The `print "Skipping..."` and `print "Processed..."` lines are illustrative of intent; the current Quasar `print` only supports string literals.)*

#### **Expected Return Value:**

`5`

---

### **6.0 Example 5: Boolean Logic Puzzle**

This program tests the `Bool` data type and the logical operators `&&` (AND) and `||` (OR), including short-circuit evaluation.

* **File:** `examples/05_boolean_logic.lang`

```quasar
// Test Case 5: Boolean Logic Puzzle
// Focus: Tests 'Bool' type and logical operators '&&' and '||'.

print "--- Running Test 5: Boolean Logic ---";

let is_raining = false;
let has_umbrella = false;
let is_sunny = true;
let stay_inside = 0; // 0 for go outside, 1 for stay inside

// Condition: (is_raining && has_umbrella) || is_sunny
// Evaluate: (false && false) || true
//           false || true
//           true
// Since the condition evaluates to true, the 'if' block is executed.
if ((is_raining && has_umbrella) || is_sunny) {
    print "The condition for going outside is met.";
    stay_inside = 0;
} else {
    print "The condition for staying inside is met.";
    stay_inside = 1;
}

return stay_inside;
```

#### **Expected Console Output:**

```
--- Running Test 5: Boolean Logic ---
The condition for going outside is met.
```

#### **Expected Return Value:**

`0`

---