# 📘 **12. File I/O (java.io & java.nio)**

File I/O in Java allows you to **read from** and **write to** files stored on your system.
Java provides two main packages for this purpose:

* `java.io` → Traditional I/O (stream-based)
* `java.nio` → New I/O (buffer and channel-based, faster)

---

## 🧩 1. **File Handling**

The `java.io.File` class is used to **represent file and directory paths**.

### ✅ Example: Basic File operations

```java
import java.io.File;
import java.io.IOException;

public class FileExample {
    public static void main(String[] args) {
        File file = new File("example.txt"); // file object

        try {
            if (file.createNewFile()) {
                System.out.println("File created: " + file.getName());
            } else {
                System.out.println("File already exists.");
            }

            System.out.println("File path: " + file.getAbsolutePath());
            System.out.println("Is writable? " + file.canWrite());
            System.out.println("Is readable? " + file.canRead());
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

---

## 📄 2. **Reading and Writing Files**

### 🖊️ Using `FileWriter` (Character Stream)

```java
import java.io.FileWriter;
import java.io.IOException;

public class WriteFile {
    public static void main(String[] args) {
        try {
            FileWriter writer = new FileWriter("data.txt");
            writer.write("Hello, Java File Handling!");
            writer.close();
            System.out.println("Successfully written to the file.");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

---

### 📖 Using `FileReader` (Character Stream)

```java
import java.io.FileReader;
import java.io.IOException;

public class ReadFile {
    public static void main(String[] args) {
        try {
            FileReader reader = new FileReader("data.txt");
            int ch;
            while ((ch = reader.read()) != -1) {
                System.out.print((char) ch);
            }
            reader.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

---

## ⚡ 3. **Streams**

Streams are **flows of data** between a source and a destination.

### Types of Streams:

| Type                  | Description                              | Classes                               |
|-----------------------|------------------------------------------|---------------------------------------|
| **Byte Streams**      | Handle binary data (images, audio, etc.) | `FileInputStream`, `FileOutputStream` |
| **Character Streams** | Handle text data                         | `FileReader`, `FileWriter`            |

---

### 🧱 Example: Byte Streams

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class ByteStreamExample {
    public static void main(String[] args) {
        try {
            FileOutputStream fos = new FileOutputStream("byteData.txt");
            fos.write("Byte Stream Example".getBytes());
            fos.close();

            FileInputStream fis = new FileInputStream("byteData.txt");
            int i;
            while ((i = fis.read()) != -1) {
                System.out.print((char) i);
            }
            fis.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

---

## 🚀 4. **Buffered Streams (Faster I/O)**

Buffered Streams store data in memory before reading/writing, improving performance.

### Example: `BufferedReader` & `BufferedWriter`

```java
import java.io.*;

public class BufferedExample {
    public static void main(String[] args) {
        try {
            BufferedWriter bw = new BufferedWriter(new FileWriter("buffered.txt"));
            bw.write("Buffered Writing Example");
            bw.close();

            BufferedReader br = new BufferedReader(new FileReader("buffered.txt"));
            String line;
            while ((line = br.readLine()) != null) {
                System.out.println(line);
            }
            br.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

---

## 🧠 5. **`java.nio` (New I/O)**

Introduced in Java 1.4 — faster and more efficient for large data.

It uses **channels** and **buffers**.

### Example: Reading File using `java.nio.file`

```java
import java.nio.file.*;
import java.io.IOException;
import java.util.List;

public class NIOExample {
    public static void main(String[] args) {
        try {
            Path path = Paths.get("data.txt");

            // Read all lines from file
            List<String> lines = Files.readAllLines(path);
            for (String line : lines) {
                System.out.println(line);
            }

            // Write to file
            Files.write(Paths.get("output.txt"), "Hello NIO!".getBytes());
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

---

## ⚙️ **Summary Table**

| Concept       | Class/Interface                       | Description                  |
|---------------|---------------------------------------|------------------------------|
| File handling | `File`                                | Represents file or directory |
| Writing       | `FileWriter`, `BufferedWriter`        | Write text data              |
| Reading       | `FileReader`, `BufferedReader`        | Read text data               |
| Byte Stream   | `FileInputStream`, `FileOutputStream` | Read/write binary data       |
| NIO           | `Files`, `Path`, `Paths`              | Modern file I/O              |
| Buffering     | `BufferedReader`, `BufferedWriter`    | Improves performance         |

---
