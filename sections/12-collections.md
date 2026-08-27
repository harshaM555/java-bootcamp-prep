# Section 12 — Collections Framework

## Interview Questions

### 1. Sketch the Collections hierarchy.
```
Iterable
└── Collection
    ├── List   — ordered, indexed, duplicates      → ArrayList, LinkedList, Vector, CopyOnWriteArrayList
    ├── Set    — no duplicates                     → HashSet, LinkedHashSet, TreeSet, EnumSet
    └── Queue  — FIFO-ish                          → ArrayDeque, LinkedList, PriorityQueue
        └── Deque — double-ended                   → ArrayDeque, LinkedList

Map (NOT a Collection)                             → HashMap, LinkedHashMap, TreeMap, Hashtable,
                                                     ConcurrentHashMap, EnumMap, WeakHashMap
```
`Map` isn't a `Collection` because its element is a *pair*, not a single value — it exposes `keySet()`, `values()`, `entrySet()` views instead.

### 2. `ArrayList` vs `LinkedList` — and why is `ArrayList` almost always right?
| | ArrayList | LinkedList |
|---|---|---|
| get(i) | O(1) | O(n) |
| add (end) | amortised O(1) | O(1) |
| add/remove (middle) | O(n) copy | O(1) *given a node*, O(n) to find it |
| Memory | one array | ~40 bytes overhead per element |
| Cache locality | excellent | poor |

Even for middle insertions, `ArrayList`'s `System.arraycopy` (a single vectorised memory move) usually beats `LinkedList`'s pointer chasing, because the O(n) traversal to find the position dominates. Use `LinkedList` essentially never; if you want a queue/stack, use `ArrayDeque`.

### 3. How does `HashMap` work internally?
An array of buckets. `put`: compute `key.hashCode()`, apply a spread function (`h ^ (h >>> 16)`) to mix high bits, index with `hash & (n-1)` (which requires the table size be a power of two), then compare with `equals` within the bucket. Collisions form a linked list; since Java 8, a bucket with **8+ entries** in a table of ≥64 converts to a **red-black tree**, bounding worst-case lookup at O(log n) instead of O(n). Default capacity 16, load factor 0.75 — at 12 entries it resizes to 32 and rehashes everything.

### 4. What happens if you mutate a key after putting it in a `HashMap`?
The entry becomes unreachable: it sits in the bucket for the *old* hash, but lookups compute the *new* hash. `containsKey` returns false, and the entry can't be removed except by iterating. Rule: map keys must be immutable, or at least their `hashCode`-relevant fields must be.

### 5. The `equals`/`hashCode` contract — state it, and the consequences of breaking it.
1. `a.equals(b)` ⟹ `a.hashCode() == b.hashCode()`.
2. Equal hash codes do *not* imply equality (collisions are legal).
3. Both must be consistent while the object is in a hash-based collection.
4. `equals` must be reflexive, symmetric, transitive, consistent, and `x.equals(null)` is false.

Break #1 and hash collections silently lose entries. Override only `equals` and duplicates appear in a `HashSet`. Override only `hashCode` and nothing dedupes. `record` generates both correctly from all components.

### 6. `HashMap` vs `LinkedHashMap` vs `TreeMap` vs `Hashtable` vs `ConcurrentHashMap`?
- **HashMap** — O(1) average, no order guarantee, one `null` key allowed, not thread-safe.
- **LinkedHashMap** — HashMap + a doubly-linked list preserving insertion (or access) order; the access-order mode + `removeEldestEntry` gives you an LRU cache in ~5 lines.
- **TreeMap** — red-black tree, O(log n), sorted by key, implements `NavigableMap` (`floorKey`, `headMap`, `subMap`), no null keys.
- **Hashtable** — legacy, fully synchronised on every method, no nulls. Don't use.
- **ConcurrentHashMap** — thread-safe with per-bin CAS locking, no nulls at all, weakly-consistent iterators that never throw CME, atomic `compute`/`merge`.

### 7. `HashSet` vs `TreeSet` vs `LinkedHashSet`?
Same distinction as the maps — each is literally backed by the corresponding map with a dummy value. `HashSet` O(1) unordered; `LinkedHashSet` O(1) insertion-ordered; `TreeSet` O(log n) sorted with navigation methods. `TreeSet` uses `compareTo`/`Comparator`, **not** `equals`, to decide duplicates — so an inconsistent comparator makes elements vanish.

