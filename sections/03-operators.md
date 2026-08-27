# Section 03 — Operators & Expressions

## Interview Questions

### 1. What are the categories of Java operators?
Arithmetic (`+ - * / %`), unary (`+ - ++ -- !` `~`), relational (`< > <= >= == !=`), logical (`&& || !`), bitwise (`& | ^ ~`), shift (`<< >> >>>`), assignment (`=` and compound `+= -= *= …`), ternary conditional (`? :`), `instanceof`, and the lambda arrow / method reference (`->`, `::`) in modern Java.

### 2. `i++` vs `++i` — and what does `i = i++` do?
`i++` (postfix) evaluates to the **old** value then increments; `++i` (prefix) increments then evaluates to the new value. As a standalone statement they're identical.

`i = i++` leaves `i` unchanged: the right side evaluates to the old value, `i` is incremented, then the assignment overwrites it with the saved old value. This is deterministic in Java (unlike C's undefined behaviour), and it's still code you should never write.

### 3. Difference between `&` and `&&`?
`&&` and `||` are **short-circuiting**: the right operand isn't evaluated if the result is already known. `&` and `|` on booleans always evaluate both sides (and on integers they're bitwise). Short-circuiting is what makes null guards work:
```java
if (s != null && s.length() > 3)   // safe
if (s != null &  s.length() > 3)   // NPE when s is null
```

### 4. Explain `%` with negative operands, and what `Math.floorMod` fixes.
Java's `%` is a **remainder**, taking the sign of the dividend: `-7 % 3 == -1`. That breaks the common "wrap an index into a range" idiom. `Math.floorMod(-7, 3) == 2` gives the mathematical modulus, always non-negative for a positive divisor. Use `floorMod` for ring buffers, hash bucketing, and clock arithmetic.

### 5. `>>` vs `>>>`?
`>>` is an **arithmetic** right shift: it preserves the sign by copying the sign bit in. `>>>` is a **logical/unsigned** right shift: it always fills with zeros.
```java
-8 >> 1   // -4
-8 >>> 1  // 2147483644
```
There is no `<<<` — left shift fills with zeros either way. Also note shift distances are taken mod 32 for `int` and mod 64 for `long`: `1 << 32 == 1`.

### 6. What is integer division, and what's the classic average bug?
`/` between two integers truncates toward zero: `7 / 2 == 3`, and `1 / 2 == 0`. To get a real quotient, promote one side: `7 / 2.0`. The classic bug is `int mid = (low + high) / 2;` in binary search, which overflows for large arrays; use `low + (high - low) / 2` or `(low + high) >>> 1`.

### 7. How does operator precedence work for `+` with mixed types?
`+` is left-associative, and becomes string concatenation as soon as either operand is a `String`:
```java
System.out.println(1 + 2 + "3");   // "33"
System.out.println("1" + 2 + 3);   // "123"
System.out.println('a' + 1);       // 98  — char promotes to int
System.out.println("" + 'a' + 1);  // "a1"
```
Read left to right and track the type at each step; this is a favourite trick question.

### 8. What does the ternary operator do about types?
`cond ? a : b` computes a single result type via binary numeric promotion / lub of the branch types. That can cause surprising unboxing:
```java
Integer i = null;
int x = true ? 1 : i;      // fine
Object o = false ? 1 : i;  // NPE! both branches unbox to int, then re-box
```
Also, ternaries can be nested but shouldn't be more than one level deep — readability.

### 9. What is `instanceof`, and what does pattern matching add? (Java 16+)
`x instanceof Type` is a null-safe type test (`null instanceof anything` is `false`). Pattern matching binds the cast in one step:
```java
// old
if (o instanceof String) { String s = (String) o; ... }
// modern
if (o instanceof String s && s.length() > 2) { ... }
```
The binding variable's scope follows flow analysis, so it's available in the `&&` chain and the `if` body.

### 10. What do compound assignment operators hide?
`x += y` is `x = (T)(x + y)` — it includes an **implicit narrowing cast**:
```java
byte b = 10;
b = b + 5;   // compile error: int can't fit in byte
b += 5;      // fine — implicit cast
int i = 5;
i += 3.9;    // legal! i becomes 8
```
This is why `+=` on mixed types can silently lose data.

---

## Coding Exercises

