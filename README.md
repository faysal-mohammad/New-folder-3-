# Java JDBC · Oracle CRUD exercise

A small console exercise in [Main.java](./Main.java) that uses JDBC to read and change records in a local Oracle XE database. It demonstrates how Java methods map to SQL statements and how parameter positions work in a prepared statement.

> [!WARNING]
> Use a disposable practice database with synthetic data only. As written, `main()` lists the rows and then calls `delete(3)`. Comment out the delete call before running a read-only demonstration. The exercise includes hard-coded local connection settings and prints a password column. Never use real credentials or personal data in this example.

## Code map

| Method | Operation |
| --- | --- |
| `create` | Bind four values to an INSERT statement |
| `getAll` | Iterate over a result set |
| `getUser` | Look up one record by ID |
| `update` | Bind the new value and the target ID separately |
| `delete` | Delete the row with a matching ID |

## Local setup

1. Use a JDK, a compatible Oracle JDBC driver and a disposable Oracle XE schema.
2. Create the sample table below and populate it with fictitious values. Check the connection settings in `Main.java` and keep any local credentials outside version control.
3. Add the JDBC driver to the classpath. Select the demonstration calls in `main()` before running the class.

```sql
CREATE TABLE users (
    id       NUMBER PRIMARY KEY,
    name     VARCHAR2(100),
    password VARCHAR2(100),
    gender   VARCHAR2(30)
);
```

## Further practice

Use try-with-resources to close connections, statements and result sets. Select only the columns needed for display, and separate database configuration from the query methods.
