# 🎯 **7. Arrays & Strings in Java**

---

## 🧩 **A. Arrays**

### 🔹 What is an Array?

An **array** is a **collection of elements** (values) of the **same data type**, stored at contiguous memory locations.

### 💡 Why use arrays?

* To store multiple values in a single variable.
* To efficiently access data using an index.

---

## 🧱 **1. One-Dimensional (1D) Array**

### 🔹 Declaration:

```java
dataType[] arrayName = new dataType[size];
```

### 💻 Example:

```java
public class OneDArray {
    public static void main(String[] args) {
        int[] numbers = {10, 20, 30, 40, 50}; // initialization
        
        // Access elements
        System.out.println("First element: " + numbers[0]);
        
        // Loop through array
        for (int i = 0; i < numbers.length; i++) {
            System.out.println("Element at index " + i + ": " + numbers[i]);
        }
    }
}
```

**Output:**

```
First element: 10
Element at index 0: 10
Element at index 1: 20
...
```

---

## 🧮 **2. Two-Dimensional (2D) Array**

### 🔹 Declaration:

```java
dataType[][] arrayName = new dataType[rows][cols];
```

### 💻 Example:

```java
public class TwoDArray {
    public static void main(String[] args) {
        int[][] matrix = {
            {1, 2, 3},
            {4, 5, 6},
            {7, 8, 9}
        };
        
        // Access element
        System.out.println("Middle element: " + matrix[1][1]); // 5
        
        // Print all elements
        for (int i = 0; i < matrix.length; i++) {
            for (int j = 0; j < matrix[i].length; j++) {
                System.out.print(matrix[i][j] + " ");
            }
            System.out.println();
        }
    }
}
```

**Output:**

```
Middle element: 5
1 2 3
4 5 6
7 8 9
```

---

## ⚙️ **3. Common Array Operations**

| Operation    | Description          | Example                  |
|--------------|----------------------|--------------------------|
| **Access**   | Get element by index | `arr[2]`                 |
| **Update**   | Change element       | `arr[0] = 100;`          |
| **Length**   | Get size             | `arr.length`             |
| **Traverse** | Loop through         | `for (int x : arr)`      |
| **Sort**     | Sort array           | `Arrays.sort(arr);`      |
| **Copy**     | Copy array           | `Arrays.copyOf(arr, n);` |

---

### 💻 Example: (Array Operations)

```java
import java.util.Arrays;

public class ArrayOps {
    public static void main(String[] args) {
        int[] arr = {5, 2, 8, 1, 3};

        // Length
        System.out.println("Length: " + arr.length);

        // Sorting
        Arrays.sort(arr);
        System.out.println("Sorted: " + Arrays.toString(arr));

        // Copy
        int[] copy = Arrays.copyOf(arr, arr.length);
        System.out.println("Copy: " + Arrays.toString(copy));

        // Searching
        int index = Arrays.binarySearch(arr, 3);
        System.out.println("Index of 3: " + index);
    }
}
```

**Output:**

```
Length: 5
Sorted: [1, 2, 3, 5, 8]
Copy: [1, 2, 3, 5, 8]
Index of 3: 2
```

---

## 🧱 **4. Array of Objects**

You can store **objects** instead of primitive data types.

### 💻 Example:

```java
class Student {
    String name;
    Student(String name) { this.name = name; }
}

public class ArrayObject {
    public static void main(String[] args) {
        Student[] students = {
            new Student("Kanu"),
            new Student("Ravi"),
            new Student("Meera")
        };

        for (Student s : students) {
            System.out.println(s.name);
        }
    }
}
```

**Output:**

```
Kanu
Ravi
Meera
```

---

# 🧵 **B. Strings in Java**

### 🔹 String:

A **String** in Java is an **object** that represents a sequence of characters.
It belongs to the **`java.lang`** package.

### 🔸 Important:

In Java, `String` is **immutable**, meaning once created, it **cannot be changed**.

---

## 🧩 **1. Creating Strings**

```java
String s1 = "Java";             // String literal
String s2 = new String("Java"); // Using new keyword
```