### Easy 1 — Even/odd without `%`
Determine whether an int is even using only a bitwise operator, and print results for −4, −3, 0, 7.

<details><summary>Solution</summary>

```java
public class EvenOdd {
    static boolean isEven(int n) {
        return (n & 1) == 0;
    }

    public static void main(String[] args) {
        for (int n : new int[]{-4, -3, 0, 7}) {
            System.out.println(n + " -> " + (isEven(n) ? "even" : "odd"));
        }
    }
}
```
Note `n % 2 == 1` fails for negative odd numbers (`-3 % 2 == -1`); `(n & 1) == 0` is correct for all inputs.
</details>

### Easy 2 — Swap two ints three ways
Swap two variables (a) with a temp, (b) with arithmetic, (c) with XOR. Print each result and note which one is safe.

<details><summary>Solution</summary>

```java
public class Swap {
    public static void main(String[] args) {
        int a = 5, b = 9;

        int t = a; a = b; b = t;
        System.out.println("temp : " + a + "," + b);

        a = a + b; b = a - b; a = a - b;
        System.out.println("math : " + a + "," + b);   // overflows for large values

        a = a ^ b; b = a ^ b; a = a ^ b;
        System.out.println("xor  : " + a + "," + b);   // breaks if a and b alias the same slot
    }
}
```
Use the temp version. The clever ones are interview trivia with real failure modes.
</details>

### Medium 1 — Bit flags permission set
Model permissions READ=1, WRITE=2, EXECUTE=4, DELETE=8 as an int bitmask. Implement `grant`, `revoke`, `has`, and `describe` (returning e.g. `READ|EXECUTE`, or `NONE`).

```
int p = 0;
p = grant(p, WRITE);
p = grant(p, READ);
describe(p)          -> "READ|WRITE"
has(p, EXECUTE)      -> false
p = revoke(p, READ);
describe(p)          -> "WRITE"
```

<details><summary>Solution</summary>

```java
public class Permissions {
    static final int READ = 1, WRITE = 2, EXECUTE = 4, DELETE = 8;
    static final String[] NAMES = {"READ", "WRITE", "EXECUTE", "DELETE"};

    static int grant(int mask, int flag)  { return mask | flag; }
    static int revoke(int mask, int flag) { return mask & ~flag; }
    static boolean has(int mask, int flag) { return (mask & flag) == flag; }

    static String describe(int mask) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < NAMES.length; i++) {
            if (has(mask, 1 << i)) {
                if (sb.length() > 0) sb.append('|');
                sb.append(NAMES[i]);
            }
        }
        return sb.length() == 0 ? "NONE" : sb.toString();
    }

    public static void main(String[] args) {
        int p = grant(grant(0, WRITE), READ);
        System.out.println(describe(p));      // READ|WRITE
        System.out.println(has(p, EXECUTE));  // false
        System.out.println(describe(revoke(p, READ)));  // WRITE
    }
}
```
Follow-up worth knowing: in production you'd use `EnumSet` instead — same bitmask performance, type-safe API.
</details>

### Medium 2 — Expression tracer
Without running it, predict the output of each line below; then write the program and check. For every line you got wrong, write a one-line comment explaining the rule.

```java
System.out.println(1 + 2 + "3" + 4 + 5);
System.out.println(10 / 3 * 3);
System.out.println(10 % -3);
System.out.println(-10 % 3);
System.out.println(1 << 31);
System.out.println((byte) 200);
System.out.println('A' + 'B');
System.out.println("" + 'A' + 'B');
System.out.println(0.1 + 0.2 == 0.3);
System.out.println(Math.floorMod(-10, 3));
```

<details><summary>Solution</summary>

```
33 45      -> "3345"  : left-to-right; concat starts at the String
9          : 10/3 == 3 (truncated), then *3
1          : remainder takes the sign of the dividend (10)
-1         : same rule, dividend is -10
-2147483648: 1<<31 sets the sign bit
-56        : 200 doesn't fit in byte; low 8 bits reinterpreted as signed
131        : both chars promote to int (65 + 66)
AB         : "" forces string concat, so chars stay chars
false      : binary floating point can't represent 0.1/0.2/0.3 exactly
2          : floorMod is always non-negative for a positive divisor
```
Exact first line output: `3345`.
</details>
