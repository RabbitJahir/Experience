# SQL Injection UNION Attack: Determining the Number of Columns

## 1. Lab Objective

### Question

This lab contains a SQL injection vulnerability in the product category filter.

The results of the SQL query are returned in the application's response, allowing us to use a **UNION attack** to retrieve data from other tables.

Before constructing a UNION attack, we must determine how many columns the original SQL query returns.

**Goal:** Determine the number of columns returned by the original query by performing a UNION attack that returns an additional row containing NULL values.

---

## 2. Understanding the Vulnerability

### Key observations

- **Attack type:** In-band SQL injection.
- **Technique:** UNION-based SQL injection.
- **Injection point:** Product category filter.
- **Objective:** Determine the number of columns returned by the original query.

### Why do we need to know the number of columns?

The SQL `UNION` operator combines the results of two or more SELECT statements.

However, there are two important rules:

1. Both SELECT statements must return the same number of columns.
2. Corresponding columns must have compatible data types.

For example, if the original query returns three columns, our injected query must also return three columns.

```sql
SELECT column1, column2, column3
FROM products

UNION

SELECT NULL, NULL, NULL;
```

If the number of columns does not match, the database returns an error.

Therefore, determining the column count is an essential first step.

---

## 3. Method One: Using ORDER BY

The `ORDER BY` clause sorts query results based on the specified column position.

We can use this behavior to determine the number of columns in the original query.

### Example payloads

```sql
' ORDER BY 1--
```

```sql
' ORDER BY 2--
```

```sql
' ORDER BY 3--
```

Continue incrementing the number until the application returns an error.

### Understanding the logic

- `ORDER BY 1` sorts by the first column.
- `ORDER BY 2` sorts by the second column.
- `ORDER BY 3` sorts by the third column.

As long as the specified column exists, the query should execute successfully.

If we attempt to sort by a column position that does not exist, the database produces an error.

### Example

Suppose:

| Payload | Result |
|---|---|
| `ORDER BY 1` | Success |
| `ORDER BY 2` | Success |
| `ORDER BY 3` | Success |
| `ORDER BY 4` | Error |

**Conclusion:** The original query returns three columns.

---

## 4. Method Two: Using UNION SELECT NULL

Another approach is to inject a UNION query containing NULL values.

We gradually increase the number of NULL values until the UNION query executes successfully.

### Example payloads

```sql
' UNION SELECT NULL--
```

```sql
' UNION SELECT NULL, NULL--
```

```sql
' UNION SELECT NULL, NULL, NULL--
```

### Understanding the logic

Each NULL represents one column in the injected SELECT statement.

For example:

```sql
UNION SELECT NULL, NULL--
```

Returns two columns.

If the original query returns three columns, this attempt fails because the column counts do not match.

We continue adding NULL values until the number matches.

### Oracle-specific consideration

Oracle requires a `FROM` clause in a SELECT statement.

It provides a special one-row table called `DUAL`, which can be used for this purpose.

Example:

```sql
' UNION SELECT NULL, NULL FROM DUAL--
```

For databases that do not require a `FROM` clause for this type of SELECT statement, the DUAL table is unnecessary.

---

## 5. Comparing Both Methods

| Method | How it works | What we observe |
|---|---|---|
| `ORDER BY` | Attempts to sort using different column positions | Errors when the column index exceeds the available columns |
| `UNION SELECT NULL` | Attempts to combine queries with different column counts | Succeeds when the column counts match |

Both techniques can be used to determine the number of columns in the original query.

---

## 6. Key Concepts Learned

| Concept | Purpose |
|---|---|
| `UNION` | Combines results from multiple SELECT statements |
| Column enumeration | Determines the number of columns in a query |
| `ORDER BY` | Sorts results using column positions |
| `NULL` | Provides a placeholder value for testing column compatibility |
| `DUAL` | Oracle's special one-row table |
| Column count | Number of columns returned by a SELECT statement |

### Key Takeaway

Before performing a UNION-based SQL injection attack, we must determine the number of columns returned by the original query.

Two common approaches are:

1. Incrementing the column position in `ORDER BY`.
2. Incrementing the number of NULL values in `UNION SELECT`.

Once the correct column count is identified, we can move on to determining compatible data types and retrieving information from other database tables.