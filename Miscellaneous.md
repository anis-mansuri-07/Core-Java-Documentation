# 📘 **14. Miscellaneous Concepts in Java**

This topic covers several useful but often-overlooked features of Java:

1. `Object` class methods (`equals`, `hashCode`, `toString`)
2. `enum`
3. Varargs (`...`)
4. Static blocks & Initialization blocks

---

## 🔹 1. `Object` Class Methods

Every Java class **automatically extends** the `Object` class (either directly or indirectly).
So all classes inherit these important methods from `java.lang.Object`.

### ⚙️ Commonly Used Methods

| Method               | Description                                   |
|----------------------|-----------------------------------------------|
| `equals(Object obj)` | Compares two objects for equality             |
| `hashCode()`         | Returns integer hash code for the object      |
| `toString()`         | Returns a string representation of the object |

---

### ✅ Example: `equals()`, `hashCode()`, `toString()`

```java
class Student {
    int id;
    String name;

    Student(int id, String name) {
        this.id = id;
        this.name = name;
    }

    // Override equals()
    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (!(obj instanceof Student)) return false;
        Student s = (Student) obj;
        return this.id == s.id && this.name.equals(s.name);
    }

    // Override hashCode()
    @Override
    public int hashCode() {
        return id * 31 + name.hashCode();
    }

    // Override toString()
    @Override
    public String toString() {
        return "Student{id=" + id + ", name='" + name + "'}";
    }
}

public class ObjectMethodsExample {
    public static void main(String[] args) {
        Student s1 = new Student(1, "Kanu");
        Student s2 = new Student(1, "Kanu");

        System.out.println(s1.equals(s2));   // true
        System.out.println(s1.hashCode());   // same hash code
        System.out.println(s2.hashCode());
        System.out.println(s1.toString());   // Student{id=1, name='Kanu'}
    }
}
```

✅ **Output:**

```
true
<Student HashCodes>
Student{id=1, name='Kanu'}
```

---

## 🔹 2. `enum` (Enumerations)

### 👉 Definition:

An `enum` is a special data type that represents a **group of constants** (fixed values).

> It improves code readability and type safety.

---

### ✅ Example 1: Basic Enum

```java
enum Day {
    SUNDAY, MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY;
}

public class EnumExample {
    public static void main(String[] args) {
        Day today = Day.MONDAY;

        switch (today) {
            case MONDAY:
                System.out.println("Start of the week!");
                break;
            case FRIDAY:
                System.out.println("Almost weekend!");
                break;
            default:
                System.out.println("Regular day.");
        }
    }
}
```

✅ Output:

```
Start of the week!
```

---

### ✅ Example 2: Enum with fields and methods

```java
enum Level {
    LOW(1), MEDIUM(2), HIGH(3);

    private int code;

    Level(int code) {
        this.code = code;
    }

    public int getCode() {
        return code;
    }
}

public class EnumAdvanced {
    public static void main(String[] args) {
        Level l = Level.HIGH;
        System.out.println(l + " has code " + l.getCode());
    }
}
```

✅ Output:

```
HIGH has code 3
```

---

## 🔹 3. Varargs (`...`)

### 👉 Definition:

Varargs (Variable Arguments) let you pass a **variable number of arguments** to a method.

> Internally, they are treated as an **array**.

---

### ✅ Example:

```java
public class VarargsExample {
    static void sum(int... numbers) {
        int total = 0;
        for (int n : numbers) {
            total += n;
        }
        System.out.println("Sum = " + total);
    }

    public static void main(String[] args) {
        sum(1, 2);          // 3
        sum(1, 2, 3, 4, 5); // 15
    }
}
```

✅ Output:

```
Sum = 3
Sum = 15
```

> 💡 You can pass any number of integers (including none).

---

### ⚠️ Rules for Varargs:

1. Only **one vararg parameter** per method.
2. Must be the **last parameter** in the method signature.

✅ Example:

```java
void print(String msg, int... nums) { ... }   // ✅ Valid
void print(int... nums, String msg) { ... }   // ❌ Invalid
```

---

## 🔹 4. Static Blocks & Initialization Blocks

### 🔸 **Static Block**

* Runs **only once** when the **class is loaded**.
* Used to **initialize static variables** or perform setup tasks.

### ✅ Example:

```java
public class StaticBlockExample {
    static int count;

    static {
        count = 10;
        System.out.println("Static block executed!");
    }

    public static void main(String[] args) {
        System.out.println("Main method executed!");
        System.out.println("Count = " + count);
    }
}
```

✅ Output:

```
Static block executed!
Main method executed!
Count = 10
```

---

### 🔸 **Initialization Block (Instance Block)**

* Runs **every time an object is created**, **before** the constructor.
* Used for **common code** shared by all constructors.

### ✅ Example:

```java
public class InitBlockExample {
    {
        System.out.println("Initialization block executed!");
    }

    InitBlockExample() {
        System.out.println("Constructor executed!");
    }

    public static void main(String[] args) {
        new InitBlockExample();
        new InitBlockExample();
    }
}
```

✅ Output:

```
Initialization block executed!
Constructor executed!
Initialization block executed!
Constructor executed!
```

---

## 🧠 **Summary Table**

| Concept      | Description                     | Example                        |
|--------------|---------------------------------|--------------------------------|
| `equals()`   | Compares object values          | `obj1.equals(obj2)`            |
| `hashCode()` | Returns integer hash code       | Used in hashing                |
| `toString()` | String representation of object | `"Student{id=1}"`              |
| `enum`       | Defines a set of constants      | `enum Day { MONDAY, TUESDAY }` |
| Varargs      | Variable number of args         | `void print(int... nums)`      |
| Static Block | Runs once when class loads      | `static { ... }`               |
| Init Block   | Runs before constructor         | `{ ... }`                      |

---