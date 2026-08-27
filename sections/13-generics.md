# Section 13 — Generics

## Interview Questions

### 1. Why do generics exist? What did we have before?
Before Java 5, collections held `Object`, so every read needed a cast and every mistake was a runtime `ClassCastException`:
```java
List names = new ArrayList();
names.add(42);
String s = (String) names.get(0);   // ClassCastException at runtime
```
Generics move that check to **compile time**, remove the casts, and let you write one algorithm over many types. The compiler inserts the casts for you — generics are a compile-time feature.

### 2. What is type erasure, and what are its consequences?
The compiler checks generic types then **erases** them, replacing type variables with their bound (`Object` for unbounded) and inserting casts. `List<String>` and `List<Integer>` are the same class at runtime. Consequences:
- No `new T[]`, no `new T()`.
- No `instanceof List<String>` — only `instanceof List<?>`.
- Cannot overload on `List<String>` vs `List<Integer>` (same erasure).
- No generic type in a `catch` clause, and no generic `Throwable` subclass.
- Static fields cannot use the class's type parameter.
- `List<String>.class` doesn't exist; only `List.class`.

Erasure was chosen for migration compatibility with pre-generics bytecode.

### 3. `List<Object>` vs `List<?>` vs raw `List`?
- `List<Object>` — a list that specifically holds `Object`. You can add anything, but you cannot pass a `List<String>` to it.
- `List<?>` — a list of *some unknown* type. Type-safe: you can read as `Object` but can only `add(null)`. Accepts `List<String>`.
- Raw `List` — generics turned off. Compiles with unchecked warnings, defeats the type system entirely. Only legal reason to use it: `instanceof` and class literals.

### 4. Explain PECS.
**Producer Extends, Consumer Super** — the rule for choosing a wildcard:
```java
void copy(List<? extends T> src,   // PRODUCES T values → covariant, read-only
          List<? super T> dst)     // CONSUMES T values → contravariant, write-only
```
`? extends T` lets you read `T` but not add (the actual type could be any subtype). `? super T` lets you add `T` but reads come back as `Object`. `Collections.copy` and `Collectors.toMap` signatures are all PECS. If a parameter is both read and written, use an exact type `T` — no wildcard.

### 5. Bounded type parameters — how and why?
`<T extends Comparable<T>>` constrains `T` so you can call `compareTo` on it. Multiple bounds use `&`, with the class bound (at most one) first: `<T extends Number & Comparable<T> & Serializable>`. Without a bound, `T` erases to `Object` and you can only call `Object` methods.

