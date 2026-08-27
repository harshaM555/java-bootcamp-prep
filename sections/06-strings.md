# Section 06 — Strings

## Interview Questions

### 1. Why is `String` immutable, and what does that buy you?
`String` wraps a `private final byte[]` (a `char[]` before Java 9's compact strings) that is never exposed or mutated. Benefits: safe sharing across threads with no synchronisation, a cacheable `hashCode` (making strings excellent map keys), the string pool (interning), and security — a validated path or SQL fragment can't be mutated between check and use. The cost is that every "modification" allocates a new object.

### 2. What is the string pool, and what does `intern()` do?
String **literals** are interned automatically: identical literals in a program refer to the same object in a JVM-wide pool (in the heap since Java 7).
```java
String a = "hello";
String b = "hello";
String c = new String("hello");
a == b            // true  — same pooled object
a == c            // false — new String forces a fresh object
a == c.intern()   // true  — intern returns the pooled instance
```
`intern()` is rarely worth calling explicitly; it trades CPU for deduplicated memory and can be a bottleneck at scale.

### 3. `==` vs `.equals()` for strings — why does `==` sometimes work?
`==` compares references, `.equals` compares contents. `==` appears to work for literals because of pooling, and for small compile-time-constant expressions the compiler folds (`"he" + "llo"` is a constant, pooled). Anything computed at runtime is a new object. Use `.equals` always; `Objects.equals(a, b)` if either might be null.

### 4. `String` vs `StringBuilder` vs `StringBuffer`?
| | Mutable | Thread-safe | Use for |
|---|---|---|---|
| `String` | No | Yes (immutable) | values, keys, APIs |
| `StringBuilder` | Yes | No | building strings in a loop |
| `StringBuffer` | Yes | Yes (synchronised) | legacy; almost never needed |

Concatenating in a loop with `+` is O(n²) because each iteration copies the whole string:
```java
String s = "";
for (String w : words) s += w;                  // O(n²), n allocations
StringBuilder sb = new StringBuilder();
for (String w : words) sb.append(w);            // O(n)
```
A single-expression `a + b + c` is fine — the compiler turns it into one builder (or `StringConcatFactory` in Java 9+).

### 5. Explain the `equals`/`hashCode` contract using `String`.
Equal strings must have equal hash codes, and `String.hashCode` is `s[0]*31^(n-1) + s[1]*31^(n-2) + …`, cached in a field after first computation (0 means "not yet computed", which is why `""` recomputes every time — harmlessly). Break the contract and `HashMap` lookups silently fail: you'd store a value under one hash and look for it under another.

### 6. What do `substring`, `split`, `trim` and `strip` actually do?
- `substring(a, b)` — Java 7+ **copies** the range (pre-7 it shared the backing array, which caused memory leaks when you kept a small substring of a huge string).
- `split(regex)` — takes a **regex**, not a literal. `split(".")` returns an empty array; you need `split("\\.")`. Trailing empty strings are removed unless you pass a negative limit.
- `trim()` — removes chars `<= U+0020` only (ASCII-era).
- `strip()` — Java 11+, Unicode-aware (`Character.isWhitespace`). Prefer it.

### 7. How do you compare strings ignoring case, and what's the locale trap?
`equalsIgnoreCase` for equality; `compareToIgnoreCase` for ordering. The trap is `toUpperCase()`/`toLowerCase()` without a locale: in Turkish, lowercase `I` is `ı` (dotless), so `"TITLE".toLowerCase()` becomes `"tıtle"` on a Turkish default locale and your comparison fails. For case-insensitive logic use `toLowerCase(Locale.ROOT)` or `equalsIgnoreCase`.

### 8. What is a text block? (Java 15+)
A multi-line string literal delimited by `"""`, with incidental leading whitespace stripped automatically:
```java
String json = """
    {
      "name": "Asha"
    }""";
```
No escaping of `"`, no `\n` concatenation. `\` at end of line suppresses the newline; `\s` preserves a trailing space.

### 9. How do you format strings?
`String.format("%,.2f", x)` / `System.out.printf` (C-style, positional, `%n` for the platform newline), or `"x = %d".formatted(x)` (Java 15+). `MessageFormat` for i18n with named argument reordering. Since Java 5, `printf` is checked at runtime only — a mismatched conversion throws `IllegalFormatConversionException`, so format strings deserve tests.

### 10. What's the difference between `chars()`, `codePoints()` and `length()` for non-ASCII text?
`length()` returns the number of **UTF-16 code units**, not characters. An emoji or a rare CJK glyph is a surrogate pair: `"😀".length() == 2`. `chars()` streams code units; `codePoints()` streams actual Unicode code points. For anything user-facing (truncation, reversal, character counting) use `codePoints()` — or `BreakIterator` if you need grapheme clusters.

---

## Coding Exercises

### Easy 1 — Palindrome check
Return whether a string is a palindrome, ignoring case, spaces and punctuation.

```
"A man, a plan, a canal: Panama" -> true
"hello" -> false
```

<details><summary>Solution</summary>

```java
public class Palindrome {
    static boolean isPalindrome(String s) {
        int i = 0, j = s.length() - 1;
        while (i < j) {
            while (i < j && !Character.isLetterOrDigit(s.charAt(i))) i++;
            while (i < j && !Character.isLetterOrDigit(s.charAt(j))) j--;
            if (Character.toLowerCase(s.charAt(i)) != Character.toLowerCase(s.charAt(j))) {
                return false;
            }
            i++; j--;
        }
        return true;
    }

    public static void main(String[] args) {
        System.out.println(isPalindrome("A man, a plan, a canal: Panama"));
        System.out.println(isPalindrome("hello"));
    }
}
```
Two pointers, O(1) space. The `replaceAll("[^a-z0-9]", "")` version is shorter but allocates and only handles ASCII.
</details>

### Easy 2 — Count vowels and consonants
Given a sentence, print the count of vowels, consonants, digits and other characters.

<details><summary>Solution</summary>

```java
public class CharCount {
    public static void main(String[] args) {
        String s = "Java 21 rocks!";
        int vowels = 0, consonants = 0, digits = 0, other = 0;
        for (char c : s.toLowerCase().toCharArray()) {
            if (Character.isLetter(c)) {
                if ("aeiou".indexOf(c) >= 0) vowels++;
                else consonants++;
            } else if (Character.isDigit(c)) {
                digits++;
            } else {
                other++;
            }
        }
        System.out.printf("vowels=%d consonants=%d digits=%d other=%d%n",
                vowels, consonants, digits, other);
    }
}
```
</details>

### Medium 1 — Word frequency counter
Given a paragraph, print each distinct word (case-insensitive, punctuation stripped) with its count, sorted by count descending then alphabetically.

```
"the cat the hat. The CAT!"  ->
the: 3
cat: 2
hat: 1
```

<details><summary>Solution</summary>

```java
import java.util.Comparator;
import java.util.LinkedHashMap;
import java.util.Map;

public class WordFreq {
    public static void main(String[] args) {
        String text = "the cat the hat. The CAT!";

        Map<String, Integer> counts = new java.util.HashMap<>();
        for (String token : text.toLowerCase(java.util.Locale.ROOT).split("\\W+")) {
            if (!token.isEmpty()) counts.merge(token, 1, Integer::sum);
        }

        Map<String, Integer> sorted = counts.entrySet().stream()
                .sorted(Comparator.<Map.Entry<String, Integer>>comparingInt(Map.Entry::getValue)
                        .reversed()
                        .thenComparing(Map.Entry::getKey))
                .collect(java.util.stream.Collectors.toMap(
                        Map.Entry::getKey, Map.Entry::getValue,
                        (a, b) -> a, LinkedHashMap::new));

        sorted.forEach((w, c) -> System.out.println(w + ": " + c));
    }
}
```
Two things interviewers look for: `merge` instead of `containsKey`+`get`+`put`, and `LinkedHashMap` in `toMap` so the sort order survives collection.
</details>

### Medium 2 — Anagram grouping
Given `String[] words`, group anagrams together and print each group. Do it in O(n · k log k), where k is the average word length.

```
["eat","tea","tan","ate","nat","bat"]
-> [eat, tea, ate]
   [tan, nat]
   [bat]
```

<details><summary>Solution</summary>

```java
import java.util.*;

public class AnagramGroups {
    static Collection<List<String>> group(String[] words) {
        Map<String, List<String>> byKey = new LinkedHashMap<>();
        for (String w : words) {
            char[] chars = w.toCharArray();
            Arrays.sort(chars);
            byKey.computeIfAbsent(new String(chars), k -> new ArrayList<>()).add(w);
        }
        return byKey.values();
    }

    public static void main(String[] args) {
        group(new String[]{"eat", "tea", "tan", "ate", "nat", "bat"})
                .forEach(System.out::println);
    }
}
```
Follow-up they will ask: can you do better than sorting each word? Yes — a 26-length count array rendered as a key gives O(n·k), at the cost of a uglier key and an ASCII-only assumption.
</details>
