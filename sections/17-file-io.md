# Section 17 — File I/O & NIO.2

## Interview Questions

### 1. Byte streams vs character streams — what's the distinction?
`InputStream`/`OutputStream` move **bytes** (images, serialized data, any binary format). `Reader`/`Writer` move **characters**, applying a charset. The bridges are `InputStreamReader` and `OutputStreamWriter`. Using a byte stream for text (or the wrong charset) is how you get mojibake; using a character stream for binary corrupts it.

### 2. Why must you specify a charset?
Because the platform default varies by OS and locale, so the same code produces different bytes on your laptop and in production. Always pass it explicitly:
```java
Files.readString(path, StandardCharsets.UTF_8);
new InputStreamReader(in, StandardCharsets.UTF_8);
```
Java 18+ made UTF-8 the default for most APIs (JEP 400), which helps, but explicit is still correct — and required for older targets.

### 3. What do buffered streams do, and why do they matter so much?
They add an in-memory buffer (default 8 KB) so one syscall serves many small reads/writes. Reading a 1 MB file one byte at a time is ~1,000,000 syscalls unbuffered and ~128 buffered. `BufferedReader` also adds `readLine()`; `BufferedWriter` adds `newLine()`. Always wrap a raw file stream, and remember buffered writers must be **flushed or closed** or you lose the tail of your data.

### 4. `File` vs `Path` — why did NIO.2 replace `java.io.File`?
`java.io.File` has terrible error reporting (`delete()` returns `false` with no reason), no symlink support, no filesystem metadata, no atomic operations, and no directory-change watching. `java.nio.file.Path` + `Files` (Java 7+) fixes all of that: meaningful exceptions, `copy`/`move` with `ATOMIC_MOVE` and `REPLACE_EXISTING`, symlink options, file attributes, `WatchService`, and `Files.walk`. Use NIO.2 for all new code; `File.toPath()` bridges legacy APIs.

### 5. What are the most useful `Files` methods?
```java
Files.readString(p) / writeString(p, s, options)      // Java 11+
Files.readAllLines(p) / Files.lines(p)                 // lines() is lazy — CLOSE the stream
Files.newBufferedReader(p) / newBufferedWriter(p)
Files.copy / move / delete / deleteIfExists
Files.exists / isDirectory / size / getLastModifiedTime
Files.createDirectories(p)                             // mkdir -p, no error if present
Files.walk(p, depth) / Files.find / Files.list         // all return streams to close
Files.createTempFile / probeContentType
```
`Files.lines` in a try-with-resources is the standard way to process a large file lazily without loading it into memory.

### 6. How do you read a large file without exhausting memory?
Stream it line by line — never `readAllBytes` on an untrusted or large file:
```java
try (Stream<String> lines = Files.lines(path, StandardCharsets.UTF_8)) {
    long errors = lines.filter(l -> l.contains("ERROR")).count();
}
```
For binary, read into a reused `byte[]` buffer, or memory-map with `FileChannel.map` for random access to a huge file.

