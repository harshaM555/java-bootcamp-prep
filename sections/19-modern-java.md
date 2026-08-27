# Section 19 — Modern Java (8 → 21) & Tooling

## Interview Questions

### 1. What is a `record`, and what does it generate?
An immutable data carrier (Java 16+). `record Point(int x, int y) {}` generates: a canonical constructor, private final fields, accessors named `x()`/`y()` (no `get` prefix), and `equals`/`hashCode`/`toString` derived from all components. Records are implicitly `final`, cannot extend a class, and cannot declare instance fields beyond the components.

You can add a **compact constructor** for validation, extra constructors, static factories, and instance methods:
```java
record Range(int lo, int hi) {
    Range {                                       // compact constructor
        if (lo > hi) throw new IllegalArgumentException("lo > hi");
    }
    int length() { return hi - lo; }
}
```
What a record does *not* give you: defensive copies. A `record Team(List<Player> players)` is still mutable through that list — use `List.copyOf` in the compact constructor.

### 2. Record vs class vs Lombok `@Data`?
Records are language-level, so they're understood by the compiler, pattern matching, and serialization frameworks with no annotation processor. `@Data` generates mutable setters and a mutable `equals`, which is usually the wrong default. Use a record for value objects; a class when you need mutability, inheritance, or hidden state. Records also make deconstruction patterns possible, which Lombok can't.

### 3. What can `switch` do in Java 21 that it couldn't in Java 8?
- **Arrow form** — no fall-through: `case A -> ...`
- **Expression form** — returns a value, with `yield` for blocks
- **Multiple labels** — `case SAT, SUN ->`
- **Type patterns** — `case Integer i ->`
- **Record deconstruction patterns** — `case Point(int x, int y) ->`
- **Guards** — `case Integer i when i > 100 ->`
- **`case null`** — previously `switch` always threw NPE on null
- **Exhaustiveness checking** over sealed types

```java
String describe(Object o) {
    return switch (o) {
        case null -> "nothing";
        case Integer i when i < 0 -> "negative " + i;
        case Integer i -> "int " + i;
        case String s -> "string of length " + s.length();
        case Point(int x, int y) -> "point at " + x + "," + y;
        default -> "unknown";
    };
}
```

### 4. What are sealed types for?
`sealed interface Shape permits Circle, Square, Triangle` closes the hierarchy so the compiler knows every possibility. Combined with records and pattern matching, that gives Java algebraic data types: exhaustive `switch` with no `default`, and a **compile error** when you add a new subtype without handling it. Permitted subtypes must be in the same module (or same package for the unnamed module) and must each be `final`, `sealed`, or explicitly `non-sealed`.

### 5. What are text blocks, and what are the whitespace rules?
Multi-line string literals delimited by `"""`. The compiler strips **incidental** leading whitespace — determined by the least-indented non-blank line *and* the closing delimiter's position, so where you put the closing `"""` controls the indentation. Trailing whitespace is stripped; use `\s` to keep a trailing space, and `\` at line end to join lines without a newline.

### 6. What did `var` change, and what's the style guidance?
Local variable type inference (Java 10). The variable is still statically typed. Use it when the initialiser makes the type obvious (`var users = new ArrayList<User>()`, `var entry : map.entrySet()`); avoid it when it removes information (`var result = svc.process()`) or with diamond/generic-less initialisers where inference is surprising (`var list = new ArrayList<>()` infers `ArrayList<Object>`).

### 7. What are the notable API additions between 8 and 21?
`Optional`/Streams/`java.time` (8) · `List.of`, `Stream.iterate` with predicate, modules (9) · `var`, `Collectors.toUnmodifiableList` (10) · `String.strip/lines/repeat/isBlank`, `HttpClient`, `Files.readString` (11) · `Collectors.teeing`, `String.formatted` (12–15) · `Stream.toList`, records (16) · sealed classes (17) · UTF-8 by default, simple web server (18) · virtual threads, structured concurrency, sequenced collections, pattern matching for switch (21).

