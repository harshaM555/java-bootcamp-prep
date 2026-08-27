# Section 15 — Streams & Optional

## Interview Questions

### 1. What is a stream, and how does it differ from a collection?
A collection is a **data structure** — it stores elements and you control the iteration. A stream is a **pipeline of computations** over a source: it stores nothing, doesn't modify the source, is traversable **once**, is lazily evaluated, and can be sequential or parallel. Collections are about memory; streams are about computation.

### 2. Intermediate vs terminal operations — and what does "lazy" actually mean?
**Intermediate** (`filter`, `map`, `sorted`, `distinct`, `limit`, `peek`, `flatMap`) return a new stream and do nothing until a terminal op runs. **Terminal** (`forEach`, `collect`, `reduce`, `count`, `anyMatch`, `findFirst`, `toList`) trigger execution and consume the stream.

Laziness means elements flow through the whole pipeline one at a time (fusion), not stage by stage:
```java
Stream.of("a","b","c")
      .filter(s -> { System.out.println("filter " + s); return true; })
      .map(s -> { System.out.println("map " + s); return s; })
      .findFirst();
// prints: filter a, map a  — and stops. b and c are never touched.
```
That also enables **short-circuiting** on infinite streams.

### 3. Stateless vs stateful operations, and why does it matter?
Stateless (`filter`, `map`, `flatMap`) process each element independently. Stateful (`sorted`, `distinct`, `limit`, `skip`) need to see other elements — `sorted` and `distinct` must buffer the whole stream, which destroys laziness benefits and hurts parallel performance. Put `filter` before `sorted`, never after, and never `sorted().limit(n)` when a `PriorityQueue` would do.

### 4. `map` vs `flatMap`?
`map` is 1→1: `Stream<T>` → `Stream<R>`. `flatMap` is 1→many, flattening nested structure:
```java
List<List<Integer>> nested = List.of(List.of(1,2), List.of(3,4));
nested.stream().map(List::size).toList();        // [2, 2]
nested.stream().flatMap(List::stream).toList();  // [1, 2, 3, 4]
```
Use `flatMap` whenever the mapper returns a stream/collection/`Optional` and you want the contents, not the containers.

### 5. `reduce` vs `collect` — when do you use which?
`reduce` folds into a **single immutable** result with an associative accumulator (`sum`, `max`, string concat — though the last is O(n²)). `collect` is a **mutable reduction**: a supplier creates a container, an accumulator adds to it, a combiner merges containers in parallel. Use `collect` for building collections, maps, or joined strings — it's the one that doesn't allocate a new container per element.

### 6. Name the collectors you actually use.
```java
Collectors.toList() / toSet() / toUnmodifiableList()   // or stream.toList() in Java 16+
Collectors.toMap(keyFn, valFn, mergeFn, mapFactory)
Collectors.joining(", ", "[", "]")
Collectors.groupingBy(classifier, downstream)
Collectors.partitioningBy(predicate)                  // Map<Boolean, List<T>>
Collectors.counting() / summingInt() / averagingDouble()
Collectors.summarizingInt()                           // count, sum, min, max, avg in one pass
Collectors.mapping() / filtering() / flatMapping()     // downstream transforms
Collectors.teeing(c1, c2, merger)                     // Java 12+: two collectors, one pass
```
Trap: two-arg `toMap` throws `IllegalStateException` on a duplicate key — always pass a merge function unless you *want* that failure.

### 7. When does parallel stream actually help — and when does it hurt?
Helps when: the source splits well (`ArrayList`, arrays, `IntStream.range` — not `LinkedList` or `Iterator`-based sources), there are enough elements (rule of thumb: N × per-element cost > ~100 µs), operations are stateless and independent, and no shared mutable state is involved.

Hurts when: the pipeline is short, operations are ordered/stateful, the terminal op is `forEachOrdered`, the lambda blocks on I/O (it starves the common `ForkJoinPool`, which is shared JVM-wide), or you're inside a request-handling thread pool already saturating the CPU. Measure — `parallel()` is not a free speedup, and it's a common source of production incidents.