### 6. What is a generic method, and how is its type inferred?
A method with its own type parameters, declared before the return type:
```java
public static <T> List<T> repeat(T item, int n) { ... }
```
Inference comes from the arguments and the **target type** of the expression (improved in Java 8's poly-expression inference). You can supply the argument explicitly when inference fails: `Collections.<String>emptyList()`. Generic methods on a class are independent of the class's own type parameters.

### 7. Why can't you create an array of a generic type?
Because arrays are covariant and reified (they check element types at runtime) while generics are invariant and erased — the combination would break array store checking:
```java
List<String>[] arr = new List<String>[1];  // illegal
Object[] objs = arr;
objs[0] = List.of(42);                     // would have to be caught, but the type is erased
String s = arr[0].get(0);                  // ClassCastException with no cast in sight
```
The workaround is `@SuppressWarnings("unchecked") T[] a = (T[]) new Object[n];` kept **private** to the class (that's exactly what `ArrayList` does internally), or just use a `List<T>`.

### 8. What is a heap pollution warning?
When a variable of parameterised type refers to an object of a different parameterisation — possible via raw types or unchecked casts. The compiler warns "unchecked" because it can no longer guarantee type safety; the failure surfaces later as a `ClassCastException` in code containing no visible cast. `@SafeVarargs` exists to assert that a generic varargs method (which necessarily creates a `T[]`) doesn't pollute the heap.

### 9. Can a generic class have a static method using its type parameter?
No — a static member belongs to the class, not to an instantiation, and there is no `T` at that level:
```java
class Box<T> {
    static T empty;              // illegal
    static <U> Box<U> of(U v) {  // legal — its OWN type parameter
        return new Box<>();
    }
}
```

### 10. What is the diamond operator, and what changed in Java 9?
`new HashMap<>()` (Java 7+) infers type arguments from the target type instead of repeating them. Java 9 extended it to **anonymous classes**:
```java
Comparator<String> c = new Comparator<>() {   // legal in Java 9+, not in Java 8
    @Override public int compare(String a, String b) { return a.length() - b.length(); }
};
```

### 11. How do you write a recursive generic bound, and when do you need it?
`<T extends Comparable<T>>` is the everyday case. The full self-referential form powers fluent builders in inheritance hierarchies:
```java
abstract class Builder<T extends Builder<T>> {
    T self() { return (T) this; }
    T name(String n) { ...; return self(); }
}
class CarBuilder extends Builder<CarBuilder> { ... }
```
This keeps the fluent chain returning the *subclass* type, so subclass-specific methods stay callable after a base-class method.

---

## Coding Exercises

### Easy 1 — Generic Pair
Write an immutable `Pair<A, B>` with `first()`, `second()`, a `swap()` returning `Pair<B, A>`, and a static factory `of`. Give it correct `equals`/`hashCode`/`toString`.

<details><summary>Solution</summary>

```java
public record Pair<A, B>(A first, B second) {
    public static <A, B> Pair<A, B> of(A a, B b) { return new Pair<>(a, b); }
    public Pair<B, A> swap() { return new Pair<>(second, first); }

    public static void main(String[] args) {
        Pair<String, Integer> p = Pair.of("age", 35);
        System.out.println(p);           // Pair[first=age, second=35]
        System.out.println(p.swap());    // Pair[first=35, second=age]
        System.out.println(p.equals(Pair.of("age", 35)));   // true
    }
}
```
Records support type parameters and generate `equals`/`hashCode`/`toString` from the components — say that rather than writing 30 lines by hand, but be ready to write the pre-record version if asked.
</details>

### Easy 2 — Generic max with a bound
Write `<T extends Comparable<? super T>> T max(List<? extends T> list)` returning the largest element, throwing on an empty list. Explain each part of the signature.

<details><summary>Solution</summary>

```java
import java.util.List;
import java.util.NoSuchElementException;

public class GenericMax {
    static <T extends Comparable<? super T>> T max(List<? extends T> list) {
        if (list.isEmpty()) throw new NoSuchElementException("empty list");
        T best = list.get(0);
        for (T item : list) {
            if (item.compareTo(best) > 0) best = item;
        }
        return best;
    }

    public static void main(String[] args) {
        System.out.println(max(List.of(3, 9, 2)));            // 9
        System.out.println(max(List.of("pear", "apple")));    // pear
    }
}
```
Signature walkthrough:
- `T extends Comparable<? super T>` — `T` must be comparable to itself *or to a supertype*, so a subclass of a `Comparable` parent (e.g. `Integer` vs a hypothetical `Comparable<Number>`) still works.
- `List<? extends T>` — PECS: the list only **produces** values, so covariance is safe and callers can pass `List<Integer>` for `T = Number`.
</details>

### Medium 1 — Type-safe heterogeneous container
Implement `Favorites` that stores one value per `Class<T>` key with `put(Class<T>, T)` and `get(Class<T>)`, type-safe at compile time and with no unchecked warnings leaking to callers. Handle primitives-vs-wrapper and reject nulls.

```java
Favorites f = new Favorites();
f.put(String.class, "Java");
f.put(Integer.class, 21);
String s = f.get(String.class);   // no cast needed
```

<details><summary>Solution</summary>

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Objects;

public class Favorites {
    private final Map<Class<?>, Object> store = new HashMap<>();

    public <T> void put(Class<T> type, T instance) {
        Objects.requireNonNull(type, "type");
        store.put(type, type.cast(instance));      // runtime check: guards against raw-type abuse
    }

    public <T> T get(Class<T> type) {
        return type.cast(store.get(type));         // cast() is the type-safe alternative to (T)
    }

    public static void main(String[] args) {
        Favorites f = new Favorites();
        f.put(String.class, "Java");
        f.put(Integer.class, 21);
        f.put(Class.class, Favorites.class);

        String s = f.get(String.class);
        int n = f.get(Integer.class);
        System.out.println(s + " " + n + " " + f.get(Class.class).getSimpleName());
    }
}
```
Key insight: the map is `Class<?> → Object` (it must be — the keys have different type parameters), and type safety is restored by `Class.cast`, which does the check *and* returns `T` with no unchecked warning. This is *Effective Java* Item 33. Limitation to mention: it can't hold a non-reifiable type like `List<String>`, because `List<String>.class` doesn't exist.
</details>

### Medium 2 — Generic bounded stack with PECS
Implement `Stack<E>` backed by an array with `push`, `pop`, `isEmpty`, plus `pushAll(Iterable<? extends E>)` and `popAll(Collection<? super E>)`. Show a call that only compiles because of the wildcards.

<details><summary>Solution</summary>

```java
import java.util.*;

public class Stack<E> {
    private E[] elements;
    private int size = 0;

    @SuppressWarnings("unchecked")   // safe: elements is private and only ever holds E
    public Stack() {
        elements = (E[]) new Object[16];
    }

    public void push(E e) {
        if (size == elements.length) elements = Arrays.copyOf(elements, 2 * size);
        elements[size++] = e;
    }

    public E pop() {
        if (isEmpty()) throw new EmptyStackException();
        E result = elements[--size];
        elements[size] = null;        // eliminate the obsolete reference — prevents a leak
        return result;
    }

    public boolean isEmpty() { return size == 0; }

    // PRODUCER: src produces E values for us to consume -> extends
    public void pushAll(Iterable<? extends E> src) {
        for (E e : src) push(e);
    }

    // CONSUMER: dst consumes the E values we produce -> super
    public void popAll(Collection<? super E> dst) {
        while (!isEmpty()) dst.add(pop());
    }

    public static void main(String[] args) {
        Stack<Number> stack = new Stack<>();

        stack.pushAll(List.of(1, 2, 3));          // List<Integer> — needs ? extends E
        stack.pushAll(List.of(1.5, 2.5));         // List<Double>  — needs ? extends E

        Collection<Object> sink = new ArrayList<>();
        stack.popAll(sink);                       // Collection<Object> — needs ? super E
        System.out.println(sink);                 // [2.5, 1.5, 3, 2, 1]
    }
}
```
Without the wildcards, `pushAll(List<Integer>)` and `popAll(Collection<Object>)` are both compile errors even though they're obviously safe. That pair of calls is the concrete demonstration of PECS the interviewer is looking for. Also note `elements[size] = null` in `pop` — the classic obsolete-reference memory leak from *Effective Java* Item 7.
</details>