**Sequenced collections** (21) are worth knowing: `SequencedCollection` adds `getFirst`/`getLast`/`addFirst`/`reversed` uniformly across `List`, `Deque`, `LinkedHashSet`, `SortedSet`.

### 8. What is `java.time`, and why did it replace `Date`/`Calendar`?
`Date` is mutable, has a misleading `toString` that applies the default timezone, months are 0-based in `Calendar`, and `SimpleDateFormat` isn't thread-safe. `java.time` (JSR-310) is immutable, thread-safe, and explicit about what each type means:
`LocalDate` (no time, no zone) · `LocalDateTime` (no zone — **not** a moment in time) · `Instant` (a point on the UTC timeline) · `ZonedDateTime` (moment + zone rules) · `OffsetDateTime` (moment + fixed offset) · `Duration` (time-based) vs `Period` (date-based, calendar-aware).

Rule: store `Instant` (or UTC), convert to a zone only for display. `Duration.ofDays(1)` is exactly 24 h; `Period.ofDays(1)` respects DST — that distinction is a classic bug.

### 9. Maven vs Gradle — what's the practical difference?
Maven: declarative XML, rigid lifecycle, highly predictable, huge plugin ecosystem — great for standard projects and CI reproducibility. Gradle: Kotlin/Groovy DSL, imperative and flexible, incremental builds and a build cache — faster on large multi-module projects, at the cost of build scripts that can become programs. Either way, know: dependency scopes (`compile`/`provided`/`test`/`runtime`), transitive dependency resolution, and how to diagnose a version conflict (`mvn dependency:tree`, `gradle dependencies`).

### 10. How do you write a good unit test in Java?
JUnit 5 + AssertJ + Mockito. Structure each test **Arrange–Act–Assert**, one behaviour per test, named after the behaviour (`withdraw_throwsWhenBalanceInsufficient`). Use `@ParameterizedTest` for table-driven cases, `assertThrows` for exceptions, `@Nested` for grouping. Mock **collaborators you own**, not value objects or the JDK. Avoid testing private methods (test through the public API), sleeping in tests (use awaitility or fake clocks — inject `Clock`), and asserting on log output.

### 11. What is the JVM doing about garbage collection now?
Generational heap (young: eden + survivors, old), with collectors chosen for a latency/throughput trade-off: **G1** (default since 9, region-based, predictable pause targets), **ZGC** and **Shenandoah** (sub-millisecond pauses, concurrent compaction), **Parallel** (max throughput, batch), **Serial** (small heaps/containers). Practical knowledge to have: `-Xmx`/`-Xms`, why you shouldn't call `System.gc()`, what a memory leak looks like in Java (unintentional retention — static collections, unremoved listeners, `ThreadLocal` in pools), and how to read a heap dump.

### 12. How do you migrate a Java 8 codebase to 17/21? What breaks?
Common breakages: removed `javax.*` → `jakarta.*` (Jakarta EE 9), removed internal APIs (`sun.misc.Unsafe` usage, `--add-opens` needed for reflective access into JDK internals), removed tools (`javah`, CORBA, JavaFX unbundled), stricter encapsulation (JEP 403), `SecurityManager` deprecated for removal, and the default charset change in 18. Approach: bump the JDK first while keeping `--release 8` bytecode, fix warnings from `jdeprscan`/`jdeps`, then raise the language level one step at a time.

---

## Coding Exercises

### Easy 1 — Convert a class to a record
Rewrite the following as a record, preserving validation and adding a derived method. Then show that `equals` works by value.

```java
public final class Money {
    private final String currency;
    private final long amountCents;
    // constructor, getters, equals, hashCode, toString — 60 lines
}
```

<details><summary>Solution</summary>