---

## 🧠 **2. Common String Methods**

| Method               | Description                     | Example                            |
|----------------------|---------------------------------|------------------------------------|
| `length()`           | Returns length                  | `"Java".length()` → 4              |
| `charAt(i)`          | Returns character at index      | `"Java".charAt(2)` → 'v'           |
| `substring(a,b)`     | Extract substring               | `"Java".substring(1,3)` → "av"     |
| `equals()`           | Compare strings                 | `"a".equals("a")` → true           |
| `equalsIgnoreCase()` | Compare ignoring case           | `"A".equalsIgnoreCase("a")`        |
| `toUpperCase()`      | Converts to uppercase           | `"java".toUpperCase()`             |
| `toLowerCase()`      | Converts to lowercase           | `"JAVA".toLowerCase()`             |
| `trim()`             | Removes leading/trailing spaces | `"  hi  ".trim()` → "hi"           |
| `replace()`          | Replace chars                   | `"Java".replace('a','o')` → "Jovo" |
| `split()`            | Split by delimiter              | `"a,b,c".split(",")`               |

---

### 💻 Example:

```java
public class StringExample {
    public static void main(String[] args) {
        String name = " Java Programming ";

        System.out.println("Length: " + name.length());
        System.out.println("Trimmed: " + name.trim());
        System.out.println("Upper: " + name.toUpperCase());
        System.out.println("Substring: " + name.substring(1,5));
        System.out.println("Replace: " + name.replace("Java", "Kotlin"));
    }
}
```

---

## ⚙️ **3. String Comparison**

| Operator/Method | Checks             | Example                                |
|-----------------|--------------------|----------------------------------------|
| `==`            | Reference equality | `"Java" == new String("Java")` → false |
| `equals()`      | Value equality     | `"Java".equals("Java")` → true         |

### 💻 Example:

```java
String s1 = "Java";
String s2 = new String("Java");

System.out.println(s1 == s2);        // false
System.out.println(s1.equals(s2));   // true
```

---

# ⚡ **C. Mutable Strings**

Because normal `String` is immutable, Java provides:

* `StringBuilder` (non-thread-safe, **faster**)
* `StringBuffer` (thread-safe, **slower**)

---

## 🧱 **1. StringBuilder**

Used when you need to modify string content **frequently**.

### 💻 Example:

```java
public class BuilderExample {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder("Hello");
        sb.append(" Java");
        sb.insert(5, " World");
        sb.replace(0, 5, "Hi");
        sb.delete(3, 9);
        sb.reverse();

        System.out.println(sb); // Output: avaJ iH
    }
}
```

---

## 🧱 **2. StringBuffer**

Almost same as `StringBuilder`, but it is **thread-safe** (synchronized).

### 💻 Example:

```java
public class BufferExample {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("Hello");
        sb.append(" World");
        System.out.println(sb); // Hello World
    }
}
```

---

## 🧩 **Difference Between `String`, `StringBuilder`, `StringBuffer`**

| Feature       | `String`                      | `StringBuilder` | `StringBuffer` |
|---------------|-------------------------------|-----------------|----------------|
| Mutability    | Immutable                     | Mutable         | Mutable        |
| Thread Safety | Not thread-safe               | Not thread-safe | Thread-safe    |
| Performance   | Slow (new object each change) | Fast            | Slower         |
| Package       | `java.lang`                   | `java.lang`     | `java.lang`    |

---

## 🧠 **Summary Table**

| Topic            | Description          | Example                        |
|------------------|----------------------|--------------------------------|
| 1D Array         | Single row array     | `int[] arr = {1,2,3};`         |
| 2D Array         | Matrix-like          | `int[][] arr = {{1,2},{3,4}};` |
| Array Operations | Sort, copy, search   | `Arrays.sort(arr);`            |
| String           | Immutable            | `"Java".toUpperCase()`         |
| StringBuilder    | Mutable, fast        | `append(), insert(), delete()` |
| StringBuffer     | Mutable, thread-safe | `append(), reverse()`          |

---
