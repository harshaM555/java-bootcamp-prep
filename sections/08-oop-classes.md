# Section 08 — OOP I: Classes, Objects, Constructors, Encapsulation

## Interview Questions

### 1. What are the four pillars of OOP, in one line each?
- **Encapsulation** — bundle state with the behaviour that guards it; expose an interface, hide the representation.
- **Inheritance** — reuse and specialise an existing type's contract and implementation.
- **Polymorphism** — one reference type, many runtime behaviours (dynamic dispatch).
- **Abstraction** — model the *what* and hide the *how*, so callers depend on a contract, not a mechanism.

### 2. What is a constructor? How does it differ from a method?
A special initialiser with the class's exact name and **no return type**, invoked by `new` after memory allocation and field default-initialisation. It isn't inherited and cannot be overridden (it can be overloaded). If you write no constructor, the compiler supplies a no-arg **default constructor** — but only if you write none, which is why adding a parameterised constructor can break existing `new Foo()` calls.

### 3. What is constructor chaining? What are the rules for `this()` and `super()`?
`this(...)` calls another constructor in the same class; `super(...)` calls a superclass constructor. Either must be the **first statement**, and you can't use both in one constructor. If you write neither, the compiler inserts an implicit `super()` — which is a compile error if the superclass has no accessible no-arg constructor. Common pattern: overloads delegate up to one "canonical" constructor that does the validation.

### 4. What is the order of initialisation when you call `new Child()`?
1. Superclass constructor runs to completion (recursively, up to `Object`) — which means static and instance initialisers of the parent run first.
2. Instance field initialisers and instance initialiser blocks of the child, **in source order**.
3. The child constructor body.

Static initialisers run once, at class initialisation, before any of this. The dangerous consequence: a superclass constructor calling an overridable method sees the child's fields still at their defaults.

### 5. Difference between `this` and `super`?
`this` is the reference to the current instance — used to disambiguate a shadowed field (`this.name = name`), to pass the instance along, or to chain constructors. `super` accesses the parent's members, notably to invoke the overridden implementation (`super.toString()`) or the parent constructor. Neither exists in a static context.

### 6. What are the four access modifiers, and what does each cover?
| Modifier | Same class | Same package | Subclass (other package) | Everywhere |
|---|---|---|---|---|
| `private` | ✔ | ✘ | ✘ | ✘ |
| (default/package-private) | ✔ | ✔ | ✘ | ✘ |
| `protected` | ✔ | ✔ | ✔ | ✘ |
| `public` | ✔ | ✔ | ✔ | ✔ |

`protected` also grants package access — people forget that. Top-level classes may only be `public` or package-private.

### 7. How do you implement proper encapsulation? Are getters and setters enough?
Fields `private`, access through methods that **enforce invariants**. Mechanical getters/setters on every field are not encapsulation — they're a public field with extra steps. Real encapsulation means: no setter unless mutation is genuinely part of the contract, validation inside the mutator, defensive copies of mutable state on the way in and out, and behaviour-named methods (`deposit(amount)`, not `setBalance`).

### 8. How do you make a class immutable? List every requirement.
1. Class `final` (or all constructors private + static factory) so behaviour can't be subclassed away.
2. All fields `private final`.
3. No setters or other mutators.
4. **Defensive copy** mutable arguments in the constructor.
5. Never return an internal mutable reference — copy, or return an unmodifiable view.
6. Don't let a constructor leak `this` to another thread.

Immutable objects are automatically thread-safe and safe as map keys. `record` (Java 16+) gives you 1–3 and 6 for free but *not* 4–5.

### 9. What is a static block, and when does it run?
`static { ... }` runs once, when the class is initialised — triggered by first instantiation, first static member access, or reflection. Used for initialising complex static state or loading native libraries. Exceptions thrown from it surface as `ExceptionInInitializerError`, and a failed initialisation permanently poisons the class (`NoClassDefFoundError` on every later use).

### 10. What does `Object` give every class, and which methods should you override?
`equals`, `hashCode`, `toString`, `getClass`, `clone`, `finalize` (deprecated for removal), `wait`/`notify`/`notifyAll`. Override `equals` + `hashCode` **together** for value types, and `toString` for anything you'll ever log. Avoid `clone` (broken contract — use a copy constructor or static factory) and never rely on `finalize`.

### 11. What's the difference between the stack and the heap here?
Local variables and the reference itself live in the thread's **stack** frame; the object's fields live on the **heap**, shared across threads. That's why two threads can see the same object but never the same local variable, and why escaping a reference from a constructor is a visibility hazard.

---

## Coding Exercises

### Easy 1 — BankAccount with encapsulation
Write `BankAccount` with a private balance and an account holder name. Support `deposit`, `withdraw` (rejecting overdrafts and non-positive amounts with `IllegalArgumentException`), and a read-only `getBalance`. Balance must never be directly settable.

<details><summary>Solution</summary>

