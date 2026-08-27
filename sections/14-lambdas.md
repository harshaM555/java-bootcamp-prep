# Section 14 — Lambdas & Functional Interfaces

## Interview Questions

### 1. What is a lambda, and how is it compiled?
An anonymous function that implements a functional interface. It is **not** syntactic sugar for an anonymous class: the compiler emits a private synthetic method plus an `invokedynamic` call site, which `LambdaMetafactory` links to an implementation object at first execution. Consequences: no extra `.class` file, potentially a single cached instance for a non-capturing lambda, and less class-loading overhead than an anonymous class.

### 2. What is the "effectively final" rule, and why does it exist?
A lambda (or anonymous/local class) may only capture a local variable that is never reassigned after initialisation. Reason: locals live on the stack frame, which may be gone by the time the lambda runs, so the value is **copied** into the lambda. Allowing reassignment would give two divergent copies. Instance and static fields aren't copied (the lambda captures `this` or the class), so they *can* be mutated — which is the usual workaround, along with a single-element array or an `AtomicInteger`.

### 3. What does `this` mean inside a lambda vs an anonymous class?
In a lambda, `this` is the **enclosing** instance — lambdas have no scope of their own and do not shadow names. In an anonymous class, `this` is the anonymous instance, and you need `Outer.this` to reach the enclosing one. This is also why a lambda can't reference itself recursively without going through a field.

### 4. Name the core functional interfaces in `java.util.function` and their shapes.
| Interface | Method | Shape |
|---|---|---|
| `Function<T,R>` | `apply` | T → R |
| `BiFunction<T,U,R>` | `apply` | (T,U) → R |
| `Predicate<T>` | `test` | T → boolean |
| `Consumer<T>` | `accept` | T → void |
| `Supplier<T>` | `get` | () → T |
| `UnaryOperator<T>` | `apply` | T → T (extends `Function<T,T>`) |
| `BinaryOperator<T>` | `apply` | (T,T) → T |
| `Runnable` | `run` | () → void |
| `Callable<V>` | `call` | () → V, **throws** |

Plus primitive specialisations (`IntPredicate`, `ToLongFunction`, `IntBinaryOperator`, …) which exist purely to avoid boxing.

### 5. What are the four kinds of method reference?
```java
String::valueOf          // static method
System.out::println      // bound instance method (a specific receiver)
String::length           // unbound instance method (receiver becomes the first arg)
ArrayList::new           // constructor
```
Also `super::method` and `Type[]::new` for arrays. A method reference is preferred over a lambda when the lambda body is nothing but the call — it's clearer and skips the synthetic method.

### 6. How do `Predicate` and `Function` compose?
```java
Predicate<String> notEmpty = s -> !s.isEmpty();
Predicate<String> shortStr = s -> s.length() < 5;
notEmpty.and(shortStr);  notEmpty.or(shortStr);  notEmpty.negate();
Predicate.not(String::isEmpty);          // Java 11+

Function<Integer,Integer> doubler = x -> x * 2;
Function<Integer,Integer> inc = x -> x + 1;
doubler.andThen(inc).apply(5);   // 11  — doubler first
doubler.compose(inc).apply(5);   // 12  — inc first
```
`andThen` vs `compose` ordering is a very common quiz item.

### 7. Can a lambda throw a checked exception?
Only if the target functional interface declares it. `Function.apply` doesn't, so this fails to compile:
```java
list.forEach(f -> Files.delete(f));   // IOException not handled
```
Options: wrap in a try/catch inside the lambda, use `Callable`/a custom `ThrowingFunction` interface, or a wrapper utility that rethrows as unchecked. This friction is the main practical complaint about checked exceptions in modern Java.

### 8. Are lambdas objects? Do they have identity?
They're instances of *some* class implementing the interface, so yes, they're objects — but the spec makes no promise about identity: two identical-looking lambdas may or may not be the same instance, `equals` is identity-based, and you should never use a lambda as a map key or synchronise on one. Non-capturing lambdas are typically cached and reused; capturing ones allocate.

### 9. What's the difference between a lambda and a closure?
A closure captures its surrounding environment. Java lambdas capture *values* (effectively-final locals copied in) rather than variable bindings, so they're sometimes called "closures over values". Groovy/JavaScript closures capture the mutable binding itself — which is why a JS `for` loop with `var` and a callback famously prints the wrong number, and Java can't express that bug.

### 10. When is a lambda the wrong choice?
When the body exceeds ~3 lines (extract a named method), when you need state or multiple methods (use a class), when you need a self-referential/recursive call, when the type is unclear without an IDE, or in a hot loop where the capture allocates per iteration. Also: a lambda has no name, so stack traces are cryptic (`lambda$main$0`) — a real debugging cost.

---

## Coding Exercises

### Easy 1 — Sort with comparators
Given `List<String>`, sort it four ways using lambdas or method references: alphabetically, reverse alphabetically, by length, and by length then alphabetically.

<details><summary>Solution</summary>

