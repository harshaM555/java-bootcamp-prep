# Section 07 — Methods & Recursion

## Interview Questions

### 1. Is Java pass-by-value or pass-by-reference?
**Always pass-by-value.** For reference types, the *reference* is the value being copied. So a method can mutate the object it was handed, but cannot make the caller's variable point somewhere else:
```java
void mutate(List<String> l) { l.add("x"); }      // caller sees the addition
void reassign(List<String> l) { l = new ArrayList<>(); }  // caller sees nothing
```
This is the single most commonly botched Java interview question. Say "pass-by-value, where the value of a reference variable is the reference."

### 2. What is method overloading, and how is the target chosen?
Same name, different parameter list (type, count, or order — **not** return type alone, and not just a different parameter name). Resolution happens at **compile time** in three phases: exact/widening match without boxing, then with boxing, then with varargs. That ordering explains:
```java
void f(long x) {}
void f(Integer x) {}
f(5);   // calls f(long) — widening beats boxing
```

### 3. What are varargs, and what are the rules?
`void log(String fmt, Object... args)` — a varargs parameter must be **last**, and there can be only one. It compiles to an array, so `args` is never null but may be empty. Two gotchas: passing an array works directly (`log(fmt, arr)` spreads it), and overloading a varargs method against a fixed-arity one always prefers the fixed-arity version.

### 4. Explain the call stack. What causes `StackOverflowError`?
Each method invocation pushes a **frame** holding parameters, locals, and the return address. The frame pops on return. Exceeding the thread's stack (default ~512 KB–1 MB, tunable with `-Xss`) throws `StackOverflowError` — a `VirtualMachineError`, not an exception you should catch. Causes: missing or wrong recursion base case, mutual recursion, or a `toString`/`equals` that recurses through a cyclic object graph.

### 5. Does Java optimise tail recursion?
No. The JVM has no guaranteed tail-call elimination, so deeply recursive code must be rewritten iteratively or converted to an explicit stack / trampoline. Practical depth limit is on the order of 10⁴ frames. This is why `Collections`-style algorithms in the JDK are iterative.

### 6. Recursion vs iteration — how do you choose?
Recursion when the problem is naturally self-similar and the depth is bounded by log n or small n: tree/graph traversal, divide-and-conquer (merge sort, quicksort), backtracking (permutations, N-queens), parsing. Iteration when depth can grow with input size, when you need constant space, or when the recursive version needs the same bookkeeping anyway. Every recursion needs (a) a base case, (b) progress toward it.

### 7. What is memoisation, and how does it change naive `fib`?
Caching results by argument. Naive `fib(n)` recomputes the same subproblems, giving O(2ⁿ); with a `HashMap` or array cache it becomes O(n) time / O(n) space, and bottom-up iteration gets it to O(1) space. Demonstrating this progression (naive → memoised → iterative) is a common whiteboard arc.

### 8. Can you overload on return type? Can you override with a different return type?
You cannot overload on return type alone — the compiler can't disambiguate at the call site. You *can* override with a **covariant** return type (a subtype of the original), which is how builder and `clone()` patterns stay type-safe:
```java
class Animal { Animal reproduce() {...} }
class Dog extends Animal { @Override Dog reproduce() {...} }   // legal since Java 5
```

### 9. What does `static` mean on a method? When is it wrong?
It belongs to the class, not an instance: no `this`, no access to instance state, no overriding (it can be *hidden* by a same-signature static in a subclass — resolved by the compile-time type, a classic trick question). Static is right for pure functions and factories. It's wrong when it hides mutable global state or blocks testing — static methods can't be mocked or injected without extra tooling.

### 10. What makes a method "pure", and why care?
No side effects, and output depends only on the arguments. Pure methods are trivially testable, cacheable, parallelisable and safe to call from a stream (which is why the Streams API asks lambdas to be non-interfering and stateless). Aim to concentrate impurity — I/O, mutation, clock/random access — at the edges of your code.

---

## Coding Exercises

