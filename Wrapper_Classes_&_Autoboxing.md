## 📘 8. Wrapper Classes & Autoboxing

---

### 🧱 1. **What are Wrapper Classes?**

In Java, **wrapper classes** are used to **convert primitive data types** (`int`, `char`, `float`, etc.) into **objects**.

Each primitive type has a **corresponding wrapper class** in the `java.lang` package.

| Primitive Type | Wrapper Class |
|----------------|---------------|
| `byte`         | `Byte`        |
| `short`        | `Short`       |
| `int`          | `Integer`     |
| `long`         | `Long`        |
| `float`        | `Float`       |
| `double`       | `Double`      |
| `char`         | `Character`   |
| `boolean`      | `Boolean`     |

---

### 🔍 Why Wrapper Classes?

* Some Java features (like **Collections** and **Generics**) work only with **objects**, not primitives.
* Wrapper classes let you **store primitive values in objects**.
* Provide **useful methods** (e.g., converting to/from strings, parsing values, etc.)

---

### 🧩 Example: Using Wrapper Classes

```java
public class WrapperExample {
    public static void main(String[] args) {
        int a = 10;                    // primitive
        Integer obj = Integer.valueOf(a); // wrapping (manual)
        
        int b = obj.intValue();        // unwrapping (manual)
        
        System.out.println("Wrapped: " + obj);
        System.out.println("Unwrapped: " + b);
    }
}
```

**Output:**

```
Wrapped: 10
Unwrapped: 10
```

---

### ⚙️ 2. **Autoboxing and Unboxing**

From **Java 5**, you don’t need to manually wrap or unwrap — Java does it **automatically**.

#### ✅ **Autoboxing**

👉 Automatic conversion of **primitive → wrapper object**.

#### 🔄 **Unboxing**

👉 Automatic conversion of **wrapper object → primitive**.

---

### 🧠 Example: Autoboxing & Unboxing

```java
public class AutoBoxingExample {
    public static void main(String[] args) {
        int a = 50;
        Integer obj = a;    // autoboxing
        
        int b = obj;        // unboxing
        
        System.out.println("Autoboxed: " + obj);
        System.out.println("Unboxed: " + b);
    }
}
```

**Output:**

```
Autoboxed: 50
Unboxed: 50
```

---

### ⚡ Example with Collections

Collections like `ArrayList` can’t store primitives directly — they only store objects.

```java
import java.util.*;

public class ListExample {
    public static void main(String[] args) {
        ArrayList<Integer> numbers = new ArrayList<>();
        
        numbers.add(10);  // autoboxing (int → Integer)
        numbers.add(20);
        
        int sum = 0;
        for (Integer num : numbers) {
            sum += num;   // unboxing (Integer → int)
        }
        
        System.out.println("Sum = " + sum);
    }
}
```

**Output:**

```
Sum = 30
```

---

### 🧮 Useful Methods in Wrapper Classes

Example with `Integer`:

```java
public class WrapperMethods {
    public static void main(String[] args) {
        int num = 100;
        
        // Convert to String
        String s = Integer.toString(num);
        System.out.println("String: " + s);
        
        // Parse String to int
        int x = Integer.parseInt("200");
        System.out.println("Parsed int: " + x);
        
        // Compare
        System.out.println(Integer.compare(10, 20)); // -1 (10 < 20)
        
        // Max and Min values
        System.out.println("Max int: " + Integer.MAX_VALUE);
        System.out.println("Min int: " + Integer.MIN_VALUE);
    }
}
```

---

### 🧾 Summary Table

| Concept       | Description                 | Example                             |
|---------------|-----------------------------|-------------------------------------|
| Wrapper Class | Converts primitive → object | `Integer obj = Integer.valueOf(5);` |
| Autoboxing    | Primitive → Wrapper (auto)  | `Integer i = 10;`                   |
| Unboxing      | Wrapper → Primitive (auto)  | `int x = i;`                        |
| Use Case      | Collections, Generics       | `ArrayList<Integer>`                |

---