### 8. What are the modern factory methods, and how do they differ from `Arrays.asList`?
`List.of()`, `Set.of()`, `Map.of()` (Java 9+) return truly **immutable** collections: no `add`, no `set`, and they reject `null` elements outright. `Arrays.asList` is a fixed-size *view* of an array where `set` writes through. `Collections.unmodifiableList(x)` is an unmodifiable *view* — mutating the underlying list still shows through. `List.copyOf(x)` is the safe defensive copy.

### 9. `Comparable` vs `Comparator`?
`Comparable<T>` is the type's own **natural ordering** (`compareTo`, one per class, implemented by the class itself). `Comparator<T>` is an **external** ordering, so you can have many, and it composes:
```java
people.sort(Comparator.comparing(Person::lastName)
                      .thenComparing(Person::firstName)
                      .reversed());
```
`compareTo` must be consistent with `equals` (`compareTo == 0` ⟺ `equals`) or `TreeSet`/`TreeMap` behave inconsistently with `HashSet`. Also: never implement `compare` as `a - b` — it overflows.

### 10. What is `ArrayDeque`, and why prefer it over `Stack` and `LinkedList`?
A resizable circular array implementing `Deque`. Faster than `LinkedList` (locality, no per-node object) and than `Stack` (which extends `Vector` and synchronises everything). Use it for both stacks (`push`/`pop`) and queues (`offer`/`poll`). `Stack` and `Vector` are legacy classes retained for compatibility.

### 11. How do you make a collection thread-safe? What are the options?
- `Collections.synchronizedList(list)` — wraps every method in a lock; **compound** operations still need external synchronisation, and iteration must be inside a `synchronized` block.
- Concurrent collections — `ConcurrentHashMap`, `CopyOnWriteArrayList` (cheap reads, O(n) writes — good for listener lists), `ConcurrentLinkedQueue`, `BlockingQueue` implementations.
- Immutability — `List.copyOf`, `Map.of`: no synchronisation needed at all.

Prefer the concurrent collections; the synchronized wrappers give you a false sense of safety.

### 12. What is a fail-fast vs fail-safe iterator?
Fail-fast (`ArrayList`, `HashMap`) track a `modCount` and throw `ConcurrentModificationException` on structural change during iteration — best-effort bug detection, not a guarantee. Fail-safe / weakly-consistent (`ConcurrentHashMap`, `CopyOnWriteArrayList`) iterate a snapshot or tolerate concurrent change without throwing, at the cost of possibly not reflecting recent updates.

---

## Coding Exercises

### Easy 1 — Deduplicate while preserving order
Given a `List<String>` with duplicates, return a list of distinct elements in first-appearance order.

<details><summary>Solution</summary>

```java
import java.util.*;

public class Dedupe {
    static List<String> distinct(List<String> input) {
        return new ArrayList<>(new LinkedHashSet<>(input));
    }

    public static void main(String[] args) {
        System.out.println(distinct(List.of("b", "a", "b", "c", "a")));   // [b, a, c]
    }
}
```
`LinkedHashSet` in one line is the expected answer; `HashSet` would lose the ordering and `TreeSet` would sort it. The stream form is `input.stream().distinct().toList()`.
</details>

### Easy 2 — Character frequency map
Count character occurrences in a string into a `Map<Character, Integer>` and print entries sorted by character.

<details><summary>Solution</summary>

```java
import java.util.Map;
import java.util.TreeMap;

public class CharFreq {
    public static void main(String[] args) {
        String s = "mississippi";
        Map<Character, Integer> freq = new TreeMap<>();
        for (char c : s.toCharArray()) {
            freq.merge(c, 1, Integer::sum);
        }
        freq.forEach((k, v) -> System.out.println(k + " -> " + v));
    }
}
```
`merge` over `get`-check-`put`: shorter, one hash lookup, and no null handling. `TreeMap` gives the sorted output for free.
</details>

