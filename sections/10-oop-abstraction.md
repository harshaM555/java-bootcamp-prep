# Section 10 — OOP III: Abstraction, Interfaces & Inner Classes

## Interview Questions

### 1. Abstract class vs interface — the full comparison, and how do you choose?
| | Abstract class | Interface |
|---|---|---|
| State | Instance fields allowed | Only `public static final` constants |
| Constructors | Yes | No |
| Multiple inheritance | No (one superclass) | Yes (many interfaces) |
| Method bodies | Any | `default`, `static`, `private` (Java 9+) |
| Access modifiers | Any | Members are implicitly `public` (`private` allowed for helpers, Java 9+) |
| Purpose | Share partial implementation + state | Define a contract / capability |

**Choose an interface** by default — it keeps the door open for multiple inheritance and doesn't spend the single-superclass slot. **Choose an abstract class** when subclasses genuinely share fields or constructor logic, or you need non-public members. A common pattern is both: a public interface plus a package-private `AbstractXxx` skeletal implementation (see `AbstractList`).

### 2. Can an abstract class have a constructor? Can it have no abstract methods?
Yes to both. The constructor runs via `super()` when a concrete subclass is instantiated — abstraction prevents `new`, not initialisation. An abstract class with zero abstract methods is legal and is exactly how you say "this class is a partial implementation, never instantiate it directly."

### 3. What are `default` methods, and why were they added?
Interface methods with a body (Java 8). They allowed the JDK to add `forEach`, `stream`, `removeIf` etc. to `Collection` **without breaking every existing implementation** — backwards-compatible interface evolution. Rules: a class inheriting conflicting defaults from two interfaces must override; a class implementation always beats an interface default; the more specific interface wins over the less specific. Disambiguate with `InterfaceName.super.method()`.

### 4. What is a functional interface? What does `@FunctionalInterface` do?
An interface with exactly **one abstract method** (SAM), so it can be the target of a lambda or method reference. `default`, `static`, and public `Object` methods (like `equals`) don't count against the one. The annotation is optional but makes the compiler enforce the constraint — add it to any interface you intend to be lambda-friendly.

### 5. What is a marker interface? Is it still good practice?
An interface with no members, used purely as a type tag: `Serializable`, `Cloneable`, `RandomAccess`. Advantage over an annotation: it's a *type*, so the compiler can check it and APIs can require it in a signature. Disadvantage: you can't add one to a class you don't control. Modern code usually prefers annotations, except when you need the compile-time type check.

### 6. What are the four kinds of nested class, and when do you use each?
- **Static nested class** — no reference to the outer instance. Default choice; use for a helper closely tied to the outer class (`Map.Entry`, a `Builder`).
- **Inner (non-static) class** — holds an implicit reference to the enclosing instance, so it can read its fields. Needed for iterators over the outer object's state. The hidden reference is also a memory-leak source.
- **Local class** — declared inside a method body; scoped to that block. Rare.
- **Anonymous class** — a one-off implementation declared and instantiated at once. Largely replaced by lambdas, except when you need state, multiple methods, or a named type.

Default advice: make a nested class `static` unless it actually needs the outer instance.

### 7. How does an anonymous class differ from a lambda?
| | Anonymous class | Lambda |
|---|---|---|
| Type | New class, own `.class` file (`Outer$1`) | No new class; `invokedynamic` + `LambdaMetafactory` |
| `this` | Refers to the anonymous instance | Refers to the **enclosing** instance |
| Can implement | Any interface or class, any number of methods | Only a functional interface |
| State | Can declare fields | Cannot |
| Capture | Effectively-final locals | Effectively-final locals |

### 8. What is an `enum` really, and what can it do?
A final class extending `java.lang.Enum` with a fixed set of instances, created at class initialisation. Enums can have fields, constructors, methods, implement interfaces, and even override a method **per constant** (constant-specific bodies). They're the correct singleton implementation (serialization- and reflection-safe), work in `switch`, and give you `EnumSet`/`EnumMap` — bitmask-fast, type-safe collections.

```java
enum Operation {
    PLUS("+") { public int apply(int a, int b) { return a + b; } },
    TIMES("*") { public int apply(int a, int b) { return a * b; } };
    private final String symbol;
    Operation(String symbol) { this.symbol = symbol; }
    public abstract int apply(int a, int b);
}
```

### 9. What is a sealed interface/class? (Java 17+)
A type that explicitly lists its permitted subtypes: `sealed interface Shape permits Circle, Square`. It gives you a closed hierarchy the compiler understands, so a `switch` over it can be checked for **exhaustiveness** without a `default`. This is how Java models algebraic data types — sealed interfaces + records + pattern matching.

### 10. What is the difference between abstraction and encapsulation?
Abstraction is about the **interface**: choosing what to expose so callers reason at the right level (`list.sort()` not "run TimSort with these pivots"). Encapsulation is about the **implementation**: hiding internal state so it can't be corrupted or depended upon. Abstraction is a design activity; encapsulation is an enforcement mechanism.

---

## Coding Exercises

### Easy 1 — Interface with default method
Define `interface Vehicle` with abstract `wheels()` and a `default describe()` returning e.g. `Car has 4 wheels`. Implement `Car`, `Motorcycle`, and one class that overrides `describe()`.

<details><summary>Solution</summary>