```java
public class BankAccount {
    private final String holder;
    private long balanceCents;

    public BankAccount(String holder, long openingCents) {
        if (holder == null || holder.isBlank()) {
            throw new IllegalArgumentException("holder required");
        }
        if (openingCents < 0) throw new IllegalArgumentException("negative opening balance");
        this.holder = holder;
        this.balanceCents = openingCents;
    }

    public void deposit(long cents) {
        if (cents <= 0) throw new IllegalArgumentException("deposit must be positive");
        balanceCents += cents;
    }

    public void withdraw(long cents) {
        if (cents <= 0) throw new IllegalArgumentException("withdrawal must be positive");
        if (cents > balanceCents) {
            throw new IllegalStateException("insufficient funds: balance=" + balanceCents);
        }
        balanceCents -= cents;
    }

    public long getBalanceCents() { return balanceCents; }
    public String getHolder() { return holder; }

    @Override public String toString() {
        return "BankAccount[%s, %.2f]".formatted(holder, balanceCents / 100.0);
    }
}
```
Points scored: money as `long` cents, validation in the constructor *and* mutators, no `setBalance`, `IllegalStateException` (not `IllegalArgumentException`) for the overdraft since the argument is fine and the *state* is the problem.
</details>

### Easy 2 — Static counter
Write `Widget` that assigns each instance a sequential id starting at 1 and exposes `Widget.instanceCount()`. Prove the count is shared across instances.

<details><summary>Solution</summary>

```java
public class Widget {
    private static int created = 0;
    private final int id;

    public Widget() {
        id = ++created;
    }

    public int getId() { return id; }
    public static int instanceCount() { return created; }

    public static void main(String[] args) {
        new Widget(); Widget w = new Widget();
        System.out.println(w.getId() + " of " + Widget.instanceCount());  // 2 of 2
    }
}
```
Follow-up: this is not thread-safe. Fix it with `AtomicInteger` — `id = SEQ.incrementAndGet()`.
</details>

### Medium 1 — Immutable class with defensive copies
Write an immutable `Itinerary` holding a traveller name, a `LocalDate departure`, and a `List<String> stops`. Prove that mutating the list you passed in, or the list you got back, cannot change the object.

<details><summary>Solution</summary>

```java
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Objects;

public final class Itinerary {
    private final String traveller;
    private final LocalDate departure;      // LocalDate is itself immutable
    private final List<String> stops;

    public Itinerary(String traveller, LocalDate departure, List<String> stops) {
        this.traveller = Objects.requireNonNull(traveller);
        this.departure = Objects.requireNonNull(departure);
        this.stops = List.copyOf(stops);    // defensive copy IN, also rejects nulls
    }

    public String traveller() { return traveller; }
    public LocalDate departure() { return departure; }
    public List<String> stops() { return stops; }   // already immutable, safe to hand out

    public static void main(String[] args) {
        List<String> input = new ArrayList<>(List.of("DEL", "DXB"));
        Itinerary it = new Itinerary("Asha", LocalDate.of(2026, 9, 1), input);

        input.add("LHR");                   // does not affect it
        System.out.println(it.stops());     // [DEL, DXB]

        try {
            it.stops().add("JFK");          // UnsupportedOperationException
        } catch (UnsupportedOperationException e) {
            System.out.println("stops are immutable");
        }
    }
}
```
`List.copyOf` gives a genuinely immutable copy; `Collections.unmodifiableList(stops)` would only be a *view* of the caller's list, so their `add` would still show through. That distinction is the whole exercise.
</details>

### Medium 2 — Builder pattern
Write `Pizza` with required `size` and optional `cheese`, `pepperoni`, `mushrooms`, `extraSauce`, using a fluent nested `Builder`. `Pizza` must be immutable and have no public constructor; the builder must validate that size is non-null.

```java
Pizza p = new Pizza.Builder(Size.LARGE).cheese().mushrooms().build();
```

<details><summary>Solution</summary>

```java
import java.util.Objects;

public final class Pizza {
    public enum Size { SMALL, MEDIUM, LARGE }

    private final Size size;
    private final boolean cheese, pepperoni, mushrooms, extraSauce;

    private Pizza(Builder b) {
        this.size = b.size;
        this.cheese = b.cheese;
        this.pepperoni = b.pepperoni;
        this.mushrooms = b.mushrooms;
        this.extraSauce = b.extraSauce;
    }

    public static final class Builder {
        private final Size size;
        private boolean cheese, pepperoni, mushrooms, extraSauce;

        public Builder(Size size) { this.size = Objects.requireNonNull(size, "size"); }

        public Builder cheese()     { this.cheese = true; return this; }
        public Builder pepperoni()  { this.pepperoni = true; return this; }
        public Builder mushrooms()  { this.mushrooms = true; return this; }
        public Builder extraSauce() { this.extraSauce = true; return this; }

        public Pizza build() { return new Pizza(this); }
    }

    @Override public String toString() {
        return "Pizza[%s%s%s%s%s]".formatted(size,
                cheese ? " +cheese" : "", pepperoni ? " +pepperoni" : "",
                mushrooms ? " +mushrooms" : "", extraSauce ? " +sauce" : "");
    }

    public static void main(String[] args) {
        System.out.println(new Builder(Size.LARGE).cheese().mushrooms().build());
    }
}
```
Why a builder rather than 16 constructor overloads: named arguments at the call site, no telescoping constructors, immutability preserved, and required-vs-optional expressed in the type system (required params go in the `Builder` constructor).
</details>