```java
import java.util.Objects;

public record Money(String currency, long amountCents) {
    public Money {                                        // compact constructor: validation
        Objects.requireNonNull(currency, "currency");
        if (currency.length() != 3) throw new IllegalArgumentException("ISO code required");
        currency = currency.toUpperCase(java.util.Locale.ROOT);   // normalisation is allowed here
    }

    public static Money of(String currency, double amount) {
        return new Money(currency, Math.round(amount * 100));
    }

    public Money plus(Money other) {
        if (!currency.equals(other.currency)) {
            throw new IllegalArgumentException("currency mismatch: " + currency + " vs " + other.currency);
        }
        return new Money(currency, amountCents + other.amountCents);
    }

    public String formatted() { return "%s %,.2f".formatted(currency, amountCents / 100.0); }

    public static void main(String[] args) {
        Money a = Money.of("usd", 19.99);
        Money b = Money.of("USD", 5.01);
        System.out.println(a.plus(b).formatted());               // USD 25.00
        System.out.println(a.equals(new Money("USD", 1999)));     // true — value equality
        System.out.println(a);                                    // Money[currency=USD, amountCents=1999]
    }
}
```
Two things to point out: parameter *reassignment* inside a compact constructor is how you normalise before the fields are assigned, and value-based `equals` comes free — which is exactly what you want for money and exactly what the 60-line class kept getting wrong.
</details>

### Easy 2 — `java.time` conversions
Given a `LocalDate` of birth, print: age in years, the day of the week born, days until the next birthday, and the birth date rendered in ISO and in a localised long format.

<details><summary>Solution</summary>

```java
import java.time.*;
import java.time.format.*;
import java.time.temporal.ChronoUnit;
import java.util.Locale;

public class Birthday {
    public static void main(String[] args) {
        LocalDate dob = LocalDate.of(1991, Month.MARCH, 14);
        LocalDate today = LocalDate.of(2026, 8, 27);      // injected, not LocalDate.now() — testable

        System.out.println("age      : " + Period.between(dob, today).getYears());
        System.out.println("born on  : " + dob.getDayOfWeek());

        LocalDate next = dob.withYear(today.getYear());
        if (!next.isAfter(today)) next = next.plusYears(1);
        System.out.println("days to  : " + ChronoUnit.DAYS.between(today, next));

        System.out.println("iso      : " + dob.format(DateTimeFormatter.ISO_LOCAL_DATE));
        System.out.println("long     : " + dob.format(
                DateTimeFormatter.ofLocalizedDate(FormatStyle.LONG).withLocale(Locale.UK)));
    }
}
```
Note `Period` (calendar-aware) for the age and `ChronoUnit.DAYS` for the day count — using `Duration` for either would be wrong. And passing `today` in rather than calling `now()` is what makes this testable; in production you'd inject a `Clock`.
</details>

### Medium 1 — Sealed interface + records + pattern matching
Model a small expression evaluator: `Num`, `Add`, `Mul`, `Neg`, `Div` as records under a sealed `Expr`. Write `eval(Expr)` with an exhaustive switch using record deconstruction, and `format(Expr)` that prints it with minimal parentheses. Division by zero throws.

```
eval(Add(Num(2), Mul(Num(3), Num(4))))  -> 14
format(...)                             -> "2 + 3 * 4"
```

<details><summary>Solution</summary>

