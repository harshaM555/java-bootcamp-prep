# Section 04 — Control Flow

## Interview Questions

### 1. `if-else` chain vs `switch` — when do you pick which?
`switch` when you're testing **one variable against constants** — it reads better, and for dense `int`/`enum` cases the compiler emits a `tableswitch` (O(1) jump table) rather than a chain of comparisons (`lookupswitch` for sparse values). `if-else` when the conditions are ranges, involve multiple variables, or call methods. Modern `switch` expressions with patterns (Java 21) blur the line — they can now test types and deconstruct records.

### 2. Which types can a `switch` operate on?
`byte`, `short`, `char`, `int` and their wrappers, `String` (Java 7+), and `enum`. Not `long`, `float`, `double`, or `boolean`. With pattern matching (Java 21) you can switch on any reference type. Case labels must be compile-time constants (or patterns), and must be unique.

### 3. What is switch fall-through, and when is it useful?
Without `break`, execution continues into the next case's statements. It's the #1 source of switch bugs, but deliberately useful for grouping:
```java
switch (day) {
    case SAT: case SUN:
        weekend();
        break;
    default:
        weekday();
}
```
Arrow-form `switch` (Java 14+) has no fall-through at all, which is why it's now the default style:
```java
String kind = switch (day) {
    case SAT, SUN -> "weekend";
    default -> "weekday";
};
```

### 4. `while` vs `do-while` vs `for` vs for-each?
- `for` — you know the iteration count or need an index; the counter's scope is confined to the loop.
- `while` — condition-driven, may run zero times.
- `do-while` — the body always runs **at least once** (menu prompts, retry-then-check).
- for-each (`for (T x : coll)`) — read-only traversal of an array or `Iterable`; no index, and you cannot structurally modify the collection inside it (you get `ConcurrentModificationException`).

### 5. `break` vs `continue` vs labelled break?
`break` exits the innermost loop or `switch`; `continue` skips to the next iteration. A **label** lets you target an outer loop:
```java
outer:
for (int i = 0; i < rows; i++) {
    for (int j = 0; j < cols; j++) {
        if (grid[i][j] == target) break outer;
    }
}
```
Labels are Java's only legitimate goto-like construct. Preferred alternative: extract the nested loop into a method and `return`.

### 6. What is a `ConcurrentModificationException` and how do you avoid it?
Thrown by a collection's iterator when the collection's `modCount` changes underneath it — including from the same single thread:
```java
for (String s : list) if (s.isEmpty()) list.remove(s);   // CME
```
Fixes: `Iterator.remove()`, `list.removeIf(String::isEmpty)`, iterate a copy, or use a concurrent collection (`CopyOnWriteArrayList`) if the pattern is genuinely concurrent. It's fail-**fast**, not a guarantee — never rely on it for correctness.

### 7. Is an infinite loop always a bug? How do you write one intentionally?
No — event loops, servers and pollers are intentionally infinite. Write `while (true)` or `for (;;)` (identical bytecode) with an explicit exit condition inside, and make sure the thread is interruptible:
```java
while (!Thread.currentThread().isInterrupted()) { ... }
```
An accidental infinite loop usually means a counter that isn't advanced, or a floating-point equality condition.

### 8. What is the scope of a variable declared in a `for` header?
Limited to the loop, including the condition and update clauses. `for (int i = 0; ...)` — `i` is invisible after the loop. If you need the final value afterwards, declare it before the loop. Each iteration of an *enhanced* for loop creates a fresh variable, which is why for-each variables can be captured by lambdas but classic `for` counters cannot.

### 9. What does a `switch` expression require that a `switch` statement does not?
**Exhaustiveness.** A switch *expression* must produce a value for every possible input, so it needs a `default` — unless it's over an `enum` and covers every constant, or over a sealed type covering every permitted subtype. Use `yield` when an arrow case needs a block:
```java
int len = switch (size) {
    case SMALL -> 1;
    case LARGE -> { log("big"); yield 10; }
};
```

