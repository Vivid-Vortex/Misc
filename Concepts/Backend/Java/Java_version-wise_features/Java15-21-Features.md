# Java 15–21 Features

This note covers four useful Java features introduced or previewed between Java 14 and Java 21.

## 1. Text Blocks (Java 15)

Text blocks make it easier to write multi-line strings. Use three double quotes to start and end the text block.

```java
String message = """
        Hello,
        Welcome to Java!
        """;
```

**Why use it?** It makes multi-line text, JSON, SQL, and similar content easier to read.

## 2. Records (Preview in Java 14; final in Java 16)

A record is a short way to create a class whose main purpose is to hold data. Java automatically provides a constructor, accessor methods, `equals()`, `hashCode()`, and `toString()`.

```java
public record Employee(String name, int age) {}

// Usage
Employee employee = new Employee("Amit", 30);
System.out.println(employee.name());
```

**Why use it?** It reduces boilerplate code for simple data-carrier classes. Records are shallowly immutable: their component fields cannot be reassigned, but a referenced mutable object can still be changed.

## 3. Sequenced Collections (Java 21)

Sequenced Collections provide a common way to work with collections that have a defined encounter order. They make it easier to access the first and last elements and to get a reversed view.

Useful methods include:
- `getFirst()` – gets the first element.
- `getLast()` – gets the last element.
- `addFirst(element)` – adds an element at the beginning, where supported.
- `addLast(element)` – adds an element at the end, where supported.
- `reversed()` – returns a reverse-ordered view.

```java
SequencedCollection<String> names = new ArrayList<>();
names.add("Amit");
names.add("Neha");
names.add("Raj");

System.out.println(names.getFirst()); // Amit
System.out.println(names.getLast());  // Raj
System.out.println(names.reversed()); // [Raj, Neha, Amit]
```

**Why use it?** It gives ordered collections a consistent API for working with their beginning, end, and reverse order.

## 4. Virtual Threads (Java 21)

Virtual threads are lightweight threads managed by the Java runtime. They make it practical to handle many concurrent, mostly blocking tasks without needing one operating-system thread for every task.

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> {
        System.out.println("Running in a virtual thread");
    });
}
```

Add this import:

```java
import java.util.concurrent.Executors;
```

**Why use it?** Virtual threads can improve scalability for applications that handle many concurrent I/O-bound tasks. They do not make CPU-intensive work execute faster.

---

## Quick Revision

| Feature | Java version | Main benefit |
|---|---:|---|
| Text Blocks | 15 | Readable multi-line strings |
| Records | Preview 14; final 16 | Less boilerplate for data classes |
| Sequenced Collections | 21 | Consistent first/last/reversed operations |
| Virtual Threads | 21 | Lightweight concurrency for blocking tasks |
