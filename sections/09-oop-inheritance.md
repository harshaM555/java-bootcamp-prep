# Section 09 — OOP II: Inheritance & Polymorphism

## Interview Questions

### 1. Overriding vs overloading — the full comparison.
| | Overloading | Overriding |
|---|---|---|
| Signature | Must differ | Must be identical |
| Binding | Compile time (static) | Runtime (dynamic) |
| Return type | Free | Same or covariant |
| Access | Free | Cannot be *more* restrictive |
| Exceptions | Free | No new/broader **checked** exceptions |
| Scope | Same class or subclass | Subclass only |
| `static`/`private`/`final` methods | Can be overloaded | Cannot be overridden |

### 2. What does `@Override` actually do?
Nothing at runtime — it's a compile-time assertion that the method really does override a supertype method. It catches typos and signature drift (`equals(MyType)` instead of `equals(Object)`), which would otherwise silently become an *overload* that never gets called. Always write it.

### 3. Explain dynamic method dispatch with an example.
The method invoked depends on the **runtime type** of the object, not the compile-time type of the reference:
```java
Animal a = new Dog();
a.speak();       // Dog.speak() — runtime type wins
```
The JVM resolves it through the object's class's virtual method table (`invokevirtual`). Fields are **not** polymorphic — they're resolved by the compile-time type, so `a.name` would give `Animal`'s field even if `Dog` shadows it. That asymmetry is a favourite trick question.

### 4. Why doesn't Java support multiple class inheritance?
The diamond problem: if `C extends A, B` and both define `m()`, which is inherited? Java avoids the ambiguity for state and implementation by allowing a single superclass, while permitting multiple **interfaces** (contracts). Default methods (Java 8) reintroduced a limited diamond, resolved by explicit rules — a class must override when two interfaces provide conflicting defaults, and can select one with `Interface.super.m()`.

### 5. What is the `super` keyword used for in overriding?
To invoke the parent's implementation from the override — the standard way to *extend* rather than *replace* behaviour:
```java
@Override public String toString() { return super.toString() + " [extended]"; }
```
`super.m()` uses `invokespecial`, so it's non-virtual — it definitively calls the parent version. You cannot skip levels (`super.super` doesn't exist).

### 6. What does `final` mean on a class, method and field?
- **Class** — cannot be extended (`String`, `Integer`). Enables inlining and guarantees behavioural contracts.
- **Method** — cannot be overridden. Use it to protect an invariant that subclasses could otherwise break.
- **Field** — assign once. `static final` with a compile-time constant initialiser is inlined by the compiler (which is why changing a constant in a library requires recompiling the callers).

### 7. Why is calling an overridable method from a constructor dangerous?
Because the subclass constructor hasn't run yet, so the override sees uninitialised fields:
```java
class Base { Base() { init(); } void init() {} }
class Child extends Base {
    private String name = "asha";
    @Override void init() { System.out.println(name.length()); }  // NPE — name is still null
}
```
Rule: constructors should call only `private`, `static` or `final` methods.

### 8. What is upcasting and downcasting? How do you downcast safely?
Upcasting (`Animal a = new Dog()`) is implicit and always safe. Downcasting (`Dog d = (Dog) a`) is checked at runtime and throws `ClassCastException` if wrong. Guard it with pattern matching:
```java
if (a instanceof Dog d) d.fetch();
```
Frequent downcasting is usually a design smell — it means the abstraction is missing a method, or you want a sealed hierarchy + switch pattern instead.

### 9. Composition vs inheritance — when is inheritance the wrong tool?
Inheritance is a compile-time, all-or-nothing "is-a" commitment that exposes you to the superclass's implementation changes (the fragile base class problem — see `HashSet` + a counting subclass double-counting via `addAll`). Prefer **composition + delegation** when: the relationship is "has-a" or "uses-a", you only want part of the parent's API, the parent isn't designed for extension (no documented self-use), or you need to vary behaviour at runtime. "Favour composition over inheritance" — *Effective Java*, Item 18.

### 10. What is the Liskov Substitution Principle in practical terms?
A subclass must be usable anywhere the parent is, without the caller noticing. Practically: don't strengthen preconditions, don't weaken postconditions, don't throw new checked exceptions, don't degrade performance guarantees by an order of magnitude. The classic violation is `Square extends Rectangle` — `setWidth` can no longer honour "height is unchanged". Fix by making both immutable, or by not relating them by inheritance.

### 11. Can you override a `static` method? What about `private`?
No to both. A same-signature static in a subclass **hides** the parent's; which one runs is decided by the compile-time type, so `Parent.p = child; p.staticM()` calls `Parent`'s. A `private` method isn't visible to the subclass at all, so a same-named method there is simply a new, unrelated method.

---

## Coding Exercises