```java
import java.util.*;

public class SortWays {
    public static void main(String[] args) {
        List<String> words = new ArrayList<>(List.of("banana", "fig", "apple", "kiwi", "date"));

        words.sort(Comparator.naturalOrder());
        System.out.println(words);

        words.sort(Comparator.reverseOrder());
        System.out.println(words);

        words.sort(Comparator.comparingInt(String::length));
        System.out.println(words);

        words.sort(Comparator.comparingInt(String::length).thenComparing(Comparator.naturalOrder()));
        System.out.println(words);       // [fig, date, kiwi, apple, banana]
    }
}
```
`comparingInt` over `comparing` avoids boxing every length. `(a,b) -> a.length() - b.length()` also works here but overflows in general — use `Integer.compare` or `comparingInt`.
</details>

### Easy 2 — Custom functional interface
Define `@FunctionalInterface interface TriFunction<A,B,C,R>` with `apply`. Use it to compute a shipping cost from weight, distance and a rate, once with a lambda and once with a method reference.

<details><summary>Solution</summary>

```java
@FunctionalInterface
interface TriFunction<A, B, C, R> {
    R apply(A a, B b, C c);

    default <V> TriFunction<A, B, C, V> andThen(java.util.function.Function<? super R, ? extends V> after) {
        return (a, b, c) -> after.apply(apply(a, b, c));
    }
}

public class Shipping {
    static double cost(Double weightKg, Double distanceKm, Double ratePerKgKm) {
        return weightKg * distanceKm * ratePerKgKm;
    }

    public static void main(String[] args) {
        TriFunction<Double, Double, Double, Double> lambda = (w, d, r) -> w * d * r;
        TriFunction<Double, Double, Double, Double> ref = Shipping::cost;

        System.out.println(lambda.apply(2.5, 100.0, 0.02));                  // 5.0
        System.out.println(ref.andThen(c -> "$" + c).apply(2.5, 100.0, 0.02)); // $5.0
    }
}
```
The `default andThen` shows you understand that a functional interface can carry default methods without ceasing to be functional.
</details>

### Medium 1 — Predicate-based filter engine
Write a `Rules` class that builds a validation pipeline for `String` passwords out of composable `Predicate`s (min length, has digit, has upper, has symbol, not in a blocklist), and reports **which** rules failed rather than just pass/fail.

```
validate("abc")  -> failed: [min 8 chars, has digit, has uppercase, has symbol]
validate("Str0ng!Pass") -> ok
```

<details><summary>Solution</summary>

```java
import java.util.*;
import java.util.function.Predicate;

public class Rules {
    record Rule(String name, Predicate<String> check) {}

    private static final Set<String> BLOCKLIST = Set.of("password", "123456", "qwerty");

    private static final List<Rule> RULES = List.of(
            new Rule("min 8 chars",  s -> s.length() >= 8),
            new Rule("has digit",    s -> s.chars().anyMatch(Character::isDigit)),
            new Rule("has uppercase",s -> s.chars().anyMatch(Character::isUpperCase)),
            new Rule("has symbol",   s -> s.chars().anyMatch(c -> !Character.isLetterOrDigit(c))),
            new Rule("not blocked",  s -> !BLOCKLIST.contains(s.toLowerCase(Locale.ROOT))));

    static List<String> failures(String password) {
        return RULES.stream()
                .filter(r -> !r.check().test(password))
                .map(Rule::name)
                .toList();
    }

    public static void main(String[] args) {
        for (String pw : new String[]{"abc", "Str0ng!Pass", "password"}) {
            List<String> failed = failures(pw);
            System.out.println(pw + " -> " + (failed.isEmpty() ? "ok" : "failed: " + failed));
        }
    }
}
```
Why this beats an `if`-chain: rules are data, so they can be reordered, filtered by policy, unit-tested individually, or loaded from config — and the caller gets actionable detail instead of a boolean. The `Predicate.and(...)` reduction would give you pass/fail but lose the *which*, which is the point of the exercise.
</details>

### Medium 2 — Function composition pipeline
Build a text-normalisation pipeline as a `List<Function<String,String>>` (trim → collapse internal whitespace → lowercase → strip accents), reduce it into a single `Function` with `andThen`, and apply it. Then show that reversing the list changes the result, and explain one order that's wrong.

<details><summary>Solution</summary>

```java
import java.text.Normalizer;
import java.util.List;
import java.util.function.Function;

public class Pipeline {
    public static void main(String[] args) {
        List<Function<String, String>> steps = List.of(
                String::strip,
                s -> s.replaceAll("\\s+", " "),
                s -> s.toLowerCase(java.util.Locale.ROOT),
                s -> Normalizer.normalize(s, Normalizer.Form.NFD)
                               .replaceAll("\\p{M}", ""));

        Function<String, String> normalise = steps.stream()
                .reduce(Function.identity(), Function::andThen);

        String input = "   Café    au   LAIT \n";
        System.out.println("[" + normalise.apply(input) + "]");   // [cafe au lait]

        Function<String, String> reversed = steps.stream()
                .reduce(Function.identity(), (f, g) -> g.andThen(f));
        System.out.println("[" + reversed.apply(input) + "]");
    }
}
```
`Function.identity()` as the reduce seed and `Function::andThen` as the accumulator is the idiom being tested.

A wrong order to call out: stripping accents **before** lowercasing is fine here, but collapsing whitespace before `strip` leaves a single leading/trailing space behind — order matters whenever a step's precondition depends on an earlier one. Also note `reduce` with `Function::andThen` is not commutative, so this is one of the rare `reduce` uses where you must not let it run in parallel.
</details>
