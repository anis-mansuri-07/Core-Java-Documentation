# 🎯 **4. Object-Oriented Programming (OOP) in Java**

OOP is a programming paradigm that organizes software design around **objects** rather than functions or logic.
Each object represents a **real-world entity** — with its **state (data)** and **behavior (methods)**.

---

## 🧩 1. **Class and Object**

### 🔹 Class:

A **class** is a **blueprint** or **template** for creating objects.

It defines:

* **Fields (variables)** — represent the state of the object.
* **Methods** — define the behavior or actions.

### 🔹 Object:

An **object** is an **instance** of a class.

It contains actual values assigned to fields and can call methods defined in the class.

### 💻 Example:

```java
class Car {
    // Fields (attributes)
    String color;
    String brand;
    int speed;

    // Method (behavior)
    void drive() {
        System.out.println(brand + " is driving at " + speed + " km/h");
    }
}

public class Main {
    public static void main(String[] args) {
        // Create objects
        Car car1 = new Car();
        car1.color = "Red";
        car1.brand = "Tesla";
        car1.speed = 120;

        car1.drive(); // Output: Tesla is driving at 120 km/h
    }
}
```

---

## 🧱 2. **Constructor**

A **constructor** is a special method that is called **automatically** when an object is created.
It initializes the object.

### 🔹 Rules:

* Same name as the class.
* No return type (not even `void`).
* Can be **parameterized** or **default**.

### 💻 Example:

```java
class Student {
    String name;
    int age;

    // Default constructor
    Student() {
        System.out.println("Default constructor called");
    }

    // Parameterized constructor
    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}

public class Main {
    public static void main(String[] args) {
        Student s1 = new Student();                // Default
        Student s2 = new Student("Kanu", 22);      // Parameterized
    }
}
```

---

## 🔁 3. **`this` keyword**

The `this` keyword refers to the **current object** of the class.
It is mainly used to **differentiate** between class variables and method parameters.

### 💻 Example:

```java
class Student {
    String name;

    Student(String name) {
        this.name = name;  // 'this' refers to the current object's field
    }

    void show() {
        System.out.println("Student name: " + this.name);
    }
}
```

---

## 🧬 4. **Inheritance (`extends`)**

**Inheritance** allows one class (child/subclass) to **inherit fields and methods** from another class (parent/superclass).

It supports **code reusability** and a hierarchical relationship.

### 🔹 Syntax:

```java
class Parent {
    void greet() {
        System.out.println("Hello from Parent");
    }
}

class Child extends Parent {
    void message() {
        System.out.println("Hello from Child");
    }
}

public class Main {
    public static void main(String[] args) {
        Child obj = new Child();
        obj.greet();   // Inherited method
        obj.message();
    }
}
```

---

## 🧩 5. **Polymorphism**

Polymorphism = **many forms**.

It allows a single function name or operator to behave differently based on context.

### 🔸 Two Types:

1. **Compile-time Polymorphism (Method Overloading)**
2. **Runtime Polymorphism (Method Overriding)**

---

### 🧠 (a) **Method Overloading** (Compile-time)

Same method name, **different parameters** (number or type).

```java
class Calculator {
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
}
```

---

### 🧠 (b) **Method Overriding** (Runtime)

Child class provides a **specific implementation** of a method already defined in the parent class.

```java
class Animal {
    void sound() {
        System.out.println("Animal makes a sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog(); // Upcasting
        a.sound(); // Output: Dog barks
    }
}
```

---

## ⚙️ 6. **Abstraction**

**Abstraction** means **hiding implementation details** and showing only essential information.

It can be achieved by:

1. **Abstract classes**
2. **Interfaces**

---

### 🔹 Abstract Class

* Declared using `abstract` keyword.
* Can have **abstract methods** (without body) and **normal methods** (with body).
* Cannot be instantiated.

```java
abstract class Shape {
    abstract void draw(); // abstract method

    void info() { // concrete method
        System.out.println("This is a shape");
    }
}

class Circle extends Shape {
    void draw() {
        System.out.println("Drawing Circle");
    }
}
```

---

### 🔹 Interface

* A **fully abstract** type (before Java 8).
* Defines a **contract** for classes to implement.
* Methods are **public and abstract** by default.

```java
interface Drawable {
    void draw();
}

class Rectangle implements Drawable {
    public void draw() {
        System.out.println("Drawing Rectangle");
    }
}
```

---

## 🔒 7. **Encapsulation**

Encapsulation = **data hiding** + **data protection**.
It means **wrapping fields and methods together** in a class and making fields **private** with **public getters/setters**.

### 💻 Example:

```java
class Account {
    private double balance;

    public void setBalance(double balance) {
        if (balance > 0)
            this.balance = balance;
    }

    public double getBalance() {
        return balance;
    }
}
```

Encapsulation ensures that data is **not directly accessible**, protecting it from accidental modification.

---

## 🔑 8. **Important Keywords**

### 🔸 `super`

Used to refer to the **immediate parent class**.

* Call parent class constructor: `super()`
* Access parent class methods or variables: `super.method()`

```java
class Parent {
    Parent() { System.out.println("Parent constructor"); }
}

class Child extends Parent {
    Child() {
        super(); // call parent constructor
        System.out.println("Child constructor");
    }
}
```

---

### 🔸 `final`

Used to **prevent modification**.

* **final variable** → cannot be changed
* **final method** → cannot be overridden
* **final class** → cannot be extended

```java
final class Constants {
    final double PI = 3.14159;
}
```

---

### 🔸 `static`

Belongs to the **class**, not to the object.

* Can access without creating an object.
* Commonly used for constants, utility methods, and shared variables.

```java
class MathUtil {
    static int square(int x) {
        return x * x;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(MathUtil.square(5)); // No object needed
    }
}
```

---

## 🧠 Summary Table

| Concept        | Purpose                      | Example Keyword            |
|----------------|------------------------------|----------------------------|
| Class & Object | Blueprint and instance       | `class`                    |
| Constructor    | Initialize objects           | `Constructor()`            |
| this           | Current object reference     | `this.name = name;`        |
| Inheritance    | Reuse code from parent class | `extends`                  |
| Polymorphism   | Many forms of same method    | `@Override`                |
| Abstraction    | Hiding implementation        | `abstract`, `interface`    |
| Encapsulation  | Data hiding                  | `private`, `getter/setter` |
| super          | Access parent class          | `super()`                  |
| final          | Restrict change              | `final`                    |
| static         | Belongs to class             | `static`                   |


