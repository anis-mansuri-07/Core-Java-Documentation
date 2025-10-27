# 🎯 **6. Exception Handling in Java**

---

## 💡 What is an Exception?

An **Exception** is an **unwanted event** that disrupts the normal flow of a program during execution.
It usually occurs due to:

* Invalid user input
* File not found
* Network failure
* Division by zero
* Null reference, etc.

---

## ⚙️ **Exception Handling** Mechanism

Java provides **try-catch-finally-throw-throws** to handle runtime errors and maintain normal program flow.

---

## 🧱 **1. try-catch block**

### 🔹 Syntax:

```java
try {
    // Code that may throw an exception
} catch (ExceptionType e) {
    // Code to handle the exception
}
```

### 💻 Example:

```java
public class Example {
    public static void main(String[] args) {
        try {
            int a = 10, b = 0;
            int c = a / b; // will cause ArithmeticException
        } catch (ArithmeticException e) {
            System.out.println("Error: Division by zero is not allowed.");
        }
    }
}
```

**Output:**

```
Error: Division by zero is not allowed.
```

---

## 🧩 **2. finally block**

* The `finally` block is **always executed**, whether an exception occurs or not.
* Commonly used to **close resources** like files, database connections, etc.

### 💻 Example:

```java
public class FinallyExample {
    public static void main(String[] args) {
        try {
            int data = 10 / 2;
            System.out.println("Result: " + data);
        } catch (ArithmeticException e) {
            System.out.println("Exception caught");
        } finally {
            System.out.println("Finally block executed");
        }
    }
}
```

**Output:**

```
Result: 5
Finally block executed
```

---

## 💣 **3. throw keyword**

* Used to **manually throw an exception** inside a method or block.

### 💻 Example:

```java
public class ThrowExample {
    static void checkAge(int age) {
        if (age < 18) {
            throw new ArithmeticException("Not eligible to vote");
        } else {
            System.out.println("Eligible to vote");
        }
    }

    public static void main(String[] args) {
        checkAge(16);
        System.out.println("Program continues...");
    }
}
```

**Output:**

```
Exception in thread "main" java.lang.ArithmeticException: Not eligible to vote
```

---

## 🧾 **4. throws keyword**

* Used in a method **signature** to declare that the method may throw an exception.
* It doesn’t handle the exception itself — it **passes responsibility** to the caller.

### 💻 Example:

```java
import java.io.*;

public class ThrowsExample {
    static void readFile() throws IOException {
        FileReader fr = new FileReader("file.txt");
        fr.read();
        fr.close();
    }

    public static void main(String[] args) {
        try {
            readFile();
        } catch (IOException e) {
            System.out.println("File not found or cannot read file.");
        }
    }
}
```

---

## ⚖️ **5. Checked vs Unchecked Exceptions**

| Type                     | When Checked                | Example                                                                         | Inherited From               |
|--------------------------|-----------------------------|---------------------------------------------------------------------------------|------------------------------|
| **Checked Exceptions**   | Checked at **compile-time** | `IOException`, `SQLException`, `FileNotFoundException`                          | `java.lang.Exception`        |
| **Unchecked Exceptions** | Checked at **runtime**      | `ArithmeticException`, `NullPointerException`, `ArrayIndexOutOfBoundsException` | `java.lang.RuntimeException` |

---

### 🧠 Example:

```java
// Checked Exception
FileReader file = new FileReader("abc.txt"); // compile-time error if not handled

// Unchecked Exception
int x = 10 / 0; // runtime error (ArithmeticException)
```

---

## 🧩 **6. Custom (User-defined) Exceptions**

You can create your own exception classes by **extending Exception** (checked)
or **RuntimeException** (unchecked).

---

### 💻 Example: (Checked Custom Exception)

```java
class InvalidAgeException extends Exception {
    public InvalidAgeException(String message) {
        super(message);
    }
}

public class CustomExceptionExample {
    static void checkAge(int age) throws InvalidAgeException {
        if (age < 18) {
            throw new InvalidAgeException("Age must be 18 or above!");
        } else {
            System.out.println("Access granted");
        }
    }

    public static void main(String[] args) {
        try {
            checkAge(16);
        } catch (InvalidAgeException e) {
            System.out.println("Caught Exception: " + e.getMessage());
        }
    }
}
```

**Output:**

```
Caught Exception: Age must be 18 or above!
```

---

## ⚙️ **7. Multiple catch Blocks**

You can handle multiple exceptions separately using multiple `catch` blocks.

### 💻 Example:

```java
public class MultiCatchExample {
    public static void main(String[] args) {
        try {
            int[] arr = new int[3];
            arr[4] = 5; // ArrayIndexOutOfBoundsException
            int num = 10 / 0; // ArithmeticException
        } catch (ArithmeticException e) {
            System.out.println("Arithmetic Exception");
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Array Index Exception");
        } catch (Exception e) {
            System.out.println("Other Exception");
        }
    }
}
```

---

## 🧠 **8. Nested try-catch**

You can have a `try` block inside another `try` block (nested try).

```java
public class NestedTryExample {
    public static void main(String[] args) {
        try {
            try {
                int a = 10 / 0;
            } catch (ArithmeticException e) {
                System.out.println("Inner catch block");
            }
            int[] arr = new int[3];
            arr[5] = 10;
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Outer catch block");
        }
    }
}
```

---

## 🧾 **9. Exception Hierarchy in Java**

```
Object
 └── Throwable
      ├── Exception
      │    ├── IOException
      │    ├── SQLException
      │    └── RuntimeException
      │         ├── ArithmeticException
      │         ├── NullPointerException
      │         └── ArrayIndexOutOfBoundsException
      └── Error (JVM level)
           ├── OutOfMemoryError
           └── StackOverflowError
```

---

## ✅ **Summary Table**

| Keyword   | Purpose                       | Example                          |
|-----------|-------------------------------|----------------------------------|
| `try`     | Defines block of code to test | `try { int x = 10/0; }`          |
| `catch`   | Handles the exception         | `catch(Exception e) { }`         |
| `finally` | Executes always               | `finally { close(); }`           |
| `throw`   | Manually throw exception      | `throw new Exception("Error");`  |
| `throws`  | Declares possible exceptions  | `void read() throws IOException` |

---

## 🧠 **Best Practices**

* Always handle exceptions using `try-catch`.
* Use `finally` for closing resources.
* Avoid catching generic `Exception` — catch specific ones.
* Create custom exceptions for meaningful error reporting.
* Don’t suppress exceptions silently (avoid empty catch blocks).


