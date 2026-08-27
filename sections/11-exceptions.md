# Section 11 — Exception Handling

## Interview Questions

### 1. Draw the exception hierarchy.
```
Throwable
├── Error            (unchecked) — OutOfMemoryError, StackOverflowError, NoClassDefFoundError
└── Exception        (checked)
    ├── IOException, SQLException, InterruptedException, ...
    └── RuntimeException (unchecked)
        ├── NullPointerException, IllegalArgumentException, IllegalStateException
        ├── IndexOutOfBoundsException, ClassCastException, NumberFormatException
        └── ConcurrentModificationException, ArithmeticException, ...
```
"Unchecked" = `Error` + `RuntimeException` and their subclasses. Everything else is checked.

### 2. Checked vs unchecked — when do you use each?
**Checked** for recoverable conditions the caller can reasonably be expected to handle (file missing, network timeout, constraint violation). The compiler forces `catch` or `throws`, which documents the failure mode in the signature.
**Unchecked** for programming errors and violated preconditions (null argument, bad index, illegal state). The caller's fix is to change the code, not to catch.

In practice many modern frameworks (Spring, Hibernate) wrap everything in unchecked exceptions, because checked exceptions compose badly with lambdas and generics and encourage `catch (Exception e) {}`.

### 3. What is `try-with-resources`, and what does it fix?
Automatic, correctly-ordered closing of anything implementing `AutoCloseable`:
```java
try (var in = Files.newBufferedReader(path);
     var out = Files.newBufferedWriter(other)) {
    ...
}   // closed in REVERSE order, even on exception
```
It fixes two real bugs in hand-written `finally`: forgetting to close, and an exception thrown by `close()` **masking** the original exception. With try-with-resources the close exception is attached as a *suppressed* exception (`e.getSuppressed()`) and the original propagates. Java 9+ lets you use an effectively-final variable declared outside the parentheses.

### 4. Can `finally` be skipped? Can it change the return value?
Skipped only by `System.exit()`, a JVM crash, an infinite loop, or the thread being killed. It runs even when `try` returns or throws.

And yes, a `return` in `finally` **discards** the `try` block's return value or exception:
```java
int f() {
    try { return 1; }
    finally { return 2; }   // returns 2, swallows everything
}
```
Never put `return`, `break` or `continue` in a `finally` — most linters flag it.

### 5. What is exception chaining, and why does it matter?
Wrapping a low-level cause in a higher-level exception while preserving the stack trace:
```java
try {
    jdbc.query(...);
} catch (SQLException e) {
    throw new AccountLoadException("could not load account " + id, e);   // cause preserved
}
```
Without the cause you lose the root diagnosis — `getCause()` chains show up as "Caused by:" in the printed trace. Losing the cause is the single most common logging mistake in Java code.

### 6. Multi-catch and rethrow — what are the rules?
```java
try { ... }
catch (IOException | SQLException e) { log(e); throw e; }
```
Multi-catch (Java 7+): alternatives cannot be in a subclass relationship with each other, and `e` is implicitly `final`. **Precise rethrow** means the compiler knows `e` can only be one of those types, so `throws IOException, SQLException` on the method is enough — you don't have to declare `Exception`.

Catch order matters: a subclass catch must come before its superclass, otherwise it's unreachable code (a compile error).

### 7. How do you write a custom exception properly?
```java
public class InsufficientFundsException extends RuntimeException {
    private final long shortfallCents;

    public InsufficientFundsException(long shortfallCents) {
        super("short by " + shortfallCents + " cents");
        this.shortfallCents = shortfallCents;
    }
    public long shortfallCents() { return shortfallCents; }
}
```
Rules: extend `RuntimeException` (unchecked) or `Exception` (checked) deliberately; provide a `(String, Throwable)` constructor so callers can chain; carry structured data as fields rather than forcing callers to parse the message; name it `...Exception`.

### 8. What are the anti-patterns in exception handling?
- **Swallowing**: `catch (Exception e) {}` — silent failure, unfindable bug.
- **Catching `Throwable`/`Error`** — you can't meaningfully recover from `OutOfMemoryError`.
- **Using exceptions for control flow** — they're expensive (stack trace capture) and hide intent.
- **Logging *and* rethrowing** — duplicate stack traces in the log; do one or the other.
- **`catch (NullPointerException e)`** — fix the null instead.
- **Throwing from `finally`** — masks the real exception.

### 9. What does the JVM do with an uncaught exception?
It unwinds the stack looking for a handler; finding none, it hands the exception to the thread's `UncaughtExceptionHandler` (default: print the stack trace to `System.err`) and terminates **that thread**. The JVM exits only if it was the last non-daemon thread. In a thread pool, a task's uncaught exception is captured in its `Future` and is silently invisible until you call `get()` — a classic production trap.

### 10. What are helpful NullPointerException messages? (Java 14+)
Enabled by default since Java 15, the JVM reports exactly which reference was null:
```
Cannot invoke "String.length()" because the return value of
"java.util.Map.get(Object)" is null
```
This removes most of the need to break up chained calls just to locate a null. Still: prefer `Objects.requireNonNull` at boundaries and `Optional` in return types over relying on the message.

### 11. What is the performance cost of an exception?
Creating it — specifically `fillInStackTrace()` — is the expensive part, roughly microseconds and proportional to stack depth. Throwing/catching itself is cheap. Hence: never use exceptions in a hot loop, and if you truly need a control-flow signal, use a singleton exception with the stack trace disabled (`super(msg, cause, false, false)`).

