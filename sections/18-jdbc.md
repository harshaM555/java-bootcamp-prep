# Section 18 — JDBC & Databases

## Interview Questions

### 1. What are the core JDBC interfaces, and what does each do?
`DriverManager`/`DataSource` → obtain a `Connection`. `Connection` → create statements, control transactions. `Statement`/`PreparedStatement`/`CallableStatement` → send SQL. `ResultSet` → cursor over rows. `ResultSetMetaData`/`DatabaseMetaData` → introspection. `SQLException` → errors, with `getSQLState()` and `getErrorCode()` for programmatic handling.

Since JDBC 4.0 there's no `Class.forName("driver")` — drivers register themselves via the `ServiceLoader` mechanism.

### 2. `Statement` vs `PreparedStatement` — why is the answer always `PreparedStatement`?
Three reasons:
1. **SQL injection immunity** — parameters are sent separately from the SQL text, so input can never be parsed as code.
2. **Performance** — the database parses and plans once, then reuses the plan across executions (and drivers can cache server-side).
3. **Type handling** — `setDate`, `setBigDecimal`, `setNull(idx, Types.VARCHAR)` handle conversion and quoting correctly.

```java
// vulnerable
stmt.executeQuery("SELECT * FROM users WHERE name = '" + name + "'");
// safe
var ps = conn.prepareStatement("SELECT * FROM users WHERE name = ?");
ps.setString(1, name);
```
Note parameter indexes are **1-based**. And `?` placeholders cannot substitute table or column names — for dynamic identifiers you must whitelist.

### 3. Explain ACID.
- **Atomicity** — all or nothing; a failed transaction leaves no partial effects.
- **Consistency** — every commit moves the DB from one valid state to another (constraints hold).
- **Isolation** — concurrent transactions don't see each other's uncommitted work (to the degree the isolation level promises).
- **Durability** — once committed, it survives a crash (write-ahead log, fsync).

### 4. What are the isolation levels and the anomalies they prevent?
| Level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| READ_UNCOMMITTED | possible | possible | possible |
| READ_COMMITTED | prevented | possible | possible |
| REPEATABLE_READ | prevented | prevented | possible |
| SERIALIZABLE | prevented | prevented | prevented |

Set with `conn.setTransactionIsolation(Connection.TRANSACTION_READ_COMMITTED)`. Defaults differ by vendor (PostgreSQL and Oracle: READ_COMMITTED; MySQL/InnoDB: REPEATABLE_READ). Higher levels cost concurrency — pick the weakest level that's actually correct for the workload.

### 5. How do you manage a transaction in JDBC?
Auto-commit is **on** by default, so every statement is its own transaction. For a multi-statement unit:
```java
conn.setAutoCommit(false);
try {
    // ... several statements ...
    conn.commit();
} catch (SQLException e) {
    conn.rollback();
    throw e;
} finally {
    conn.setAutoCommit(true);   // important when the connection is pooled
}
```
Savepoints (`conn.setSavepoint()` / `rollback(sp)`) give partial rollback within a transaction.

### 6. Why do you need a connection pool?
Opening a connection costs a TCP handshake, authentication and server-side session setup — tens of milliseconds, which dwarfs a typical query. A pool (HikariCP is the standard) keeps warm connections, bounds concurrency to protect the database, and gives you leak detection and validation. Configure `maximumPoolSize` deliberately: more connections than the DB has cores usually makes throughput *worse*.

### 7. What is the N+1 query problem?
Fetching a list (1 query), then issuing one query per row to load a related entity (N queries). 100 orders becomes 101 round trips, and network latency dominates. Fixes: a `JOIN`, a batched `WHERE id IN (...)`, or JPA's `JOIN FETCH`/`@BatchSize`. This is the most common performance bug in database-backed Java applications — expect to be asked.

### 8. How do you do batch updates, and why?
```java
conn.setAutoCommit(false);
try (var ps = conn.prepareStatement("INSERT INTO t(a,b) VALUES (?,?)")) {
    for (var row : rows) {
        ps.setString(1, row.a());
        ps.setInt(2, row.b());
        ps.addBatch();
        if (++n % 1000 == 0) ps.executeBatch();
    }
    ps.executeBatch();
}
conn.commit();
```
One round trip per batch instead of per row — typically a 10–100× improvement on inserts. Note `executeBatch` returns per-statement update counts, and on failure throws `BatchUpdateException` from which you get the counts of what did succeed.

