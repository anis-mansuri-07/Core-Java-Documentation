## 📌 3. Operators & Control Statements

Java provides various **operators** and **control statements** to perform operations and control the flow of the program.

---

### 🔹 3.1 Arithmetic Operators
Used to perform **mathematical calculations**.

| Operator | Description         | Example             |
|----------|---------------------|---------------------|
| `+`      | Addition            | `int sum = 5 + 3;`  |
| `-`      | Subtraction         | `int diff = 5 - 3;` |
| `*`      | Multiplication      | `int prod = 5 * 3;` |
| `/`      | Division            | `int div = 10 / 2;` |
| `%`      | Modulus (remainder) | `int mod = 10 % 3;` |

**Example:**
```java
        int a = 10, b = 3;
        System.out.println("Sum: " + (a + b));         // Output: 13
        System.out.println("Difference: " + (a - b));  // Output: 7
        System.out.println("Product: " + (a * b));     // Output: 30
        System.out.println("Division: " + (a / b));    // Output: 3 (integer division)
        System.out.println("Modulus: " + (a % b));     // Output: 1 (remainder)
```

### 3.2 Logical Operators

Used to perform **logical operations** on boolean values.

| Operator | Description | Example                  |
|----------|-------------|--------------------------|
| `&&`     | Logical AND | `true && false → false`  |
| `\|\|`   | Logical OR  | `true \|\| false → true` |
| `!`      | Logical NOT | `!true → false`          |



## Example
```java
        boolean x = true, y = false;
        System.out.println("x && y: " + (x && y)); // Output: false
        System.out.println("x || y: " + (x || y)); // Output: true
        System.out.println("!x: " + !x);            // Output: false
```
### 3.3 Bitwise Operators

Bitwise operators operate on the **binary representation of integers**.

| Operator | Description          | Example                           |
|----------|----------------------|-----------------------------------|
| `&`      | AND                  | 5 & 3 → 1                         |
| `\|`     | OR                   | 5 \| 3 → 7                        |
| `^`      | XOR                  | 5 ^ 3 → 6                         |
| `~`      | NOT                  | ~5 → -6                           |
| `<<`     | Left shift           | 5 << 1 → 10                       |
| `>>`     | Right shift          | 10 >> 1 → 5                       |
| `>>>`    | Unsigned right shift | -10 >>> 1 → large positive number |


## Example

```java
int a = 5;  // 0101 in binary
int b = 3;  // 0011 in binary

System.out.println("a & b: " + (a & b)); // Output: 1 (0001 in binary)
System.out.println("a | b: " + (a | b)); // Output: 7 (0111 in binary)
System.out.println("a ^ b: " + (a ^ b)); // Output: 6 (0110 in binary)
System.out.println("~a: " + (~a)); // Output: -6 (inverts bits)
System.out.println("a << 1: " + (a << 1)); // Output: 10 (1010 in binary)
System.out.println("a >> 1: " + (a >> 1)); // Output: 2 (0010 in binary)
System.out.println("a >>> 1: " + (a >>> 1)); // Output: 2 (0010 in binary) 
```

### 3.4 If-Else Statement
Used to execute a block of code based on a condition.
```java
if (condition) {
    // code to be executed if condition is true 
} else {
    // code to be executed if condition is false
}
```
**Example:**
```java
        int num = 10;
        if (num % 2 == 0) {
            System.out.println(num + " is even.");
        } else {
            System.out.println(num + " is odd.");
        }
```
### 3.5 Switch Statement
Used to execute one block of code among many based on the value of a variable.
```java
switch (variable) {
    case value1:
        // code to be executed if variable == value1
        break;
    case value2:
        // code to be executed if variable == value2    
        break;
    ...
    default:
        // code to be executed if variable doesn't match any case
}
``` 
**Example:**
```java
        int day = 3;
        switch (day) {
            case 1:
                System.out.println("Monday");
                break;
            case 2:
                System.out.println("Tuesday");
                break;
            case 3:
                System.out.println("Wednesday");
                break;
            default:
                System.out.println("Invalid day");
        }
```
### 3.6 Loops
Used to execute a block of code multiple times.
When you know the number of iterations, use a `for` loop.
#### 3.6.1 For Loop
```java
for (initialization; condition; update) {
    // code to be executed  
}
```

**Example:**
```java
        for (int i = 1; i <= 5; i++) {
            System.out.println("Iteration: " + i);
        }
```
#### 3.6.2 While Loop
When the number of iterations is unknown, use a `while` or `do-while` loop.
```java
while (condition) {
    // code to be executed
}
```
**Example:**
```java
        int i = 1;
        while (i <= 5) {
            System.out.println("Iteration: " + i);
            i++;
        }
```
#### 3.6.3 Do-While Loop
```java
do {
    // code to be executed
} while (condition);
```
**Example:**
```java
        int i = 1;
        do {
            System.out.println("Iteration: " + i);
            i++;
        } while (i <= 5);
```
### 3.7 Control Flow Statements
#### 3.7.1 Break Statement
Used to exit a loop or switch statement prematurely.
```java
break;
```

**Example:**
```java
        for (int i = 1; i <= 10; i++) {
            if (i == 5) {
                break; // exit loop when i is 5
            }
            System.out.println("Iteration: " + i);
        }
```
#### 3.7.2 Continue Statement
Used to skip the current iteration of a loop and continue with the next iteration.

```java
continue;
```
**Example:**
```java
        for (int i = 1; i <= 10; i++) {
            if (i % 2 == 0) {
                continue; // skip even numbers
            }
            System.out.println("Odd number: " + i);
        }
```

---
### Summary
- **Arithmetic Operators**: `+`, `-`, `*`, `/`, `%`
- **Logical Operators**: `&&`, `\|\|`, `!`
- **Bitwise Operators**: `&`, `\|`, `^`, `~`, `<<`, `>>`, `>>>`
- **If-Else Statement**: Conditional execution
- **Switch Statement**: Multi-way branching
- **Loops**: `for`, `while`, `do-while` for repeated execution
- **Control Flow Statements**: `break` and `continue` to manage loop execution





