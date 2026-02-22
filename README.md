# Java Garbage Collection
### Automatic Memory Management — A Deep Dive

---

## 1. What Is Garbage Collection?

Garbage Collection (GC) is Java's automatic memory management system. It tracks all objects created on the heap during a program's execution and reclaims the memory occupied by objects that are no longer reachable — objects that no program code can access anymore.

This means you, as a Java developer, never need to manually release memory. Java handles it for you behind the scenes.

> ⚡ **Core Principle:** An object becomes eligible for garbage collection the moment no live reference points to it. Java's GC periodically finds these orphaned objects and frees their heap memory automatically.

---

## 2. Understanding GC Through the Car Example
<img width="953" height="728" alt="Screenshot 2026-02-22 055312" src="https://github.com/user-attachments/assets/9d2ddc15-da19-423c-8385-f5c165694f25" />


Consider the following two-class setup — the recommended Java practice of separating class definition from the entry point:

```java
// Car.java — class definition
public class Car {
    static int totalCars = 0;   // static field → lives in Metaspace
    String color;               // instance field → lives on Heap

    public Car(String color) {
        this.color = color;
        totalCars++;
    }
}

// Main.java — entry point
public class Main {
    public static void main(String[] args) {
        Car car1 = new Car("Red");   // reference on Stack, object on Heap
        Car car2 = new Car("Blue");  // reference on Stack, object on Heap
    }   // <-- main() exits here
}
```

### 2.1 What Happens Step by Step
<img width="1078" height="666" alt="Screenshot 2026-02-22 055327" src="https://github.com/user-attachments/assets/0fac36a3-7b27-406e-9008-aa64802f6063" />


**Step 1 — Objects Are Created on the Heap**
When `new Car("Red")` and `new Car("Blue")` are called, two `Car` objects are allocated on the **heap**. Each object contains its own `color` field.

**Step 2 — References Live on the Stack**
The variables `car1` and `car2` are not the objects themselves — they are **references (pointers)** stored on the **stack**. They hold memory addresses pointing to the objects on the heap.

**Step 3 — main() Exits**
When the `main()` method finishes, its entire **stack frame is destroyed**. This includes `car1` and `car2`. The references are gone.

**Step 4 — Objects Become Unreachable**
With both references destroyed, there is no longer any way for the program to access the two Car objects sitting on the heap. They are now orphaned — unreachable from any live part of the program.

**Step 5 — Garbage Collector Reclaims Memory**
Java's garbage collector identifies these unreachable objects during its next collection cycle and frees the heap memory they occupied. You do nothing — it is fully automatic.

```
STACK                         HEAP
─────                         ────
main() frame exits...
  car1  ──────────────X──▶  Car { color: "Red"  }  ← unreachable → GC eligible
  car2  ──────────────X──▶  Car { color: "Blue" }  ← unreachable → GC eligible

                             Metaspace
                             ─────────
                             Car.totalCars = 2  ← static, stays until class unloads
```

---

## 3. Java vs C / C++ — Manual vs Automatic Memory

The most significant distinction between Java and languages like C or C++ is how memory is freed. In C and C++, the developer is fully responsible for allocating and releasing memory. Forgetting to call `free()` or `delete` results in a **memory leak** — memory that is never returned to the system and builds up over time.

```c
// C — manual memory management
Car* car1 = (Car*)malloc(sizeof(Car));   // allocate on heap
car1->color = "Red";
// ... use car1 ...
free(car1);   // YOU must free it — or it leaks forever

// Java — automatic memory management
Car car1 = new Car("Red");   // allocate on heap
// ... use car1 ...
// No free() needed — GC handles it automatically
```

| Feature | Java (GC) | C / C++ (Manual) |
|---|---|---|
| Memory freeing | Automatic | Manual (`free()` / `delete`) |
| Risk of memory leak | Low | High |
| Risk of dangling pointer | None | High |
| Performance control | Limited | Full |
| Developer burden | Low | High |
| GC pause times | Yes (brief) | None |

---

## 4. How the Garbage Collector Works Internally

Java's GC uses a **generational collection strategy**, based on the observation that most objects die young — they are created, used briefly, and quickly become unreachable.

### 4.1 Heap Generations

- **Young Generation** — where all new objects are first allocated. GC here is fast and frequent (Minor GC).
- **Old Generation (Tenured)** — objects that survive multiple Minor GCs are promoted here. Collected less often (Major GC).
- **Metaspace** — stores class metadata and static fields. Not part of the object heap.

### 4.2 Mark and Sweep

The fundamental GC algorithm works in two phases:

- **Mark:** Starting from GC roots (stack references, static fields), the GC traverses all reachable objects and marks them as live.
- **Sweep:** Any object not marked as live is considered unreachable and its memory is reclaimed.

> ⚠️ **GC Pause Times:** Garbage collection pauses program execution briefly while it runs — this is called a "stop-the-world" pause. Modern GC algorithms like G1GC and ZGC are designed to minimize these pauses to milliseconds, making them imperceptible in most applications.

---

## 5. How to Make an Object Eligible for GC

### 5.1 Reference Goes Out of Scope

```java
void method() {
    Car car = new Car("Red");
}   // car goes out of scope → Car object is GC eligible
```

### 5.2 Reference Set to null

```java
Car car1 = new Car("Red");
car1 = null;   // explicitly remove the reference → GC eligible
```

### 5.3 Reference Re-assigned

```java
Car car1 = new Car("Red");
car1 = new Car("Blue");   // original "Red" object loses its reference → GC eligible
```

---

## 6. Key Takeaways

> ✅ **Summary:** Java's garbage collector automatically frees heap memory when objects become unreachable. References live on the stack — when they are destroyed (method exits, set to `null`, or re-assigned), the objects they pointed to on the heap become eligible for collection. You never call `free()` in Java. This eliminates entire categories of bugs common in C and C++, at the cost of occasional, brief GC pause times.

---

*Java Memory Model Series • Garbage Collection*