### Medium 1 — LRU cache
Implement a fixed-capacity LRU cache with O(1) `get` and `put`. Do it twice: once using `LinkedHashMap`, once with your own `HashMap` + doubly-linked list.

```
LRU(2): put(1,a) put(2,b) get(1) put(3,c) -> key 2 evicted
```

<details><summary>Solution</summary>

**Version 1 — `LinkedHashMap` in access-order mode:**

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    public LruCache(int capacity) {
        super(16, 0.75f, true);          // true = ACCESS order, not insertion order
        this.capacity = capacity;
    }

    @Override protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }

    public static void main(String[] args) {
        LruCache<Integer, String> cache = new LruCache<>(2);
        cache.put(1, "a");
        cache.put(2, "b");
        cache.get(1);                    // 1 is now most-recently used
        cache.put(3, "c");               // evicts 2
        System.out.println(cache.keySet());   // [1, 3]
    }
}
```

**Version 2 — hand-rolled, which is what a systems interview wants:**

```java
import java.util.HashMap;
import java.util.Map;

public class ManualLru<K, V> {
    private static final class Node<K, V> {
        K key; V value; Node<K, V> prev, next;
        Node(K key, V value) { this.key = key; this.value = value; }
    }

    private final int capacity;
    private final Map<K, Node<K, V>> index = new HashMap<>();
    private final Node<K, V> head = new Node<>(null, null);   // sentinels remove all
    private final Node<K, V> tail = new Node<>(null, null);   // null checks

    public ManualLru(int capacity) {
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    public V get(K key) {
        Node<K, V> n = index.get(key);
        if (n == null) return null;
        moveToFront(n);
        return n.value;
    }

    public void put(K key, V value) {
        Node<K, V> existing = index.get(key);
        if (existing != null) {
            existing.value = value;
            moveToFront(existing);
            return;
        }
        if (index.size() == capacity) {
            Node<K, V> lru = tail.prev;
            unlink(lru);
            index.remove(lru.key);
        }
        Node<K, V> n = new Node<>(key, value);
        index.put(key, n);
        linkFront(n);
    }

    private void moveToFront(Node<K, V> n) { unlink(n); linkFront(n); }

    private void unlink(Node<K, V> n) {
        n.prev.next = n.next;
        n.next.prev = n.prev;
    }

    private void linkFront(Node<K, V> n) {
        n.next = head.next;
        n.prev = head;
        head.next.prev = n;
        head.next = n;
    }
}
```
The sentinel head/tail nodes are the detail that makes the pointer surgery clean — mention them.
</details>

### Medium 2 — Group and sort with a custom comparator
Given a `List<Employee>` (name, department, salary), produce a `Map<String, List<Employee>>` grouped by department, where each list is sorted by salary descending then name ascending, and the map iterates departments alphabetically.

<details><summary>Solution</summary>

```java
import java.util.*;
import java.util.stream.Collectors;

record Employee(String name, String dept, double salary) {}

public class GroupSort {
    public static void main(String[] args) {
        List<Employee> staff = List.of(
                new Employee("Asha", "ENG", 150_000),
                new Employee("Ravi", "ENG", 150_000),
                new Employee("Mei", "ENG", 175_000),
                new Employee("Sam", "SALES", 90_000),
                new Employee("Kai", "ADMIN", 70_000));

        Comparator<Employee> byPayThenName =
                Comparator.comparingDouble(Employee::salary).reversed()
                          .thenComparing(Employee::name);

        Map<String, List<Employee>> byDept = staff.stream()
                .collect(Collectors.groupingBy(
                        Employee::dept,
                        TreeMap::new,                       // alphabetical department order
                        Collectors.collectingAndThen(
                                Collectors.toList(),
                                list -> list.stream().sorted(byPayThenName).toList())));

        byDept.forEach((dept, list) -> {
            System.out.println(dept);
            list.forEach(e -> System.out.printf("  %-6s %,10.2f%n", e.name(), e.salary()));
        });
    }
}
```
Three things being assessed: the three-arg `groupingBy` with a map factory, `collectingAndThen` for a post-processing step, and a composed comparator with `reversed()` applied **before** `thenComparing` (applying it after would reverse the tiebreaker too — a genuine bug worth pointing out).
</details>