### 9. Why must you close `ResultSet`, `Statement` and `Connection` — and in what order?
Each holds server-side and client-side resources (cursors, buffers, sockets). Leaking connections exhausts the pool and the application hangs — the classic "works in test, dies under load" bug. Use try-with-resources, which closes in reverse order automatically:
```java
try (Connection c = ds.getConnection();
     PreparedStatement ps = c.prepareStatement(SQL);
     ResultSet rs = ps.executeQuery()) { ... }
```
Closing a `Statement` closes its `ResultSet`s, and closing a `Connection` closes its statements — but relying on that cascade instead of try-with-resources is how leaks creep in.

### 10. JDBC vs JPA/Hibernate vs Spring `JdbcTemplate` — how do you choose?
**JDBC** — full control, zero magic, verbose; right for bulk/ETL work and complex hand-tuned SQL. **JdbcTemplate/JDBC Client** — removes the boilerplate and exception handling, keeps the SQL explicit; a very good default. **JPA/Hibernate** — maps an object graph, gives you dirty checking, caching and portability, at the cost of a large behavioural surface (lazy loading, `LazyInitializationException`, N+1 by default, flush timing). Rule of thumb: JPA for CRUD-shaped domain models, plain SQL for reporting and bulk operations — and know which one you're using at any moment.

### 11. What does `ResultSet.next()` actually do, and what's the cursor cost?
It advances the cursor one row and returns `false` past the end — so the idiom is `while (rs.next())`. A default `ResultSet` is `TYPE_FORWARD_ONLY` and `CONCUR_READ_ONLY`; scrollable/updatable result sets are supported by fewer drivers and are much more expensive. Also call `ps.setFetchSize(n)` for large result sets, or some drivers (notably MySQL) buffer the entire result in memory.

---

## Coding Exercises

> These run against an in-memory H2 or SQLite database so you can execute them without a server. With Maven: `com.h2database:h2:2.2.224` (test scope is fine).

### Easy 1 — Connect, create, insert, select
Connect to an in-memory H2 database, create a `users` table, insert three rows with a `PreparedStatement`, and print them back.

<details><summary>Solution</summary>

```java
import java.sql.*;

public class BasicJdbc {
    public static void main(String[] args) throws SQLException {
        String url = "jdbc:h2:mem:demo;DB_CLOSE_DELAY=-1";

        try (Connection conn = DriverManager.getConnection(url, "sa", "")) {
            try (Statement st = conn.createStatement()) {
                st.execute("""
                        CREATE TABLE users (
                          id    INT PRIMARY KEY,
                          name  VARCHAR(100) NOT NULL,
                          email VARCHAR(200) NOT NULL UNIQUE
                        )""");
            }

            try (PreparedStatement ps = conn.prepareStatement(
                    "INSERT INTO users (id, name, email) VALUES (?, ?, ?)")) {
                Object[][] rows = {
                        {1, "Asha", "asha@example.com"},
                        {2, "Ravi", "ravi@example.com"},
                        {3, "Mei",  "mei@example.com"}};
                for (Object[] r : rows) {
                    ps.setInt(1, (int) r[0]);
                    ps.setString(2, (String) r[1]);
                    ps.setString(3, (String) r[2]);
                    ps.executeUpdate();
                }
            }

            try (PreparedStatement ps = conn.prepareStatement(
                         "SELECT id, name, email FROM users ORDER BY id");
                 ResultSet rs = ps.executeQuery()) {
                while (rs.next()) {
                    System.out.printf("%d %-6s %s%n",
                            rs.getInt("id"), rs.getString("name"), rs.getString("email"));
                }
            }
        }
    }
}
```
</details>

### Easy 2 — Demonstrate SQL injection, then fix it
Write a `findByName` that concatenates user input, and show that the input `' OR '1'='1` returns every row. Then rewrite with a `PreparedStatement` and show the same input returns nothing.

<details><summary>Solution</summary>

