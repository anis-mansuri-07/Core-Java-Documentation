# 📌 1. Basics

## 🔹 History of Java
- **Developed by:** James Gosling at Sun Microsystems in **1991** (initially called *Oak*).
- **Renamed to Java** in 1995, inspired by *Java Coffee*.
- Designed with the principle **“Write Once, Run Anywhere (WORA)”**.
- Acquired by **Oracle Corporation** in 2010.
- Today, Java is one of the most popular and widely used programming languages for **web, mobile, desktop, and enterprise applications**.

---

## 🔹 Features of Java
1. **Platform Independence**
    - Java programs are compiled into **bytecode** (.class files) which run on the **Java Virtual Machine (JVM)**.
    - This makes Java platform-independent across OS like Windows, Linux, and macOS.

2. **Object-Oriented**
    - Based on real-world objects (Encapsulation, Inheritance, Polymorphism, Abstraction).

3. **Simple & Familiar**
    - Easy to learn, syntax is similar to C/C++ but with fewer complexities (no pointers, no operator overloading).

4. **Secure**
    - No direct memory access, runs inside JVM with security manager and sandboxing.

5. **Robust**
    - Strong memory management, automatic garbage collection, exception handling.

6. **Multithreaded**
    - Supports concurrent execution of multiple threads.

7. **Distributed**
    - Built-in support for networking (e.g., RMI, CORBA).

8. **High Performance**
    - JIT (Just-In-Time) compiler improves execution speed.

9. **Dynamic**
    - Can dynamically load classes and adapt to evolving environments.

---

## 🔹 JDK, JRE, JVM
- **JVM (Java Virtual Machine)**
    - The engine that runs Java bytecode.
    - Provides platform independence by interpreting bytecode into machine code.
    - Responsible for **memory management, garbage collection, and security**.

- **JRE (Java Runtime Environment)**
    - Provides the environment to run Java applications.
    - Contains JVM + libraries + other files required for execution.
    - Does **not** contain development tools (compiler, debugger).

- **JDK (Java Development Kit)**
    - Complete package for developers.
    - Contains JRE + development tools (`javac`, `java`, `javadoc`, `javap`).
    - Needed for **compiling and running** Java programs.

---

## 🔹 Java Version Timeline & Key Features

| Version | Year | Major Features Introduced |
|---------|------|---------------------------|
| **JDK 1.0** | 1996 | First stable release (basic classes, AWT, Applets). |
| **JDK 1.2 (Java 2)** | 1998 | Collections Framework, Swing, strictfp keyword. |
| **JDK 1.4** | 2002 | assert keyword, NIO (New Input/Output), Logging API. |
| **Java 5 (1.5)** | 2004 | Generics, Annotations, Autoboxing, Enums, varargs, Enhanced for loop. |
| **Java 6** | 2006 | Scripting support, improvements in JDBC, Web services. |
| **Java 7** | 2011 | try-with-resources, diamond operator, multi-catch, switch on String. |
| **Java 8** | 2014 | **Lambda Expressions, Stream API, Functional Interfaces, Default methods, Date/Time API**. |
| **Java 9** | 2017 | **Modules (Project Jigsaw), JShell (REPL)**, improved Stream API. |
| **Java 10** | 2018 | **Local-variable type inference (`var`)**. |
| **Java 11 (LTS)** | 2018 | HTTP Client API, String methods (`isBlank`, `lines`, `repeat`). |
| **Java 12** | 2019 | Switch expressions (preview). |
| **Java 13** | 2019 | Text blocks (preview). |
| **Java 14** | 2020 | Switch expressions (standard), Records (preview). |
| **Java 15** | 2020 | Sealed classes (preview), hidden classes. |
| **Java 16** | 2021 | Records (standard), Pattern matching for `instanceof`. |
| **Java 17 (LTS)** | 2021 | Sealed classes (standard), Strong encapsulation of JDK internals. |
| **Java 18** | 2022 | Simple web server, UTF-8 by default. |
| **Java 19** | 2022 | Virtual threads (preview), Record patterns (preview). |
| **Java 20** | 2023 | Scoped values (incubator), Pattern matching improvements. |
| **Java 21 (LTS)** | 2023 | Virtual Threads (final), Sequenced Collections, Pattern matching (final), String Templates (preview). |

---

✅ **Current LTS (Long-Term Support) Versions:**
- **Java 8** (2014)
- **Java 11** (2018)
- **Java 17** (2021)
- **Java 21** (2023 – Latest LTS)

---

## 📖 Summary
- Java was built to be **simple, secure, and platform-independent**.
- The **JVM makes Java cross-platform**.
- Every new Java version brings **language enhancements, performance improvements, and new APIs**.  
