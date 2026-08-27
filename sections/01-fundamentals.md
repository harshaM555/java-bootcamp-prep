# Section 01 — Java Fundamentals & Environment

## Interview Questions

### 1. What is the difference between JDK, JRE and JVM?
**JVM** (Java Virtual Machine) is the abstract machine that executes bytecode — platform-specific, and responsible for class loading, verification, JIT compilation and garbage collection.
**JRE** = JVM + core class libraries (`java.lang`, `java.util`, …). Enough to *run* a program, not to compile one.
**JDK** = JRE + development tools (`javac`, `jar`, `javadoc`, `jdb`, `jshell`).

Since Java 11 a standalone JRE is no longer shipped; you build a trimmed runtime with `jlink` instead.

### 2. What does "write once, run anywhere" actually mean?
`javac` compiles source to **bytecode** (`.class`) — not machine code, but instructions for the JVM. Any platform with a compliant JVM runs that same bytecode. Portability lives in the bytecode + JVM contract, not in the source. The JVM itself is *not* portable: there is a separate JVM build per OS/architecture.

### 3. Walk through what happens between `javac Main.java` and output on screen.
1. `javac` parses, type-checks, and compiles to `Main.class`.
2. `java Main` starts the JVM; the **class loader** loads `Main.class` (bootstrap → platform → application loader).
3. The **bytecode verifier** checks the bytecode is safe (stack discipline, no illegal casts).
4. Static initialisers run, then the JVM invokes `public static void main(String[])`.
5. The **interpreter** executes bytecode; hot methods are compiled to native code by the **JIT** (C1/C2).

### 4. Why is `main` declared `public static void main(String[] args)`?
- `public` — the JVM calls it from outside the class.
- `static` — it must be callable without an instance (nothing has been constructed yet).
- `void` — exit status goes through `System.exit`, not a return value.
- `String[] args` — command-line arguments.

The parameter *name* is free, and `String... args` is legal (varargs compiles to an array). Anything else gives "Main method not found in class".

### 5. Can a Java file contain more than one class? What are the rules?
Yes:
- At most **one `public`** top-level type per file.
- If there is a public type, the file name must match it exactly, case-sensitively.
- Any number of package-private top-level classes may share the file.
- `javac` emits one `.class` file per class, including nested and anonymous ones (`Outer$Inner.class`, `Outer$1.class`).

### 6. What is a package, and what problem does it solve?
A namespace and the unit of access control. It prevents name collisions (`java.util.List` vs `java.awt.List`), maps to a directory structure, and defines the package-private visibility boundary. The `package` statement must be the first non-comment line. Convention is reverse domain: `com.hexagon.billing.invoice`.

### 7. Is Java compiled or interpreted?
Both. Source → bytecode is **compilation** (ahead of time). Bytecode → execution starts **interpreted**, and the JIT compiles hot paths to native code at runtime using runtime profiles — optimisations a pure AOT compiler cannot make. That's why the JVM is often faster than naive AOT on long-running workloads but slower to start.

### 8. `System.out.println` vs `System.err` vs a logger?
`System.out` is buffered stdout; `System.err` is unbuffered stderr, so error output isn't lost on a crash or reordered behind buffered output. Both are `PrintStream` and both swallow `IOException`. Production code uses a logging facade (SLF4J + Logback/Log4j2) for levels, structured output, per-package config, and near-zero cost when a level is disabled. `System.out.println` in production code is a code-review flag.

### 9. What is `CLASSPATH`, and how does the module path differ?
`CLASSPATH` is the ordered list of directories/JARs the application class loader searches. Set it with `-cp` (which overrides the environment variable — always prefer the flag). The **module path** (`--module-path`, Java 9+) additionally enforces `requires`/`exports` from `module-info.java`, giving reliable configuration and strong encapsulation instead of the flat, collision-prone classpath.

### 10. What is `jshell` and when is it useful?
The JDK's REPL (Java 9+). Evaluate expressions and statements immediately — no class, no `main`, no compile step. Good for checking API behaviour, integer-overflow experiments, or validating a regex without creating a project.

---

## Coding Exercises

### Easy 1 — Command-line greeter
Print `Hello, <name>!` for each command-line argument. With no arguments, print `Hello, World!`.

```
$ java Greeter Asha Ravi
Hello, Asha!
Hello, Ravi!
$ java Greeter
Hello, World!
```

<details><summary>Solution</summary>

```java
public class Greeter {
    public static void main(String[] args) {
        if (args.length == 0) {
            System.out.println("Hello, World!");
            return;
        }
        for (String name : args) {
            System.out.println("Hello, " + name + "!");
        }
    }
}
```
</details>

### Easy 2 — Environment report
Print the JVM version, OS name, and available processor count, one per line.

```
Java version: 21.0.2
OS: Windows 11
Processors: 12
```

<details><summary>Solution</summary>

```java
public class EnvReport {
    public static void main(String[] args) {
        System.out.println("Java version: " + System.getProperty("java.version"));
        System.out.println("OS: " + System.getProperty("os.name"));
        System.out.println("Processors: " + Runtime.getRuntime().availableProcessors());
    }
}
```
</details>

### Medium 1 — Argument parser
Parse `--key=value` flags and bare positional arguments. Print flags sorted by key, then positionals in order. A token starting with `--` but containing no `=` is a boolean flag with value `true`.

```
$ java Args --port=8080 build --verbose --env=prod deploy
flags:
  env=prod
  port=8080
  verbose=true
positional:
  build
  deploy
```

<details><summary>Solution</summary>

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

public class Args {
    public static void main(String[] args) {
        Map<String, String> flags = new TreeMap<>();
        List<String> positional = new ArrayList<>();

        for (String arg : args) {
            if (arg.startsWith("--")) {
                String body = arg.substring(2);
                int eq = body.indexOf('=');
                if (eq >= 0) {
                    flags.put(body.substring(0, eq), body.substring(eq + 1));
                } else {
                    flags.put(body, "true");
                }
            } else {
                positional.add(arg);
            }
        }

        System.out.println("flags:");
        flags.forEach((k, v) -> System.out.println("  " + k + "=" + v));
        System.out.println("positional:");
        positional.forEach(p -> System.out.println("  " + p));
    }
}
```
</details>

### Medium 2 — Exit codes and stderr
Take exactly two integer arguments and print their integer quotient. Wrong argument count: usage message to **stderr**, exit code 2. Non-integer argument: exit 3. Division by zero: exit 4. Only the success path writes to stdout.

```
$ java Divide 10 3
3
$ java Divide 10 0 ; echo $?
error: division by zero
4
```

<details><summary>Solution</summary>

```java
public class Divide {
    public static void main(String[] args) {
        if (args.length != 2) {
            System.err.println("usage: Divide <a> <b>");
            System.exit(2);
        }
        int a = 0, b = 0;
        try {
            a = Integer.parseInt(args[0]);
            b = Integer.parseInt(args[1]);
        } catch (NumberFormatException e) {
            System.err.println("error: not an integer: " + e.getMessage());
            System.exit(3);
        }
        if (b == 0) {
            System.err.println("error: division by zero");
            System.exit(4);
        }
        System.out.println(a / b);
    }
}
```
`System.exit` never returns, but the compiler's definite-assignment analysis doesn't know that — hence the initialisers on `a`/`b`. Worth understanding, it comes up in code review.
</details>
