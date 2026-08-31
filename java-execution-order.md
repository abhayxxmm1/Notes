# Java Execution & Initialization Order — Interview Cheat Sheet

Everything Java actually does, in order, from `.java` file to a running object —
condensed to what interviewers actually ask.

---

## 1. The Big Picture (memorize this diagram)

```
 SOURCE CODE (.java)
        │
        ▼
 ┌─────────────────┐
 │  COMPILATION     │   javac: syntax + type checking
 └─────────────────┘
        │  produces .class (bytecode)
        ▼
 ┌─────────────────┐
 │  CLASS LOADING   │   ClassLoader reads .class into JVM
 └─────────────────┘
        │
        ▼
 ┌─────────────────┐
 │  LINKING         │
 │  ├─ Verify       │   bytecode is valid/safe
 │  ├─ Prepare      │   static fields → default values (0/null/false)
 │  └─ Resolve      │   symbolic refs → real refs (can be lazy)
 └─────────────────┘
        │
        ▼
 ┌─────────────────┐
 │  INITIALIZATION  │   static fields + static blocks run,
 │  (class-level)   │   in TEXTUAL ORDER, top-down (superclass first)
 └─────────────────┘
        │
        ▼
      main()
        │
        ▼
     new Obj()
        │
        ▼
 ┌─────────────────┐
 │ OBJECT CREATION  │   see Section 3
 └─────────────────┘
        │
        ▼
  METHOD EXECUTION
```

> **Class loading + linking + static init happens ONCE per class, only when
> the class is first actively used** (JVM spec, lazy loading).

---

## 2. Class-Level Init: Static Fields & Blocks

```
class Test {
    static int a = 10;
    static { System.out.println("static block"); }
    static int b = 20;
}
```

**Rule:** static field initializers and static blocks run **in the exact
order they appear in the source**, top to bottom.

```
a = 10  →  "static block" printed  →  b = 20
```

If `Test` has a superclass, the superclass is fully initialized **first**:

```
Parent's static init
        │
        ▼
Child's static init
```

---

## 3. Object-Level Init: `new Child()`

This is the #1 thing asked in interviews. Memorize this exact sequence
(per JLS §12.5):

```
new Child()
     │
     ▼
1. Memory allocated for the WHOLE object (Parent + Child fields together)
     │
     ▼
2. ALL fields set to default values (0, false, null) — Parent's AND Child's
     │
     ▼
3. Constructor invoked
     │
     ├─ 3a. super(...) runs FIRST (implicit or explicit — always first line)
     │        │
     │        ▼
     │      Parent's instance field initializers + instance blocks
     │      (in textual order)
     │        │
     │        ▼
     │      Rest of Parent constructor body
     │
     ▼
     3b. Child's instance field initializers + instance blocks
         (in textual order)
     │
     ▼
     3c. Rest of Child constructor body
```

### Example

```java
class Parent {
    int x = 10;
    { System.out.println("Parent instance block"); }
    Parent() { System.out.println("Parent constructor"); }
}

class Child extends Parent {
    int y = 20;
    { System.out.println("Child instance block"); }
    Child() { System.out.println("Child constructor"); }
}

new Child();
```

**Output:**
```
Parent instance block
Parent constructor
Child instance block
Child constructor
```

### Default values (before explicit initializers run)

| Type      | Default    |
|-----------|-----------|
| int/short/byte/long | 0 |
| float/double | 0.0 |
| char      | `'\u0000'` |
| boolean   | false     |
| reference (Object, String, ...) | null |

---

## 4. `super()` Is Always First

```java
Child() {
    // Java silently inserts this if you don't:
    super();
    System.out.println("Child");
}
```

```
Child constructor called
        │
        ▼
   super() (implicit or explicit — MUST be first statement)
        │
        ▼
   Parent constructor runs completely
        │
        ▼
   control returns to Child
        │
        ▼
   Child instance init → rest of Child constructor
```

* You can call `super(args)` or `this(args)` explicitly — but only **one**,
  and it must be the **first statement** in the constructor.
* If you write neither, the compiler inserts a no-arg `super()` — and it
  **fails to compile** if the parent has no no-arg constructor.

---

## 5. `this` vs `super`

```
this  → refers to the CURRENT object
super → refers to the PARENT part of the current object
```

```java
class Parent { int x = 10; }

class Child extends Parent {
    int x = 20;
    void show() {
        System.out.println(this.x);   // 20 — Child's x
        System.out.println(super.x);  // 10 — Parent's x
    }
}
```

Field access (`this.x` / `super.x`) is resolved at **compile time** based on
declared type — fields do **not** override, they **hide**. This is different
from method overriding (below), which is a very common interview trap.

---

## 6. Static vs Instance Members

```
              CLASS
                │
        ┌───────┴────────┐
        ▼                ▼
    STATIC            INSTANCE
  (one copy per      (one copy PER
   class, in the      OBJECT, in the
   Method Area)        heap)
        │                │
  static fields      instance fields
  static blocks      instance blocks
  static methods     constructors
                      instance methods
```

* Static members belong to the **class** — shared, loaded once.
* Instance members belong to the **object** — a fresh copy per `new`.

---

## 7. ⚠️ The Classic Interview Trap: Overriding in Constructors

If a **superclass constructor calls an overridable instance method**, Java
uses **dynamic dispatch** — it calls the **subclass's override**, even
though the subclass's own fields **haven't been initialized yet**.

```java
class Parent {
    Parent() {
        init();          // calls Child's override!
    }
    void init() { System.out.println("Parent init"); }
}

class Child extends Parent {
    int value = 42;
    void init() { System.out.println("Child init, value=" + value); }
}

new Child();
```

**Output:**
```
Child init, value=0     ← NOT 42! Child's field init hasn't run yet.
```

**Takeaway:** never call overridable methods from a constructor — the object
is only "half-built" at that point.

---

## 8. Compile-Time vs Runtime Errors

```
COMPILE-TIME              RUNTIME
───────────                ───────
int x = "hi";      →   int a=10, b=0;
❌ type mismatch        System.out.println(a/b);
(caught by javac,       ❌ ArithmeticException
before .class exists)   (caught by JVM, while running)
```

---

## 9. One-Line Rules (rapid recall)

- **Compilation** = source → bytecode (javac)
- **Class loading** = `.class` → JVM memory
- **Linking** = verify → prepare (defaults) → resolve
- **Static init** = fields + blocks, in textual order, **superclass first**
- **Static init runs once per class**, lazily, before first active use
- **Object creation** = defaults → `super()` chain → parent instance init →
  parent constructor body → child instance init → child constructor body
- **`super()` is always the first statement** of a constructor
- Fields are **hidden**, not overridden — resolved by declared type
- Methods **are** overridden — resolved by actual object type (dynamic
  dispatch), even mid-construction
- Never call overridable methods from a constructor

---

## 10. Quick Revision Diagram (whole thing, one shot)

```
.java → COMPILE → .class → LOAD → LINK(verify/prepare/resolve)
   → STATIC INIT (fields+blocks, super→sub, textual order) → main()
      → new Obj() → defaults → super() chain → parent init → parent ctor
         → child init → child ctor → object ready → method calls
            (this = self, super = parent part)
```