---

## Coding Exercises

### Easy 1 — Safe divider
Write `divide(int a, int b)` that returns the quotient, catching `ArithmeticException` and returning `0` with a printed warning. Then show why `a / 0.0` behaves differently.

<details><summary>Solution</summary>

```java
public class SafeDivide {
    static int divide(int a, int b) {
        try {
            return a / b;
        } catch (ArithmeticException e) {
            System.out.println("warning: " + e.getMessage() + " — returning 0");
            return 0;
        }
    }

    public static void main(String[] args) {
        System.out.println(divide(10, 2));    // 5
        System.out.println(divide(10, 0));    // warning: / by zero — returning 0
        System.out.println(10 / 0.0);         // Infinity — no exception!
        System.out.println(0.0 / 0.0);        // NaN
    }
}
```
Integer division by zero throws; floating-point division by zero follows IEEE-754 and yields `Infinity`/`NaN`. That contrast is the interview follow-up.
</details>

### Easy 2 — Custom checked exception
Define `checked AgeValidationException` and `validateAge(int)` which throws it for ages outside 0–130. Call it from `main` and handle it, printing the message and the invalid value.

<details><summary>Solution</summary>

```java
class AgeValidationException extends Exception {
    private final int invalidAge;

    AgeValidationException(int invalidAge) {
        super("age out of range: " + invalidAge);
        this.invalidAge = invalidAge;
    }
    int invalidAge() { return invalidAge; }
}

public class AgeCheck {
    static void validateAge(int age) throws AgeValidationException {
        if (age < 0 || age > 130) throw new AgeValidationException(age);
        System.out.println("age " + age + " ok");
    }

    public static void main(String[] args) {
        for (int age : new int[]{35, -1, 200}) {
            try {
                validateAge(age);
            } catch (AgeValidationException e) {
                System.out.println("rejected: " + e.getMessage() + " (value=" + e.invalidAge() + ")");
            }
        }
    }
}
```
</details>

### Medium 1 — Retry with backoff
Write `<T> T retry(Callable<T> task, int maxAttempts, long baseDelayMs)` that retries on any exception with exponential backoff, and on final failure throws a `RetryExhaustedException` whose cause is the **last** failure and which has all earlier failures attached as suppressed exceptions. Respect interruption.

<details><summary>Solution</summary>

```java
import java.util.concurrent.Callable;

class RetryExhaustedException extends RuntimeException {
    RetryExhaustedException(String message, Throwable cause) { super(message, cause); }
}

public class Retry {
    static <T> T retry(Callable<T> task, int maxAttempts, long baseDelayMs) {
        Throwable last = null;
        for (int attempt = 1; attempt <= maxAttempts; attempt++) {
            try {
                return task.call();
            } catch (Exception e) {
                if (last != null) e.addSuppressed(last);   // keep the earlier failures
                last = e;
                if (attempt == maxAttempts) break;
                try {
                    Thread.sleep(baseDelayMs * (1L << (attempt - 1)));   // 1x, 2x, 4x...
                } catch (InterruptedException ie) {
                    Thread.currentThread().interrupt();    // restore the flag!
                    throw new RetryExhaustedException("interrupted during backoff", ie);
                }
            }
        }
        throw new RetryExhaustedException("failed after " + maxAttempts + " attempts", last);
    }

    public static void main(String[] args) {
        int[] calls = {0};
        String result = retry(() -> {
            if (++calls[0] < 3) throw new IllegalStateException("attempt " + calls[0] + " failed");
            return "ok on attempt " + calls[0];
        }, 5, 10);
        System.out.println(result);
    }
}
```
The two details interviewers actually probe: **restoring the interrupt flag** after catching `InterruptedException`, and preserving the cause chain rather than throwing a bare "retry failed".
</details>

### Medium 2 — Resource closing order and suppression
Write two `AutoCloseable` classes that log open/close and can be configured to throw on `close()`. Use them in a single `try-with-resources` where the body also throws, and print the propagated exception plus its suppressed exceptions — proving the close order and which exception wins.

<details><summary>Solution</summary>

```java
class Noisy implements AutoCloseable {
    private final String name;
    private final boolean failOnClose;

    Noisy(String name, boolean failOnClose) {
        this.name = name;
        this.failOnClose = failOnClose;
        System.out.println("open  " + name);
    }

    @Override public void close() {
        System.out.println("close " + name);
        if (failOnClose) throw new IllegalStateException("close failed: " + name);
    }
}

public class Suppression {
    public static void main(String[] args) {
        try (Noisy first = new Noisy("A", true);
             Noisy second = new Noisy("B", true)) {
            throw new RuntimeException("body failed");
        } catch (RuntimeException e) {
            System.out.println("caught: " + e.getMessage());
            for (Throwable s : e.getSuppressed()) {
                System.out.println("  suppressed: " + s.getMessage());
            }
        }
    }
}
```
Output:
```
open  A
open  B
close B
close A
caught: body failed
  suppressed: close failed: B
  suppressed: close failed: A
```
The three facts proved: resources close in **reverse** order of declaration, the **body's** exception is the one that propagates, and close-time failures are preserved as suppressed rather than lost. Hand-written `finally` blocks get all three wrong.
</details>