```java
interface Vehicle {
    int wheels();
    default String describe() {
        return getClass().getSimpleName() + " has " + wheels() + " wheels";
    }
}

class Car implements Vehicle {
    @Override public int wheels() { return 4; }
}

class Motorcycle implements Vehicle {
    @Override public int wheels() { return 2; }
}

class Unicycle implements Vehicle {
    @Override public int wheels() { return 1; }
    @Override public String describe() { return "Unicycle has exactly one wheel"; }
}

public class Vehicles {
    public static void main(String[] args) {
        for (Vehicle v : new Vehicle[]{new Car(), new Motorcycle(), new Unicycle()}) {
            System.out.println(v.describe());
        }
    }
}
```
Note the default method calling the abstract one — that's the template-method pattern inside an interface.
</details>

### Easy 2 — Enum with behaviour
Write `enum Planet` with mass and radius, a `surfaceGravity()` method, and `surfaceWeight(double mass)`. Print the weight of a 75 kg person on every planet.

<details><summary>Solution</summary>

```java
public enum Planet {
    MERCURY(3.303e+23, 2.4397e6),
    EARTH  (5.976e+24, 6.37814e6),
    JUPITER(1.9e+27,   7.1492e7);

    private static final double G = 6.67300E-11;
    private final double mass, radius;

    Planet(double mass, double radius) {
        this.mass = mass;
        this.radius = radius;
    }

    public double surfaceGravity() { return G * mass / (radius * radius); }
    public double surfaceWeight(double otherMass) { return otherMass * surfaceGravity(); }

    public static void main(String[] args) {
        double earthWeight = 75;
        double m = earthWeight / EARTH.surfaceGravity();
        for (Planet p : values()) {
            System.out.printf("%-8s %6.1f N%n", p, p.surfaceWeight(m));
        }
    }
}
```
`values()`, the private constructor, and per-constant data are the three things being tested.
</details>

### Medium 1 — Abstract template method
Write an abstract `ReportGenerator` with a `final generate()` that calls `header()`, `body()`, `footer()` in order. `header()`/`footer()` have sensible defaults; `body()` is abstract. Implement `SalesReport` and `InventoryReport`. Explain why `generate()` is `final`.

<details><summary>Solution</summary>

```java
abstract class ReportGenerator {
    // final: subclasses customise the STEPS, not the ALGORITHM
    public final String generate() {
        return header() + "\n" + body() + "\n" + footer();
    }

    protected String header() { return "=== " + title() + " ==="; }
    protected String footer() { return "--- end of report ---"; }
    protected abstract String title();
    protected abstract String body();
}

class SalesReport extends ReportGenerator {
    @Override protected String title() { return "Sales"; }
    @Override protected String body() { return "Q3 revenue: 1,240,000"; }
}

class InventoryReport extends ReportGenerator {
    @Override protected String title() { return "Inventory"; }
    @Override protected String body() { return "SKUs below reorder point: 12"; }
    @Override protected String footer() { return "--- generated nightly ---"; }
}

public class Reports {
    public static void main(String[] args) {
        System.out.println(new SalesReport().generate());
        System.out.println(new InventoryReport().generate());
    }
}
```
`generate()` is `final` because the *order and presence* of the sections is the invariant the base class guarantees. Leaving it open would let a subclass silently skip the header — the fragile base class problem in miniature.
</details>

### Medium 2 — Sealed interface + pattern matching
Model a JSON value as a sealed interface with `JsonString`, `JsonNumber`, `JsonBool`, `JsonNull`, `JsonArray`, `JsonObject`. Write `render(JsonValue)` that serialises it using an exhaustive `switch` with **no `default` branch**.

```
render(new JsonObject(Map.of("a", new JsonNumber(1))))  ->  {"a":1}
```

<details><summary>Solution</summary>

```java
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

sealed interface JsonValue
        permits JsonString, JsonNumber, JsonBool, JsonNull, JsonArray, JsonObject {}

record JsonString(String value) implements JsonValue {}
record JsonNumber(double value) implements JsonValue {}
record JsonBool(boolean value) implements JsonValue {}
record JsonNull() implements JsonValue {}
record JsonArray(List<JsonValue> items) implements JsonValue {}
record JsonObject(Map<String, JsonValue> fields) implements JsonValue {}

public class Json {
    static String render(JsonValue v) {
        return switch (v) {                       // exhaustive: no default needed
            case JsonString s -> "\"" + s.value().replace("\"", "\\\"") + "\"";
            case JsonNumber n -> n.value() == Math.rint(n.value())
                    ? String.valueOf((long) n.value())
                    : String.valueOf(n.value());
            case JsonBool b   -> String.valueOf(b.value());
            case JsonNull ignored -> "null";
            case JsonArray a  -> a.items().stream()
                    .map(Json::render)
                    .collect(Collectors.joining(",", "[", "]"));
            case JsonObject o -> o.fields().entrySet().stream()
                    .map(e -> "\"" + e.getKey() + "\":" + render(e.getValue()))
                    .collect(Collectors.joining(",", "{", "}"));
        };
    }

    public static void main(String[] args) {
        JsonValue doc = new JsonObject(Map.of("name", new JsonString("Asha")));
        System.out.println(render(doc));
        System.out.println(render(new JsonArray(List.of(
                new JsonNumber(1), new JsonBool(true), new JsonNull()))));
    }
}
```
The payoff to state out loud: add a seventh permitted type and this `switch` **stops compiling** until you handle it. A `default` branch or an `if/instanceof` chain would have compiled silently and failed at runtime. Requires Java 21 (or 17+ with preview flags).
</details>