```java
sealed interface Expr permits Num, Add, Mul, Neg, Div {}

record Num(double value) implements Expr {}
record Add(Expr left, Expr right) implements Expr {}
record Mul(Expr left, Expr right) implements Expr {}
record Div(Expr left, Expr right) implements Expr {}
record Neg(Expr operand) implements Expr {}

public class Evaluator {
    static double eval(Expr e) {
        return switch (e) {                                  // no default: exhaustive over the sealed type
            case Num(double v) -> v;
            case Add(Expr l, Expr r) -> eval(l) + eval(r);
            case Mul(Expr l, Expr r) -> eval(l) * eval(r);
            case Neg(Expr o) -> -eval(o);
            case Div(Expr l, Expr r) -> {
                double d = eval(r);
                if (d == 0) throw new ArithmeticException("division by zero in " + format(e));
                yield eval(l) / d;
            }
        };
    }

    // precedence: Add/Sub = 1, Mul/Div = 2, Neg = 3, Num = 4
    private static int prec(Expr e) {
        return switch (e) {
            case Add a -> 1;
            case Mul m -> 2;
            case Div d -> 2;
            case Neg n -> 3;
            case Num n -> 4;
        };
    }

    static String format(Expr e) {
        return switch (e) {
            case Num(double v) -> v == Math.rint(v) ? String.valueOf((long) v) : String.valueOf(v);
            case Neg(Expr o) -> "-" + wrap(o, 3);
            case Add(Expr l, Expr r) -> wrap(l, 1) + " + " + wrap(r, 1);
            case Mul(Expr l, Expr r) -> wrap(l, 2) + " * " + wrap(r, 2);
            case Div(Expr l, Expr r) -> wrap(l, 2) + " / " + wrap(r, 3);
        };
    }

    private static String wrap(Expr child, int parentPrec) {
        String s = format(child);
        return prec(child) < parentPrec ? "(" + s + ")" : s;
    }

    public static void main(String[] args) {
        Expr e = new Add(new Num(2), new Mul(new Num(3), new Num(4)));
        System.out.println(format(e) + " = " + eval(e));            // 2 + 3 * 4 = 14.0

        Expr f = new Mul(new Add(new Num(2), new Num(3)), new Num(4));
        System.out.println(format(f) + " = " + eval(f));            // (2 + 3) * 4 = 20.0

        try {
            eval(new Div(new Num(1), new Num(0)));
        } catch (ArithmeticException ex) {
            System.out.println("caught: " + ex.getMessage());
        }
    }
}
```
The headline: **record deconstruction patterns** (`case Add(Expr l, Expr r)`) destructure and bind in one step, and the switch needs no `default` because `Expr` is sealed. Add a `Sub` record and both switches stop compiling until you handle it — that's the safety property you're demonstrating. Requires Java 21.
</details>

### Medium 2 — Virtual threads vs platform threads
Fire 10,000 concurrent tasks that each sleep 100 ms (simulating I/O), once with a fixed platform-thread pool of 200 and once with virtual threads. Measure and compare wall-clock time, and explain the result.

<details><summary>Solution</summary>

```java
import java.time.Duration;
import java.time.Instant;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public class VirtualVsPlatform {
    static final int TASKS = 10_000;
    static final Duration IO_DELAY = Duration.ofMillis(100);

    static Duration run(ExecutorService pool, String label) throws InterruptedException {
        AtomicInteger done = new AtomicInteger();
        Instant start = Instant.now();
        try (pool) {                                    // Java 19+: close() = shutdown + await
            for (int i = 0; i < TASKS; i++) {
                pool.submit(() -> {
                    try {
                        Thread.sleep(IO_DELAY);         // stand-in for a blocking network call
                        done.incrementAndGet();
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    }
                });
            }
        }
        Duration elapsed = Duration.between(start, Instant.now());
        System.out.printf("%-18s %5d tasks in %,6d ms%n", label, done.get(), elapsed.toMillis());
        return elapsed;
    }

    public static void main(String[] args) throws InterruptedException {
        Duration platform = run(Executors.newFixedThreadPool(200), "platform (200)");
        Duration virtual  = run(Executors.newVirtualThreadPerTaskExecutor(), "virtual");
        System.out.printf("speedup: %.1fx%n", (double) platform.toMillis() / virtual.toMillis());
    }
}
```
Typical output:
```
platform (200)     10000 tasks in  5,100 ms
virtual            10000 tasks in    150 ms
speedup: 34.0x
```
The explanation to give: with 200 platform threads the 10,000 tasks run in 50 waves of 100 ms each (~5 s), and you can't just raise the pool to 10,000 because each platform thread costs ~1 MB of stack. A blocked virtual thread **unmounts** from its carrier thread, so all 10,000 wait concurrently on a handful of carriers and the whole batch finishes in roughly one 100 ms delay.

The essential caveat: this only holds for **I/O-bound** work. Replace `Thread.sleep` with a CPU-burning loop and virtual threads give you nothing — you're still limited by cores, and the platform pool may even win by avoiding scheduling overhead. Requires Java 21.
</details>