```java
import java.sql.*;

public class InjectionDemo {
    static void vulnerable(Connection conn, String name) throws SQLException {
        String sql = "SELECT name FROM users WHERE name = '" + name + "'";
        try (Statement st = conn.createStatement(); ResultSet rs = st.executeQuery(sql)) {
            int n = 0;
            while (rs.next()) n++;
            System.out.println("vulnerable  -> " + n + " rows  [" + sql + "]");
        }
    }

    static void safe(Connection conn, String name) throws SQLException {
        try (PreparedStatement ps = conn.prepareStatement("SELECT name FROM users WHERE name = ?")) {
            ps.setString(1, name);
            try (ResultSet rs = ps.executeQuery()) {
                int n = 0;
                while (rs.next()) n++;
                System.out.println("prepared    -> " + n + " rows");
            }
        }
    }

    public static void main(String[] args) throws SQLException {
        try (Connection conn = DriverManager.getConnection("jdbc:h2:mem:inj", "sa", "")) {
            try (Statement st = conn.createStatement()) {
                st.execute("CREATE TABLE users (name VARCHAR(50))");
                st.execute("INSERT INTO users VALUES ('Asha'), ('Ravi'), ('Mei')");
            }
            String attack = "' OR '1'='1";
            vulnerable(conn, attack);   // 3 rows — the whole table
            safe(conn, attack);         // 0 rows — treated as a literal name
        }
    }
}
```
The point: the prepared version doesn't *escape* the input, it never lets it be parsed as SQL at all. Escaping by hand is a losing game (charset tricks, nested quotes, comment syntax).
</details>

### Medium 1 — Transactional transfer with rollback
Implement `transfer(from, to, amountCents)` against an `accounts` table that debits and credits atomically. Roll back on insufficient funds, and prove balances are unchanged after a failed transfer. Use a `SELECT ... FOR UPDATE` to avoid a lost update.

<details><summary>Solution</summary>

```java
import java.sql.*;

public class Transfer {
    static class InsufficientFunds extends RuntimeException {
        InsufficientFunds(String m) { super(m); }
    }

    static void transfer(Connection conn, int from, int to, long cents) throws SQLException {
        if (cents <= 0) throw new IllegalArgumentException("amount must be positive");

        boolean originalAutoCommit = conn.getAutoCommit();
        conn.setAutoCommit(false);
        try {
            long balance;
            // lock the row so a concurrent transfer can't read a stale balance
            try (PreparedStatement ps = conn.prepareStatement(
                    "SELECT balance_cents FROM accounts WHERE id = ? FOR UPDATE")) {
                ps.setInt(1, from);
                try (ResultSet rs = ps.executeQuery()) {
                    if (!rs.next()) throw new IllegalArgumentException("no account " + from);
                    balance = rs.getLong(1);
                }
            }
            if (balance < cents) {
                throw new InsufficientFunds("account " + from + " has " + balance);
            }

            try (PreparedStatement debit = conn.prepareStatement(
                         "UPDATE accounts SET balance_cents = balance_cents - ? WHERE id = ?");
                 PreparedStatement credit = conn.prepareStatement(
                         "UPDATE accounts SET balance_cents = balance_cents + ? WHERE id = ?")) {
                debit.setLong(1, cents); debit.setInt(2, from);
                credit.setLong(1, cents); credit.setInt(2, to);
                if (debit.executeUpdate() != 1 || credit.executeUpdate() != 1) {
                    throw new SQLException("unexpected update count");
                }
            }
            conn.commit();
        } catch (RuntimeException | SQLException e) {
            conn.rollback();
            throw e;
        } finally {
            conn.setAutoCommit(originalAutoCommit);   // restore before returning to the pool
        }
    }

    public static void main(String[] args) throws SQLException {
        try (Connection conn = DriverManager.getConnection("jdbc:h2:mem:bank", "sa", "")) {
            try (Statement st = conn.createStatement()) {
                st.execute("CREATE TABLE accounts (id INT PRIMARY KEY, balance_cents BIGINT NOT NULL)");
                st.execute("INSERT INTO accounts VALUES (1, 10000), (2, 500)");
            }

            transfer(conn, 1, 2, 2500);
            print(conn, "after success");

            try {
                transfer(conn, 2, 1, 999_999);
            } catch (InsufficientFunds e) {
                System.out.println("rejected: " + e.getMessage());
            }
            print(conn, "after failure (unchanged)");
        }
    }

    static void print(Connection conn, String label) throws SQLException {
        try (Statement st = conn.createStatement();
             ResultSet rs = st.executeQuery("SELECT id, balance_cents FROM accounts ORDER BY id")) {
            System.out.print(label + ": ");
            while (rs.next()) System.out.print(rs.getInt(1) + "=" + rs.getLong(2) + " ");
            System.out.println();
        }
    }
}
```
Four things being marked: `setAutoCommit(false)` + explicit `commit`/`rollback`, restoring auto-commit in `finally` (pooled connections are reused — this is a real production bug), `FOR UPDATE` to prevent the lost-update race, and checking the update counts rather than trusting them.
</details>