### 10. How do you loop over a `Map`?
```java
for (Map.Entry<String, Integer> e : map.entrySet()) {   // best: one lookup per pair
    e.getKey(); e.getValue();
}
map.forEach((k, v) -> ...);                              // Java 8+, concise
for (String k : map.keySet()) map.get(k);                 // worst: double hashing
```

---

## Coding Exercises

### Easy 1 — FizzBuzz
Print 1 to 100, replacing multiples of 3 with `Fizz`, of 5 with `Buzz`, and of both with `FizzBuzz`.

<details><summary>Solution</summary>

```java
public class FizzBuzz {
    public static void main(String[] args) {
        for (int i = 1; i <= 100; i++) {
            StringBuilder sb = new StringBuilder();
            if (i % 3 == 0) sb.append("Fizz");
            if (i % 5 == 0) sb.append("Buzz");
            System.out.println(sb.length() == 0 ? String.valueOf(i) : sb);
        }
    }
}
```
The builder version scales to a fourth rule without touching existing branches; the nested-if version doesn't. Interviewers notice.
</details>

### Easy 2 — Multiplication table
Print a formatted 1–9 multiplication table with aligned columns and a header row.

```
    1  2  3  4  5  6  7  8  9
1|  1  2  3  4  5  6  7  8  9
2|  2  4  6  8 10 12 14 16 18
...
```

<details><summary>Solution</summary>

```java
public class TimesTable {
    public static void main(String[] args) {
        System.out.print("  ");
        for (int c = 1; c <= 9; c++) System.out.printf("%3d", c);
        System.out.println();
        for (int r = 1; r <= 9; r++) {
            System.out.printf("%d|", r);
            for (int c = 1; c <= 9; c++) System.out.printf("%3d", r * c);
            System.out.println();
        }
    }
}
```
</details>

### Medium 1 — Number guessing game
The program picks a random number in 1–100 and reads guesses from `Scanner`. Print `higher`/`lower`, count attempts, reject non-numeric input without crashing, allow `q` to quit, and cap at 7 attempts.

<details><summary>Solution</summary>

```java
import java.util.Random;
import java.util.Scanner;

public class GuessGame {
    public static void main(String[] args) {
        int secret = new Random().nextInt(100) + 1;
        Scanner in = new Scanner(System.in);
        int attempts = 0;
        final int MAX = 7;

        while (attempts < MAX) {
            System.out.print("Guess (1-100, q to quit): ");
            String line = in.nextLine().strip();
            if (line.equalsIgnoreCase("q")) {
                System.out.println("Bye. It was " + secret);
                return;
            }
            int guess;
            try {
                guess = Integer.parseInt(line);
            } catch (NumberFormatException e) {
                System.out.println("Not a number, try again.");
                continue;                        // doesn't burn an attempt
            }
            attempts++;
            if (guess == secret) {
                System.out.println("Correct in " + attempts + " attempts!");
                return;
            }
            System.out.println(guess < secret ? "higher" : "lower");
        }
        System.out.println("Out of attempts. It was " + secret);
    }
}
```
Note `continue` before `attempts++` — deciding whether bad input costs an attempt is exactly the kind of spec question worth asking aloud in an interview.
</details>

### Medium 2 — Pattern printer
Given `n`, print a diamond of asterisks. For `n = 4`:

```
   *
  ***
 *****
*******
 *****
  ***
   *
```

<details><summary>Solution</summary>

```java
public class Diamond {
    static void print(int n) {
        for (int row = 1; row <= n; row++) rowOf(n, row);
        for (int row = n - 1; row >= 1; row--) rowOf(n, row);
    }

    private static void rowOf(int n, int row) {
        System.out.println(" ".repeat(n - row) + "*".repeat(2 * row - 1));
    }

    public static void main(String[] args) {
        print(4);
    }
}
```
`String.repeat` is Java 11+. Pre-11, use nested loops — and be ready to write that version, since interviewers sometimes ban library helpers.
</details>