### 7. What is serialization, and why is it considered a mistake?
`Serializable` + `ObjectOutputStream` converts an object graph to bytes. Problems: **deserializing untrusted data is remote code execution** (gadget chains — it's the root of a large share of Java CVEs), the serialized form becomes a permanent part of your API, it bypasses constructors so invariants aren't checked, it breaks encapsulation, and versioning is fragile. *Effective Java* Item 85: "avoid Java serialization". Use JSON/Protobuf/Avro instead. If you must, use `serialVersionUID`, `transient` for secrets, `readObject` validation, and a serialization filter (`ObjectInputFilter`, Java 9+).

### 8. What does `transient` do?
Excludes a field from serialization; it comes back as the type's default (`null`/`0`) on deserialization. Use it for caches, derived values, passwords, and non-serializable references. `static` fields are excluded automatically since they belong to the class, not the instance.

### 9. How do you handle file paths portably?
Never concatenate with `"/"` or `"\\"`. Use `Path.of("dir", "sub", "file.txt")` or `dir.resolve("file.txt")`, and `File.separator` only when you must produce a display string. Also: `Path.normalize()` to collapse `..`, and **always** validate that a user-supplied path stays inside your base directory (`base.resolve(input).normalize().startsWith(base)`) — otherwise you have a path-traversal vulnerability.

### 10. What's the difference between `Files.walk` and `Files.walkFileTree`?
`Files.walk` returns a lazy `Stream<Path>` — concise, but a single `IOException` mid-traversal aborts the whole stream with `UncheckedIOException`. `Files.walkFileTree` takes a `FileVisitor` and gives you per-file error handling (`visitFileFailed`), pre/post directory hooks, and the ability to prune subtrees (`SKIP_SUBTREE`). Use `walk` for simple scans, `walkFileTree` when you need robustness (e.g. recursive delete, which must delete children in `postVisitDirectory`).

---

## Coding Exercises

### Easy 1 — Write then read a text file
Write three lines to a file with explicit UTF-8, read them back, and print them with line numbers. Use try-with-resources and NIO.2.

<details><summary>Solution</summary>

```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.*;
import java.util.List;

public class WriteRead {
    public static void main(String[] args) throws IOException {
        Path path = Path.of(System.getProperty("java.io.tmpdir"), "demo.txt");

        Files.write(path, List.of("first line", "second line", "third line"),
                StandardCharsets.UTF_8,
                StandardOpenOption.CREATE, StandardOpenOption.TRUNCATE_EXISTING);

        try (var lines = Files.lines(path, StandardCharsets.UTF_8)) {
            int[] n = {0};
            lines.forEach(l -> System.out.printf("%d: %s%n", ++n[0], l));
        }
        Files.deleteIfExists(path);
    }
}
```
`Files.lines` returns a stream holding an open file handle — the try-with-resources is not optional, or you leak descriptors.
</details>

### Easy 2 — Copy a file with a progress report
Copy a file in 8 KB chunks using buffered streams, printing the percentage complete. Fail cleanly if the source doesn't exist.

<details><summary>Solution</summary>

```java
import java.io.*;
import java.nio.file.*;

public class CopyWithProgress {
    static void copy(Path src, Path dst) throws IOException {
        if (!Files.exists(src)) throw new NoSuchFileException(src.toString());
        long total = Files.size(src), done = 0;

        try (InputStream in = new BufferedInputStream(Files.newInputStream(src));
             OutputStream out = new BufferedOutputStream(Files.newOutputStream(dst,
                     StandardOpenOption.CREATE, StandardOpenOption.TRUNCATE_EXISTING))) {
            byte[] buf = new byte[8192];
            int read;
            while ((read = in.read(buf)) != -1) {
                out.write(buf, 0, read);
                done += read;
                System.out.printf("\r%.1f%%", total == 0 ? 100.0 : 100.0 * done / total);
            }
        }
        System.out.println("\ncopied " + done + " bytes");
    }

    public static void main(String[] args) throws IOException {
        Path src = Files.createTempFile("src", ".bin");
        Files.write(src, new byte[100_000]);
        copy(src, Path.of(src.getParent().toString(), "copy.bin"));
    }
}
```
Note `out.write(buf, 0, read)` — not `out.write(buf)`, which would write the whole 8 KB buffer including stale bytes on the final partial read. That's the bug this exercise exists to teach.
</details>

### Medium 1 — Directory tree analyser
Walk a directory recursively and report: total file count, total size, the 5 largest files, and a count per file extension. Skip directories you can't read rather than aborting.

<details><summary>Solution</summary>

```java
import java.io.IOException;
import java.nio.file.*;
import java.nio.file.attribute.BasicFileAttributes;
import java.util.*;

public class TreeAnalyser {
    public static void main(String[] args) throws IOException {
        Path root = Path.of(args.length > 0 ? args[0] : ".");

        Map<String, Integer> byExt = new TreeMap<>();
        List<Path> files = new ArrayList<>();
        long[] totals = {0, 0};   // [count, bytes]

        Files.walkFileTree(root, new SimpleFileVisitor<>() {
            @Override public FileVisitResult visitFile(Path file, BasicFileAttributes attrs) {
                totals[0]++;
                totals[1] += attrs.size();
                files.add(file);
                String name = file.getFileName().toString();
                int dot = name.lastIndexOf('.');
                String ext = dot > 0 ? name.substring(dot + 1).toLowerCase(Locale.ROOT) : "(none)";
                byExt.merge(ext, 1, Integer::sum);
                return FileVisitResult.CONTINUE;
            }

            @Override public FileVisitResult visitFileFailed(Path file, IOException e) {
                System.err.println("skipped: " + file + " (" + e.getClass().getSimpleName() + ")");
                return FileVisitResult.CONTINUE;      // keep going instead of aborting
            }
        });

        System.out.printf("files=%d totalBytes=%,d%n", totals[0], totals[1]);

        System.out.println("largest:");
        files.stream()
             .sorted(Comparator.comparingLong((Path p) -> p.toFile().length()).reversed())
             .limit(5)
             .forEach(p -> System.out.printf("  %,12d  %s%n", p.toFile().length(), p));

        System.out.println("by extension: " + byExt);
    }
}
```
The `visitFileFailed` override returning `CONTINUE` is the whole reason to choose `walkFileTree` over `Files.walk` here — on a real filesystem you *will* hit a permission-denied directory.
</details>

### Medium 2 — CSV to records with error reporting
Read a CSV (`id,name,email,salary`), parse each row into a record, and produce both a list of valid records and a list of `(lineNumber, reason)` failures. Handle a missing file, a bad header, wrong column count, and unparseable numbers — without aborting on the first bad row.

<details><summary>Solution</summary>

```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.*;
import java.util.*;

record Employee(int id, String name, String email, double salary) {}
record ParseError(int line, String reason) {}
record ParseResult(List<Employee> valid, List<ParseError> errors) {}

public class CsvLoader {
    private static final String EXPECTED_HEADER = "id,name,email,salary";

    static ParseResult load(Path path) throws IOException {
        List<Employee> valid = new ArrayList<>();
        List<ParseError> errors = new ArrayList<>();

        List<String> lines = Files.readAllLines(path, StandardCharsets.UTF_8);
        if (lines.isEmpty() || !lines.get(0).strip().equalsIgnoreCase(EXPECTED_HEADER)) {
            throw new IllegalArgumentException("expected header: " + EXPECTED_HEADER);
        }

        for (int i = 1; i < lines.size(); i++) {
            int lineNo = i + 1;
            String line = lines.get(i).strip();
            if (line.isEmpty()) continue;

            String[] cols = line.split(",", -1);      // -1 keeps trailing empty fields
            if (cols.length != 4) {
                errors.add(new ParseError(lineNo, "expected 4 columns, got " + cols.length));
                continue;
            }
            try {
                int id = Integer.parseInt(cols[0].strip());
                String name = cols[1].strip();
                String email = cols[2].strip();
                double salary = Double.parseDouble(cols[3].strip());
                if (name.isEmpty()) throw new IllegalArgumentException("name is blank");
                if (!email.contains("@")) throw new IllegalArgumentException("invalid email: " + email);
                if (salary < 0) throw new IllegalArgumentException("negative salary");
                valid.add(new Employee(id, name, email, salary));
            } catch (NumberFormatException e) {
                errors.add(new ParseError(lineNo, "bad number: " + e.getMessage()));
            } catch (IllegalArgumentException e) {
                errors.add(new ParseError(lineNo, e.getMessage()));
            }
        }
        return new ParseResult(valid, errors);
    }

    public static void main(String[] args) throws IOException {
        Path csv = Files.createTempFile("staff", ".csv");
        Files.writeString(csv, """
                id,name,email,salary
                1,Asha,asha@example.com,150000
                2,Ravi,ravi-at-example.com,120000
                3,Mei,mei@example.com,notanumber
                4,,kai@example.com,90000
                5,Kai,kai@example.com
                """, StandardCharsets.UTF_8);

        ParseResult result = load(csv);
        result.valid().forEach(System.out::println);
        result.errors().forEach(e -> System.out.println("line " + e.line() + ": " + e.reason()));
        Files.deleteIfExists(csv);
    }
}
```
Design point to state: returning **both** collections (rather than throwing on the first bad row) is what production ingestion code does — you want to report all 400 bad rows in one pass, not one per run. And `split(",", -1)` versus plain `split(",")` is a real bug source: the default drops trailing empty fields, so line 5 would look like it had 3 columns either way but a row ending in `,,` would silently pass.

Caveat worth mentioning: this is a naive CSV parser. Quoted fields containing commas or newlines need a real parser (Apache Commons CSV, OpenCSV) — say so before someone ships it.
</details>