### Easy 1 — Sum of digits, recursively
Return the sum of a non-negative int's decimal digits using recursion. Then write the iterative version.

```
sumDigits(9875) -> 29
```

<details><summary>Solution</summary>

```java
public class DigitSum {
    static int recursive(int n) {
        if (n < 10) return n;                    // base case
        return n % 10 + recursive(n / 10);       // progress: n shrinks each call
    }

    static int iterative(int n) {
        int sum = 0;
        while (n > 0) { sum += n % 10; n /= 10; }
        return sum;
    }

    public static void main(String[] args) {
        System.out.println(recursive(9875) + " " + iterative(9875));
    }
}
```
</details>

### Easy 2 — Overload resolution quiz
Write a class with `print(int)`, `print(long)`, `print(Integer)`, `print(Object)` and `print(int...)`, each printing its own name. Predict then verify what `print(5)`, `print(5L)`, `print(Integer.valueOf(5))`, `print("hi")` and `print(1, 2)` call.

<details><summary>Solution</summary>

```java
public class Overloads {
    static void print(int x)      { System.out.println("int"); }
    static void print(long x)     { System.out.println("long"); }
    static void print(Integer x)  { System.out.println("Integer"); }
    static void print(Object x)   { System.out.println("Object"); }
    static void print(int... x)   { System.out.println("varargs"); }

    public static void main(String[] args) {
        print(5);                    // int      — exact match
        print(5L);                   // long     — exact match
        print(Integer.valueOf(5));   // Integer  — exact match
        print("hi");                 // Object   — only applicable one
        print(1, 2);                 // varargs  — phase 3, last resort
    }
}
```
Remove `print(int)` and `print(5)` goes to `long` (widening, phase 1) — not `Integer` (boxing, phase 2). That ordering is the whole point of the question.
</details>

### Medium 1 — Recursive permutations
Print all permutations of a string's characters, without duplicates when the input has repeated characters.

```
"aab" -> aab, aba, baa
```

<details><summary>Solution</summary>

```java
import java.util.Arrays;

public class Permutations {
    static void permute(char[] chars, int k, java.util.List<String> out) {
        if (k == chars.length) {
            out.add(new String(chars));
            return;
        }
        boolean[] used = new boolean[128];              // dedupe at this level
        for (int i = k; i < chars.length; i++) {
            if (used[chars[i]]) continue;
            used[chars[i]] = true;
            swap(chars, k, i);
            permute(chars, k + 1, out);
            swap(chars, k, i);                          // backtrack
        }
    }

    private static void swap(char[] a, int i, int j) {
        char t = a[i]; a[i] = a[j]; a[j] = t;
    }

    public static void main(String[] args) {
        var out = new java.util.ArrayList<String>();
        permute("aab".toCharArray(), 0, out);
        System.out.println(out);      // [aab, aba, baa]
    }
}
```
Two things to narrate: the swap-recurse-**unswap** backtracking pattern, and why the per-level `used` set is what removes duplicates (sorting + skipping equal neighbours is the alternative).
</details>

### Medium 2 — Tower of Hanoi with move counting
Solve Tower of Hanoi for `n` disks, printing each move and the total count. Assert the count is 2ⁿ − 1.

```
n=3:
move disk 1: A -> C
move disk 2: A -> B
...
total moves: 7
```

<details><summary>Solution</summary>

```java
public class Hanoi {
    private static int moves = 0;

    static void solve(int n, char from, char to, char via) {
        if (n == 0) return;
        solve(n - 1, from, via, to);
        System.out.printf("move disk %d: %c -> %c%n", n, from, to);
        moves++;
        solve(n - 1, via, to, from);
    }

    public static void main(String[] args) {
        int n = 3;
        solve(n, 'A', 'C', 'B');
        System.out.println("total moves: " + moves);
        assert moves == (1 << n) - 1;
    }
}
```
The recurrence T(n) = 2·T(n−1) + 1 solves to 2ⁿ − 1 — be ready to derive that, it's the follow-up.
</details>