### Medium 2 — Generic row mapper
Write a tiny `Db` helper with `<T> List<T> query(String sql, RowMapper<T> mapper, Object... params)` that binds varargs parameters, maps rows via a functional interface, and translates `SQLException` into an unchecked `DataAccessException` with the SQL in the message. Use it to load `List<Employee>`.

<details><summary>Solution</summary>

```java
import java.sql.*;
import java.util.*;

@FunctionalInterface
interface RowMapper<T> {
    T map(ResultSet rs) throws SQLException;
}

class DataAccessException extends RuntimeException {
    DataAccessException(String message, Throwable cause) { super(message, cause); }
}

record Employee(int id, String name, double salary) {}

public class Db {
    private final String url, user, pass;

    Db(String url, String user, String pass) {
        this.url = url; this.user = user; this.pass = pass;
    }

    <T> List<T> query(String sql, RowMapper<T> mapper, Object... params) {
        try (Connection conn = DriverManager.getConnection(url, user, pass);
             PreparedStatement ps = conn.prepareStatement(sql)) {
            for (int i = 0; i < params.length; i++) {
                ps.setObject(i + 1, params[i]);        // 1-based!
            }
            try (ResultSet rs = ps.executeQuery()) {
                List<T> out = new ArrayList<>();
                while (rs.next()) out.add(mapper.map(rs));
                return out;
            }
        } catch (SQLException e) {
            throw new DataAccessException("query failed [" + sql + "]", e);
        }
    }

    int update(String sql, Object... params) {
        try (Connection conn = DriverManager.getConnection(url, user, pass);
             PreparedStatement ps = conn.prepareStatement(sql)) {
            for (int i = 0; i < params.length; i++) ps.setObject(i + 1, params[i]);
            return ps.executeUpdate();
        } catch (SQLException e) {
            throw new DataAccessException("update failed [" + sql + "]", e);
        }
    }

    public static void main(String[] args) {
        Db db = new Db("jdbc:h2:mem:mapper;DB_CLOSE_DELAY=-1", "sa", "");
        db.update("CREATE TABLE emp (id INT PRIMARY KEY, name VARCHAR(50), salary DOUBLE)");
        db.update("INSERT INTO emp VALUES (?,?,?)", 1, "Asha", 150000.0);
        db.update("INSERT INTO emp VALUES (?,?,?)", 2, "Ravi", 120000.0);

        RowMapper<Employee> toEmployee = rs ->
                new Employee(rs.getInt("id"), rs.getString("name"), rs.getDouble("salary"));

        List<Employee> rich = db.query(
                "SELECT id, name, salary FROM emp WHERE salary > ? ORDER BY salary DESC",
                toEmployee, 130000.0);
        rich.forEach(System.out::println);

        try {
            db.query("SELECT * FROM nope", toEmployee);
        } catch (DataAccessException e) {
            System.out.println("caught: " + e.getMessage() + " / cause=" +
                    e.getCause().getClass().getSimpleName());
        }
    }
}
```
This is `JdbcTemplate` in 30 lines — building it is the fastest way to understand what the framework is doing for you. Points: the `RowMapper` functional interface whose method **declares `SQLException`** (so the lambda can throw it), 1-based parameter indexes, exception translation that preserves the cause, and try-with-resources closing all three resources in reverse order.

Real caveat: `DriverManager.getConnection` per call is wrong in production — inject a pooled `DataSource` instead.
</details>
