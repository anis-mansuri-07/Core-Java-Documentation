## 📌 2. Data Types & Variables

In Java, **variables** are containers used to store data.  
Every variable has a **type**, which defines what kind of data it can hold.

---

### 🔹 Types of Variables
1. **Local Variables**
    - Declared inside methods/constructors.
    - Must be initialized before use.
    - Example:
      ```java
      void display() {
          int count = 10; // local variable
          System.out.println(count);
      }
      ```

2. **Instance Variables**
    - Declared inside a class but **outside methods**.
    - Each object has its own copy.
    - Example:
      ```java
      class Student {
          String name; // instance variable
      }
      ```

3. **Static Variables (Class Variables)**
    - Declared with `static`.
    - Shared among all objects of the class.
    - Example:
      ```java
      class Student {
          static String school = "ABC School"; // static variable
      }
      ```

---

### 🔹 Primitive Data Types
Java has **8 primitive types**:

| Data Type | Size | Default Value | Range | Example |
|-----------|------|---------------|-------|---------|
| `byte`    | 1 byte  | 0 | -128 to 127 | `byte b = 10;` |
| `short`   | 2 bytes | 0 | -32,768 to 32,767 | `short s = 1000;` |
| `int`     | 4 bytes | 0 | -2,147,483,648 to 2,147,483,647 | `int x = 100;` |
| `long`    | 8 bytes | 0L | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 | `long l = 100000L;` |
| `float`   | 4 bytes | 0.0f | 6–7 decimal digits | `float f = 3.14f;` |
| `double`  | 8 bytes | 0.0d | 15–16 decimal digits | `double d = 10.567;` |
| `char`    | 2 bytes | `\u0000` | Unicode characters (0–65,535) | `char c = 'A';` |
| `boolean` | 1 bit   | false | true / false | `boolean flag = true;` |

---

### 🔹 Type Casting
Type casting converts one data type into another.

#### 1. **Widening (Implicit Casting)**
- Converting a smaller type to a larger type (no data loss).
- Done automatically by the compiler.
- Example:
  ```java
  int a = 10;
  double b = a; // int → double

### 2. Narrowing (Explicit Casting)

Converting a larger type to a smaller type (possible data loss).

Must be done manually.

**Example:**
```java
double d = 9.78;
int i = (int) d; // double → int
```
### 🔹 Constants and Literals

**Constants**

Declared using the final keyword.

Value cannot be changed once assigned.

**Example:**
```java
final double PI = 3.14159;
```

### 🔹 Literals

Fixed values assigned to variables.

**Types of literals in Java:**

- **Integer literals** → 10, 0x1A (hex), 0b1010 (binary).
- **Floating-point literals** → 10.5f, 3.14e2.
- **Character literals** → 'A', '\n', '\u0041'.
- **String literals** → "Hello World".
- **Boolean literals** → true, false.
- **Null literal** → null  


