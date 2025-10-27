# 📘 **13. Java 8 Features (Basics)**

Java 8 introduced **functional programming** concepts — making Java more expressive, concise, and modern.
The main new features are:

1. **Lambda Expressions**
2. **Functional Interfaces**
3. **Stream API**
4. **Method References**

---

## 🔹 1. Lambda Expressions

### 👉 Definition:

A **Lambda Expression** is a short block of code that takes parameters and returns a value — like an **anonymous function** (without a name).

### 🧠 Syntax:

```java
(parameter1, parameter2) -> expression
```

or

```java
(parameter1, parameter2) -> { 
    // body
    return result;
}
```

### ✅ Example:

Without Lambda:

```java
interface Greeting {
    void sayHello();
}

public class Example1 {
    public static void main(String[] args) {
        Greeting g = new Greeting() {
            public void sayHello() {
                System.out.println("Hello from old style!");
            }
        };
        g.sayHello();
    }
}
```

With Lambda:

```java
public class LambdaExample {
    public static void main(String[] args) {
        Greeting g = () -> System.out.println("Hello from Lambda!");
        g.sayHello();
    }
}

interface Greeting {
    void sayHello();
}
```

✅ Output:

```
Hello from Lambda!
```

---

## 🔹 2. Functional Interfaces

### 👉 Definition:

A **Functional Interface** is an interface that contains **only one abstract method**.

> ✅ Functional interfaces are used as **targets for lambda expressions**.

### 🧩 Common examples:

* `Runnable` → `run()`
* `Callable` → `call()`
* `Comparator` → `compare()`
* `Consumer`, `Function`, `Predicate`, `Supplier` (in `java.util.function` package)

### ✅ Example:

```java
@FunctionalInterface
interface Calculator {
    int add(int a, int b);
}

public class FunctionalExample {
    public static void main(String[] args) {
        Calculator c = (a, b) -> a + b;
        System.out.println("Sum: " + c.add(5, 7));
    }
}
```

✅ Output:

```
Sum: 12
```

---

## 🔹 3. Stream API

### 👉 Definition:

The **Stream API** is used to **process collections of data (like arrays or lists)** in a **declarative** and **functional style** (like SQL queries).

Streams allow operations like:

* Filtering
* Mapping
* Sorting
* Reducing

> ⚙️ Stream operations don’t modify the original collection — they produce a new stream.

---

### ✅ Example 1: Filtering and Mapping

```java
import java.util.*;
import java.util.stream.*;

public class StreamExample {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6);

        List<Integer> evenSquares = numbers.stream()
                                           .filter(n -> n % 2 == 0)
                                           .map(n -> n * n)
                                           .toList();

        System.out.println(evenSquares);
    }
}
```

✅ Output:

```
[4, 16, 36]
```

---

### ✅ Example 2: Reduce (Sum of elements)

```java
import java.util.*;
public class StreamReduce {
    public static void main(String[] args) {
        List<Integer> nums = Arrays.asList(1, 2, 3, 4, 5);

        int sum = nums.stream().reduce(0, (a, b) -> a + b);
        System.out.println("Sum: " + sum);
    }
}
```

✅ Output:

```
Sum: 15
```

---

### ✅ Example 3: Using Stream with Strings

```java
import java.util.*;
import java.util.stream.*;

public class StreamStrings {
    public static void main(String[] args) {
        List<String> names = Arrays.asList("Kanu", "Ravi", "Amit", "Riya");

        names.stream()
             .filter(n -> n.startsWith("R"))
             .sorted()
             .forEach(System.out::println);
    }
}
```

✅ Output:

```
Ravi
Riya
```

---

## 🔹 4. Method References

### 👉 Definition:

**Method References** are a shorthand for writing some Lambda Expressions.
They refer directly to an existing method by its name.

### 🧩 Syntax:

```java
ClassName::methodName
```

---

### ✅ Example 1: Static Method Reference

```java
import java.util.function.Consumer;

public class MethodRefExample {
    public static void printMsg(String msg) {
        System.out.println(msg);
    }

    public static void main(String[] args) {
        Consumer<String> printer = MethodRefExample::printMsg;
        printer.accept("Hello from Method Reference!");
    }
}
```

✅ Output:

```
Hello from Method Reference!
```

---

### ✅ Example 2: Instance Method Reference

```java
import java.util.*;

public class InstanceRefExample {
    public void display(String name) {
        System.out.println(name);
    }

    public static void main(String[] args) {
        InstanceRefExample obj = new InstanceRefExample();
        List<String> list = Arrays.asList("Kanu", "Raj", "Amit");

        list.forEach(obj::display);
    }
}
```

✅ Output:

```
Kanu
Raj
Amit
```

---

## 🧠 Summary Table

| Feature                  | Description                           | Example                            |
|--------------------------|---------------------------------------|------------------------------------|
| **Lambda Expression**    | Anonymous function for concise code   | `(a, b) -> a + b`                  |
| **Functional Interface** | Interface with one abstract method    | `Runnable`, `Comparator`           |
| **Stream API**           | Functional operations on collections  | `stream().filter().map().toList()` |
| **Method Reference**     | Shortcut for calling existing methods | `System.out::println`              |

---
