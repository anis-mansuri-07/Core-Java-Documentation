# 🎯 **5. Packages & Access Modifiers in Java**

---

## 🧩 **A. Packages in Java**

### 🔹 What is a Package?

A **package** is a **namespace** that organizes a group of related classes and interfaces.

Think of it like a **folder** in your computer that groups similar files together.

📦 **Purpose of Packages**

* To **avoid naming conflicts** (two classes with same name can exist in different packages)
* To **organize code logically**
* To **provide access control**
* To **reuse classes easily**

---

### 🔸 **Types of Packages**

| Type                      | Description           | Example                                   |
|---------------------------|-----------------------|-------------------------------------------|
| **Built-in packages**     | Provided by Java API  | `java.util`, `java.io`, `java.lang`, etc. |
| **User-defined packages** | Created by developers | `com.myproject.utils`, `org.example.app`  |

---

## 🧰 **1. Built-in Packages**

Java provides many pre-defined packages in its standard library.

| Package     | Purpose                                      | Example                         |
|-------------|----------------------------------------------|---------------------------------|
| `java.lang` | Core classes (String, Math, Object, etc.)    | `String name = "Java";`         |
| `java.util` | Utility classes (Collections, Scanner, etc.) | `import java.util.Scanner;`     |
| `java.io`   | Input/output operations                      | `File`, `BufferedReader`, etc.  |
| `java.sql`  | Database connectivity                        | `Connection`, `Statement`, etc. |
| `java.time` | Date and time API                            | `LocalDate`, `LocalTime`, etc.  |

---

### 💻 **Example (Built-in Package):**

```java
import java.util.Scanner;

public class InputExample {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in); // from java.util package
        System.out.print("Enter your name: ");
        String name = sc.nextLine();
        System.out.println("Hello, " + name);
    }
}
```

---

## 🏗️ **2. User-defined Packages**

You can create your own packages to organize project classes.

### 📁 Example Folder Structure:

```
src/
 └── com/
      └── myapp/
           ├── model/
           │    └── Student.java
           └── main/
                └── MainApp.java
```

---

### 💻 **Student.java**

```java
package com.myapp.model; // package declaration

public class Student {
    public String name;

    public void show() {
        System.out.println("Student Name: " + name);
    }
}
```

---

### 💻 **MainApp.java**

```java
package com.myapp.main;

import com.myapp.model.Student; // importing user-defined package

public class MainApp {
    public static void main(String[] args) {
        Student s = new Student();
        s.name = "Kanu";
        s.show();
    }
}
```

### 🧠 Key Notes:

* The **`package`** statement must be the **first line** in the file (before imports).
* You must **match folder structure** with package name.
* To use classes from another package → use **`import`**.

---

## 🧱 **B. Access Modifiers**

Access Modifiers define **how accessible** a class, variable, or method is to other classes.

---

### 🔹 **Types of Access Modifiers**

| Modifier                | Within Class | Within Package | Subclass (Different Package) | Other Packages |
|-------------------------|--------------|----------------|------------------------------|----------------|
| `public`                | ✅            | ✅              | ✅                            | ✅              |
| `protected`             | ✅            | ✅              | ✅                            | ❌              |
| *default* (no modifier) | ✅            | ✅              | ❌                            | ❌              |
| `private`               | ✅            | ❌              | ❌                            | ❌              |

---

### 🔹 1. **`public`**

* Accessible **everywhere** — from any class and any package.

```java
public class Animal {
    public void sound() {
        System.out.println("Animal makes a sound");
    }
}
```

---

### 🔹 2. **`private`**

* Accessible **only within the same class**.
* Not visible to subclasses or other packages.

```java
class Account {
    private double balance;

    private void showBalance() {
        System.out.println("Balance: " + balance);
    }

    public void deposit(double amount) {
        balance += amount;
        showBalance(); // allowed inside same class
    }
}
```

---

### 🔹 3. **`protected`**

* Accessible **within the same package** and by **subclasses (even in other packages)**.

```java
package animals;

public class Animal {
    protected void eat() {
        System.out.println("Animal eats");
    }
}
```

```java
package zoo;

import animals.Animal;

public class Dog extends Animal {
    public void display() {
        eat(); // allowed because Dog is a subclass
    }
}
```

---

### 🔹 4. **Default (no modifier)**

* When no modifier is specified → it's **package-private**.
* Accessible **only within the same package**, not from outside.

```java
class Vehicle {  // default access
    void drive() {
        System.out.println("Driving vehicle");
    }
}
```

If you try to access `Vehicle` from a different package, you’ll get a **compile-time error**.

---

## 🧩 **Example Combining All Modifiers**

```java
package com.demo;

public class ModifierExample {
    public int a = 10;        // accessible everywhere
    private int b = 20;       // only within this class
    protected int c = 30;     // accessible within package + subclass
    int d = 40;               // default → package-private

    public void showAll() {
        System.out.println(a + " " + b + " " + c + " " + d);
    }
}
```

---

## 🔐 **Summary Table**

| Modifier    | Class | Package | Subclass (diff package) | World | Example                |
|-------------|-------|---------|-------------------------|-------|------------------------|
| `public`    | ✅     | ✅       | ✅                       | ✅     | `public void print()`  |
| `protected` | ✅     | ✅       | ✅                       | ❌     | `protected int age;`   |
| *(default)* | ✅     | ✅       | ❌                       | ❌     | `void display()`       |
| `private`   | ✅     | ❌       | ❌                       | ❌     | `private String name;` |

---

## 🧠 **Key Points to Remember**

* Only **one public class** is allowed per `.java` file.
* If the class is **public**, the filename **must match** the class name.
* Use **`import`** to access classes from different packages.
* **Encapsulation** often uses `private` fields + `public` getters/setters.
* **Protected** is mainly used in **inheritance** scenarios.
