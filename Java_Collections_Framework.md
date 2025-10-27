## 📘 10. Java Collections Framework (JCF)

---

### 🧠 What is the Java Collections Framework?

* A **set of classes and interfaces** in `java.util` package.
* Provides **ready-made data structures** (dynamic arrays, sets, maps, queues, etc.).
* Makes it easier to **store, manipulate, and traverse groups of objects**.

---

### ⚙️ **Hierarchy Overview**

```
              Collection (Interface)
               /       |         \
          List        Set       Queue
           |           |          |
     ArrayList,    HashSet,   PriorityQueue
     LinkedList,   TreeSet
     Vector

                  Map (Interface)
                   /         \
             HashMap       TreeMap
```

---

## 🧩 1. Core Interfaces

| Interface | Description                                 | Duplicate Allowed   | Ordered   |
|-----------|---------------------------------------------|---------------------|-----------|
| **List**  | Stores elements in a sequence (index-based) | ✅ Yes               | ✅ Yes     |
| **Set**   | Stores **unique** elements                  | ❌ No                | ❌ No      |
| **Map**   | Stores **key-value pairs**                  | ❌ No duplicate keys | ❌ Depends |
| **Queue** | Stores elements in **FIFO** order           | ✅ Yes               | ✅ Yes     |

---

## 🧰 2. List Interface Implementations

### ✅ **(a) ArrayList**

* Dynamic array (resizable)
* Fast for random access, slow for insert/delete

```java
import java.util.*;

public class ArrayListExample {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("Java");
        list.add("Python");
        list.add("C++");
        
        System.out.println(list);  // [Java, Python, C++]
        list.remove("Python");
        System.out.println(list);  // [Java, C++]
        System.out.println(list.get(1)); // C++
    }
}
```

---

### ✅ **(b) LinkedList**

* Doubly linked list implementation
* Better for frequent insertion/deletion

```java
import java.util.*;

public class LinkedListExample {
    public static void main(String[] args) {
        LinkedList<Integer> nums = new LinkedList<>();
        nums.add(10);
        nums.add(20);
        nums.addFirst(5);
        System.out.println(nums);  // [5, 10, 20]
    }
}
```

---

## 🧩 3. Set Interface Implementations

### ✅ **(a) HashSet**

* Stores unique elements only
* **No order** (unordered collection)
* Uses **hashing** for fast lookup

```java
import java.util.*;

public class HashSetExample {
    public static void main(String[] args) {
        Set<String> set = new HashSet<>();
        set.add("Apple");
        set.add("Banana");
        set.add("Apple"); // duplicate ignored
        System.out.println(set); // [Banana, Apple] (order not guaranteed)
    }
}
```

---

### ✅ **(b) TreeSet**

* Stores unique elements in **sorted order**
* Uses **Red-Black Tree** internally

```java
import java.util.*;

public class TreeSetExample {
    public static void main(String[] args) {
        Set<Integer> numbers = new TreeSet<>();
        numbers.add(30);
        numbers.add(10);
        numbers.add(20);
        System.out.println(numbers); // [10, 20, 30]
    }
}
```

---

## 🧩 4. Map Interface Implementations

### ✅ **(a) HashMap**

* Stores **key-value pairs**
* **Unordered**
* **Duplicate keys not allowed**, but values can repeat

```java
import java.util.*;

public class HashMapExample {
    public static void main(String[] args) {
        Map<Integer, String> map = new HashMap<>();
        map.put(1, "Java");
        map.put(2, "Python");
        map.put(3, "Java");
        
        System.out.println(map);         // {1=Java, 2=Python, 3=Java}
        System.out.println(map.get(2));  // Python
        map.remove(3);
        System.out.println(map);         // {1=Java, 2=Python}
    }
}
```

---

### ✅ **(b) TreeMap**

* Stores key-value pairs in **sorted order of keys**
* Based on **Red-Black Tree**

```java
import java.util.*;

public class TreeMapExample {
    public static void main(String[] args) {
        Map<String, Integer> map = new TreeMap<>();
        map.put("Banana", 20);
        map.put("Apple", 10);
        map.put("Cherry", 30);

        System.out.println(map); // {Apple=10, Banana=20, Cherry=30}
    }
}
```

---

## 🧩 5. Queue Interface Implementation

### ✅ **PriorityQueue**

* Elements are ordered according to **natural ordering** or a **Comparator**.
* **Does not maintain insertion order.**

```java
import java.util.*;

public class PriorityQueueExample {
    public static void main(String[] args) {
        PriorityQueue<Integer> pq = new PriorityQueue<>();
        pq.add(30);
        pq.add(10);
        pq.add(20);
        
        System.out.println(pq);      // [10, 30, 20] (internal heap order)
        System.out.println(pq.poll()); // removes smallest: 10
        System.out.println(pq);        // [20, 30]
    }
}
```

---

## 🔄 6. Iterators in Collection Framework

Used to **traverse elements** in a Collection.

---

### ✅ **Iterator**

* Works for all Collection types.
* One direction only (forward traversal).

```java
import java.util.*;

public class IteratorExample {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));
        Iterator<String> it = list.iterator();
        
        while(it.hasNext()) {
            System.out.println(it.next());
        }
    }
}
```

---

### ✅ **ListIterator**

* Used only for **List** (ArrayList, LinkedList)
* Can traverse in **both directions**
* Can **add, remove, or modify** elements while iterating

```java
import java.util.*;

public class ListIteratorExample {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>(Arrays.asList("One", "Two", "Three"));
        ListIterator<String> it = list.listIterator();
        
        // Forward direction
        while(it.hasNext()) {
            System.out.println(it.next());
        }
        
        // Backward direction
        while(it.hasPrevious()) {
            System.out.println(it.previous());
        }
    }
}
```

---

## 🧾 Summary Table

| Interface | Implementation            | Order                | Duplicates | Key Feature           |
|-----------|---------------------------|----------------------|------------|-----------------------|
| `List`    | `ArrayList`, `LinkedList` | ✅ Ordered            | ✅ Yes      | Indexed access        |
| `Set`     | `HashSet`, `TreeSet`      | ❌ Unordered / Sorted | ❌ No       | Unique elements       |
| `Map`     | `HashMap`, `TreeMap`      | ❌ / ✅ Sorted by key  | ❌ (keys)   | Key-value pairs       |
| `Queue`   | `PriorityQueue`           | ❌ Natural order      | ✅ Yes      | FIFO / Priority-based |

---

### 💡 Real-life Analogy

| Collection Type | Real-world Example                       |
|-----------------|------------------------------------------|
| **List**        | To-do list (ordered, duplicates allowed) |
| **Set**         | Student roll numbers (unique, unordered) |
| **Map**         | Dictionary (word → meaning)              |
| **Queue**       | Waiting line (first come, first serve)   |

---