### Easy 1 — Shape hierarchy
Define `Shape` with `area()` and `name()`. Implement `Circle`, `Rectangle`, `Triangle` (Heron's formula). Put them in a `Shape[]`, print each name and area, and print the total area.

<details><summary>Solution</summary>

```java
abstract class Shape {
    abstract double area();
    String name() { return getClass().getSimpleName(); }
}

class Circle extends Shape {
    private final double r;
    Circle(double r) { this.r = r; }
    @Override double area() { return Math.PI * r * r; }
}

class Rectangle extends Shape {
    private final double w, h;
    Rectangle(double w, double h) { this.w = w; this.h = h; }
    @Override double area() { return w * h; }
}

class Triangle extends Shape {
    private final double a, b, c;
    Triangle(double a, double b, double c) { this.a = a; this.b = b; this.c = c; }
    @Override double area() {
        double s = (a + b + c) / 2;
        return Math.sqrt(s * (s - a) * (s - b) * (s - c));
    }
}

public class Shapes {
    public static void main(String[] args) {
        Shape[] shapes = {new Circle(1), new Rectangle(2, 3), new Triangle(3, 4, 5)};
        double total = 0;
        for (Shape s : shapes) {                       // polymorphic dispatch
            System.out.printf("%-10s %.2f%n", s.name(), s.area());
            total += s.area();
        }
        System.out.printf("total     %.2f%n", total);
    }
}
```
</details>

### Easy 2 — Override vs overload demonstrator
Write `Parent` with `greet()` and `greet(String)`, and `Child` overriding `greet()` and adding `greet(int)`. Assign `Parent p = new Child()` and show which methods are callable and which implementation runs. Also add a shadowed field and show it is *not* polymorphic.

<details><summary>Solution</summary>

```java
class Parent {
    String label = "parent-field";
    void greet() { System.out.println("Parent.greet()"); }
    void greet(String who) { System.out.println("Parent.greet(String)"); }
}

class Child extends Parent {
    String label = "child-field";
    @Override void greet() { System.out.println("Child.greet()"); }
    void greet(int n) { System.out.println("Child.greet(int)"); }
}

public class Dispatch {
    public static void main(String[] args) {
        Parent p = new Child();
        p.greet();          // Child.greet()  — methods ARE polymorphic
        p.greet("x");       // Parent.greet(String)
        // p.greet(1);      // compile error — not in Parent's contract
        System.out.println(p.label);              // parent-field  — fields are NOT polymorphic
        System.out.println(((Child) p).label);    // child-field
    }
}
```
</details>

### Medium 1 — Employee payroll with polymorphism
Model `Employee` (abstract, with name and `monthlyPay()`), plus `SalariedEmployee`, `HourlyEmployee` (rate × hours, 1.5× over 160 h) and `CommissionEmployee` (base + % of sales). Compute total payroll and print employees sorted by pay descending.

<details><summary>Solution</summary>

```java
import java.util.Comparator;
import java.util.List;

abstract class Employee {
    private final String name;
    protected Employee(String name) { this.name = name; }
    public String name() { return name; }
    public abstract double monthlyPay();
}

class SalariedEmployee extends Employee {
    private final double annual;
    SalariedEmployee(String n, double annual) { super(n); this.annual = annual; }
    @Override public double monthlyPay() { return annual / 12; }
}

class HourlyEmployee extends Employee {
    private final double rate; private final double hours;
    HourlyEmployee(String n, double rate, double hours) { super(n); this.rate = rate; this.hours = hours; }
    @Override public double monthlyPay() {
        double regular = Math.min(hours, 160);
        double overtime = Math.max(0, hours - 160);
        return regular * rate + overtime * rate * 1.5;
    }
}

class CommissionEmployee extends Employee {
    private final double base, sales, pct;
    CommissionEmployee(String n, double base, double sales, double pct) {
        super(n); this.base = base; this.sales = sales; this.pct = pct;
    }
    @Override public double monthlyPay() { return base + sales * pct; }
}

public class Payroll {
    public static void main(String[] args) {
        List<Employee> staff = List.of(
                new SalariedEmployee("Asha", 120_000),
                new HourlyEmployee("Ravi", 40, 175),
                new CommissionEmployee("Mei", 3_000, 50_000, 0.05));

        staff.stream()
             .sorted(Comparator.comparingDouble(Employee::monthlyPay).reversed())
             .forEach(e -> System.out.printf("%-6s %,10.2f%n", e.name(), e.monthlyPay()));

        double total = staff.stream().mapToDouble(Employee::monthlyPay).sum();
        System.out.printf("%-6s %,10.2f%n", "TOTAL", total);
    }
}
```
The design point: adding a fourth employee type requires no change to `Payroll` — that's the Open/Closed Principle paying off, and it's the answer to "why not a `switch` on employee type?"
</details>

### Medium 2 — Fix the LSP violation
The code below is broken. Explain why, then fix it without breaking either caller.

```java
class Rectangle {
    protected int w, h;
    void setWidth(int w) { this.w = w; }
    void setHeight(int h) { this.h = h; }
    int area() { return w * h; }
}
class Square extends Rectangle {
    @Override void setWidth(int w) { this.w = w; this.h = w; }
    @Override void setHeight(int h) { this.w = h; this.h = h; }
}
// caller
void grow(Rectangle r) { r.setWidth(5); r.setHeight(4); assert r.area() == 20; }
```

<details><summary>Solution</summary>

**Why it's broken:** `grow` relies on a postcondition of `Rectangle` — setting width doesn't change height. `Square` weakens it, so `area()` is 16, not 20. The subclass isn't substitutable, so the assertion fails for an object the caller believes is a `Rectangle`.

**Fix — make the shapes immutable and drop the inheritance relationship:**

```java
interface Shape { int area(); }

record Rectangle(int width, int height) implements Shape {
    Rectangle {
        if (width <= 0 || height <= 0) throw new IllegalArgumentException("positive sides only");
    }
    @Override public int area() { return width * height; }
    Rectangle withWidth(int w) { return new Rectangle(w, height); }
    Rectangle withHeight(int h) { return new Rectangle(width, h); }
}

record Square(int side) implements Shape {
    @Override public int area() { return side * side; }
    Rectangle asRectangle() { return new Rectangle(side, side); }
}

// caller, now honest about what it needs
static int grow(Rectangle r) { return r.withWidth(5).withHeight(4).area(); }   // 20, always
```

With no mutators there is no postcondition to violate, and `Square` no longer pretends to be a `Rectangle` — it can *convert* to one. That's the general remedy: when a subtype can't honour a mutator's contract, remove the mutator or remove the subtyping.
</details>