### 8. What is `Optional` for, and how should you *not* use it?
It's a container that makes "no value" explicit in a **return type**, so the compiler nudges the caller to handle absence.

Anti-patterns: `Optional` fields (not serializable, adds allocation), `Optional` method **parameters** (use an overload), `Optional` in collections (`Optional<List>` should be an empty list), and above all `get()` without `isPresent()` — that's just an NPE with more typing. Prefer `orElse`, `orElseGet` (lazy — use it when the default is expensive), `orElseThrow`, `map`, `flatMap`, `filter`, `ifPresentOrElse`.

```java
// bad
if (findUser(id).isPresent()) return findUser(id).get().name();
// good
return findUser(id).map(User::name).orElse("unknown");
```

### 9. `orElse` vs `orElseGet` vs `orElseThrow`?
`orElse(x)` — `x` is evaluated **always**, even when the value is present (so `orElse(expensiveCall())` is a bug). `orElseGet(supplier)` — evaluated only when empty. `orElseThrow()` — Java 10+, throws `NoSuchElementException`; the one-arg form throws your exception. `Optional.ofNullable` for a possibly-null source; `Optional.of` throws on null (use it as an assertion).

### 10. How do primitive streams differ, and why do they exist?
`IntStream`, `LongStream`, `DoubleStream` avoid boxing every element. They add `sum()`, `average()`, `max()`, `summaryStatistics()`, and `range`/`rangeClosed`. Convert with `mapToInt`/`boxed`/`asLongStream`. `average()` returns `OptionalDouble` because an empty stream has no average. For any numeric aggregation over more than a handful of elements, the primitive stream is measurably faster.

### 11. Can you reuse a stream? What happens if you try?
No — `IllegalStateException: stream has already been operated upon or closed`. If you need two passes, either re-create the stream from the source, or use a `Supplier<Stream<T>>`. `Stream.iterator()`/`spliterator()` also count as consuming it.

---

## Coding Exercises

### Easy 1 — Filter, map, collect
From a `List<String>` of names, return an uppercase, alphabetically sorted list of names longer than 3 characters.

<details><summary>Solution</summary>

```java
import java.util.List;

public class NameFilter {
    public static void main(String[] args) {
        List<String> names = List.of("Al", "asha", "Ravi", "Bo", "mei", "Kiran");

        List<String> result = names.stream()
                .filter(n -> n.length() > 3)
                .map(String::toUpperCase)
                .sorted()
                .toList();

        System.out.println(result);      // [ASHA, KIRAN, RAVI]
    }
}
```
`filter` before `map`/`sorted` — cheapest, most selective operation first, so the expensive stateful `sorted` sees fewer elements.
</details>

### Easy 2 — Numeric summary
From an `int[]`, print count, sum, min, max and average in a **single pass** using primitive streams.

<details><summary>Solution</summary>

```java
import java.util.Arrays;
import java.util.IntSummaryStatistics;

public class Summary {
    public static void main(String[] args) {
        int[] data = {4, 8, 15, 16, 23, 42};

        IntSummaryStatistics stats = Arrays.stream(data).summaryStatistics();
        System.out.printf("count=%d sum=%d min=%d max=%d avg=%.2f%n",
                stats.getCount(), stats.getSum(), stats.getMin(), stats.getMax(), stats.getAverage());
    }
}
```
`summaryStatistics()` is the single-pass answer; five separate stream operations would be five passes and wouldn't compile anyway (stream reuse).
</details>

### Medium 1 — Multi-level grouping and aggregation
Given `List<Order>` (customer, region, product, amount, date), produce:
1. total revenue per region, sorted descending,
2. the top customer by spend in each region,
3. a `Map<Boolean, Long>` count of orders above/below the overall mean.

<details><summary>Solution</summary>

