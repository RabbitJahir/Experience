# Blind SQL Injection with Time Delays

## 1. Lab Objective

This lab contains a **blind SQL injection** vulnerability. The application uses a tracking cookie for analytics and executes a SQL query containing the submitted cookie value.

The results of the SQL query are not returned, and the application does not respond differently depending on whether the query returns rows or produces an error.

However, because the query is executed **synchronously**, we can trigger conditional time delays to infer information about the database.

**Goal:** Exploit the SQL injection vulnerability to cause a 10-second delay.

---

## 2. Understanding the Vulnerability

- **time-based blind SQL injection**.
- The injection point is the `TrackingId` cookie.
- The application executes a SQL query using the cookie's value.
- Query results and database errors are not reflected in the response.
- Since execution is synchronous, response time can be used as an indicator of successful injection.

### Initial SQL query (hypothesis)

Based on the lab description, the application might execute a query similar to:

```sql
SELECT track_id
FROM track_table
WHERE TrackingId = 'aita';
```

### Approach

1. Identify the `TrackingId` cookie as the injection point.
2. Understand the surrounding SQL query structure.
3. Attempt to break out of the existing string context.
4. Test database-specific time-delay functions.
5. Observe response times to identify a successful payload.
6. Trigger the required 10-second delay.

---

## 3. PostgreSQL Time-Delay Experiments

Two payload variations to investigate:

**Payload 1 — Using a subquery:**

```sql
' || (SELECT pg_sleep(5))--
```

**Payload 2 — Direct function call:**

```sql
' || pg_sleep(5)--
```

---

## 4. Conditional Time Delays

SQL provides conditional expressions that allow a query to execute different operations depending on a condition.

### CASE expression

```sql
SELECT
    CASE
        WHEN (condition) THEN result_if_true
        ELSE result_if_false
    END;
```

This can be useful in time-based blind SQLi because a time-delay function can be conditionally executed depending on whether a particular condition is true.

---

## 5. Key Takeaway

In time-based blind SQLi, we do not rely on visible query results or error messages.

Instead, we use **response-time differences** to determine whether a database condition is true or whether a time-delay function was successfully executed.