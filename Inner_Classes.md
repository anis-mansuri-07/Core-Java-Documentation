## 📘 9. Inner Classes in Java

---

### 🧠 **What are Inner Classes?**

An **inner class** is a class **defined inside another class**.
It helps in **logically grouping classes that are only used in one place**, and it increases **encapsulation**.

👉 Inner classes can access all members (even private) of the **outer class**.

---

### 📚 **Types of Inner Classes**

| Type                                           | Description                                                 |
|------------------------------------------------|-------------------------------------------------------------|
| 1. Non-static Inner Class (Member Inner Class) | Defined inside a class but **not static**                   |
| 2. Static Inner Class                          | Declared with `static` keyword                              |
| 3. Local Inner Class                           | Defined **inside a method**                                 |
| 4. Anonymous Inner Class                       | Class **without a name**, defined and instantiated together |

---

## 🧩 1. Non-static Inner Class (Member Inner Class)

* Belongs to an instance of the outer class.
* Can access **all members** (including private) of the outer class.
* To create its object, you must first create the **outer class object**.

### ✅ Example:

```java
public class Outer {
    private String message = "Hello from Outer Class";

    // Non-static inner class
    class Inner {
        void display() {
            System.out.println(message); // Access outer class private member
        }
    }

    public static void main(String[] args) {
        Outer outer = new Outer();
        Outer.Inner inner = outer.new Inner(); // create using outer instance
        inner.display();
    }
}
```

**Output:**

```
Hello from Outer Class
```

---

## ⚙️ 2. Static Inner Class

* Declared with the `static` keyword.
* Can **only access static members** of the outer class directly.
* Does **not require an outer class object** to be instantiated.

### ✅ Example:

```java
public class OuterStatic {
    private static String message = "Static Inner Example";

    static class Inner {
        void show() {
            System.out.println(message); // Only static members
        }
    }

    public static void main(String[] args) {
        OuterStatic.Inner obj = new OuterStatic.Inner(); // no outer instance needed
        obj.show();
    }
}
```

**Output:**

```
Static Inner Example
```

---

## 🧭 3. Local Inner Class (Inside a Method)

* Defined **inside a method** of the outer class.
* Can access:

    * All **members of the outer class**.
    * **Local variables** of the method **only if they are `final` or effectively final**.

### ✅ Example:

```java
public class OuterLocal {
    void outerMethod() {
        String greeting = "Hello from Local Inner";

        // Local inner class
        class LocalInner {
            void display() {
                System.out.println(greeting);
            }
        }

        LocalInner obj = new LocalInner();
        obj.display();
    }

    public static void main(String[] args) {
        OuterLocal outer = new OuterLocal();
        outer.outerMethod();
    }
}
```

**Output:**

```
Hello from Local Inner
```

---

## 🕵️ 4. Anonymous Inner Class

* A **class without a name**.
* Used to **override methods** of a class or implement an interface **inline**.
* Commonly used in:

    * Event handling
    * Threads
    * Functional-style short code

---

### ✅ Example 1: Extending a class

```java
abstract class Animal {
    abstract void sound();
}

public class AnonymousExample {
    public static void main(String[] args) {
        // Anonymous inner class
        Animal dog = new Animal() {
            void sound() {
                System.out.println("Dog barks");
            }
        };

        dog.sound();
    }
}
```

**Output:**

```
Dog barks
```

---

### ✅ Example 2: Implementing an Interface

```java
interface Greeting {
    void sayHello();
}

public class AnonymousInterface {
    public static void main(String[] args) {
        Greeting g = new Greeting() {
            public void sayHello() {
                System.out.println("Hello from Anonymous Inner Class");
            }
        };
        g.sayHello();
    }
}
```

**Output:**

```
Hello from Anonymous Inner Class
```

---

## 🧾 Summary Table

| Type                 | Where Defined             | Access to Outer Members           | Requires Outer Object | Common Use                  |
|----------------------|---------------------------|-----------------------------------|-----------------------|-----------------------------|
| **Non-static Inner** | Inside class (non-static) | All members                       | ✅ Yes                 | Tight coupling              |
| **Static Inner**     | Inside class (static)     | Only static members               | ❌ No                  | Helper/utility classes      |
| **Local Inner**      | Inside a method           | Final/effectively final variables | ✅ Yes                 | Encapsulation within method |
| **Anonymous Inner**  | Inline, without name      | Depends on context                | ✅ Usually             | Event handling, short logic |

---

### 💡 Real-Life Analogy

Imagine an **Outer class** as a **Laptop**:

* **Non-static inner class** → a **battery** (depends on laptop instance)
* **Static inner class** → a **manual** (can exist without laptop instance)
* **Local inner class** → a **technician tool inside a repair method**
* **Anonymous inner class** → a **temporary technician** fixing the issue once

---