```java
import java.time.LocalDate;
import java.util.*;
import java.util.stream.Collectors;

record Order(String customer, String region, String product, double amount, LocalDate date) {}

public class OrderAnalytics {
    public static void main(String[] args) {
        List<Order> orders = List.of(
                new Order("Asha", "APAC", "widget", 1200, LocalDate.of(2026, 1, 5)),
                new Order("Ravi", "APAC", "gizmo",  800,  LocalDate.of(2026, 1, 9)),
                new Order("Asha", "APAC", "gizmo",  650,  LocalDate.of(2026, 2, 1)),
                new Order("Mei",  "EMEA", "widget", 2400, LocalDate.of(2026, 2, 3)),
                new Order("Kai",  "EMEA", "widget", 300,  LocalDate.of(2026, 3, 7)));

        // 1. revenue per region, descending
        orders.stream()
                .collect(Collectors.groupingBy(Order::region,
                        Collectors.summingDouble(Order::amount)))
                .entrySet().stream()
                .sorted(Map.Entry.<String, Double>comparingByValue().reversed())
                .forEach(e -> System.out.printf("%-5s %,10.2f%n", e.getKey(), e.getValue()));

        // 2. top customer per region
        Map<String, Optional<Map.Entry<String, Double>>> topByRegion = orders.stream()
                .collect(Collectors.groupingBy(Order::region,
                        Collectors.collectingAndThen(
                                Collectors.groupingBy(Order::customer,
                                        Collectors.summingDouble(Order::amount)),
                                m -> m.entrySet().stream()
                                      .max(Map.Entry.comparingByValue()))));
        topByRegion.forEach((region, top) ->
                top.ifPresent(t -> System.out.printf("%-5s top: %s (%,.2f)%n",
                        region, t.getKey(), t.getValue())));

        // 3. above/below the mean
        double mean = orders.stream().mapToDouble(Order::amount).average().orElse(0);
        Map<Boolean, Long> split = orders.stream()
                .collect(Collectors.partitioningBy(o -> o.amount() > mean,
                        Collectors.counting()));
        System.out.printf("mean=%,.2f above=%d below=%d%n",
                mean, split.get(true), split.get(false));
    }
}
```
The nested `groupingBy` inside `collectingAndThen` for part 2 is the piece worth explaining out loud — group by region, group again by customer, sum, then reduce each inner map to its max entry.
</details>

### Medium 2 — Optional chaining without a single `get()`
Given nested optional-returning lookups (`findUser` → `Optional<User>`, `user.address()` → `Optional<Address>`, `address.postcode()` → `Optional<String>`), return the formatted postcode or `"UNKNOWN"`. Then add a rule: postcodes shorter than 5 characters count as absent. No `isPresent()`, no `get()`.

<details><summary>Solution</summary>

```java
import java.util.Locale;
import java.util.Optional;

record Address(Optional<String> postcode) {}
record User(String name, Optional<Address> address) {}

public class OptionalChain {
    static Optional<User> findUser(String id) {
        return switch (id) {
            case "1" -> Optional.of(new User("Asha", Optional.of(new Address(Optional.of("sw1a 1aa")))));
            case "2" -> Optional.of(new User("Ravi", Optional.of(new Address(Optional.of("abc")))));
            case "3" -> Optional.of(new User("Mei", Optional.empty()));
            default  -> Optional.empty();
        };
    }

    static String postcodeOf(String id) {
        return findUser(id)
                .flatMap(User::address)              // flatMap: the mapper returns an Optional
                .flatMap(Address::postcode)
                .filter(p -> p.length() >= 5)        // the extra rule, as a filter
                .map(p -> p.toUpperCase(Locale.ROOT))
                .orElse("UNKNOWN");
    }

    public static void main(String[] args) {
        for (String id : new String[]{"1", "2", "3", "4"}) {
            System.out.println(id + " -> " + postcodeOf(id));
        }
        // 1 -> SW1A 1AA
        // 2 -> UNKNOWN   (too short)
        // 3 -> UNKNOWN   (no address)
        // 4 -> UNKNOWN   (no user)
    }
}
```
The two points being assessed: `flatMap` (not `map`) when the mapper itself returns an `Optional` — `map` would give you `Optional<Optional<Address>>` — and `filter` as the idiomatic way to add "present but not acceptable" without an `if`.
</details>
