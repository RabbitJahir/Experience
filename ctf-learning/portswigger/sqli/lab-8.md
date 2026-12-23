# Blind SQL Injection with Conditional Responses

## 1. Lab Objective

This lab contains a blind SQL injection vulnerability. The application uses a tracking cookie for analytics and executes a SQL query containing the submitted cookie value.

The results of the SQL query are not returned, and no database error messages are displayed.

However, the application includes a **Welcome back** message if the SQL query returns any rows.

The database contains another table called `users`, with two columns and `username` and `password`

**Goal:** Exploit the blind SQL injection vulnerability to retrieve the administrator's password and log in as the administrator.

---

## 2. Understanding the Vulnerability

- **Injection type:** Blind SQL injection.
- **Technique:** Boolean-based blind SQL injection.
- **Injection point:** `TrackingId` cookie.
- **Observable behavior:** Welcome back message.
- **Information retrieval:** Testing SQL conditions and observing the application's response.

### Initial observations

- When first visiting the website, there is no Welcome back message.
- The application uses a tracking cookie to identify returning visitors.
- The Welcome back message appears when the tracking query returns at least one row.

This gives us an opportunity to manipulate the SQL query and observe whether the application displays the message.

---

## 3. Understanding Cookies

A **cookie** is a small piece of data stored by the browser on the user's device and sent to the website with subsequent requests.

Cookies can serve different purposes, including:

- Session management and authentication.
- User preferences.
- Analytics and visitor tracking.

In this lab, the application uses a `TrackingId` cookie for analytics.

Since the application uses the cookie value inside a SQL query, it becomes a potential injection point.

---

## 4. Testing the Injection Point

The first step is to determine whether the cookie value can interfere with the SQL query.

We can start by injecting a single quotation mark (`'`).

```text
TrackingId=12321'
```

A quotation mark can terminate an existing SQL string, potentially changing the structure of the query.

---

## 5. Testing Boolean Conditions

The application displays a Welcome back message when the tracking query returns at least one row.

We can use this behavior to test whether injected SQL conditions evaluate to TRUE or FALSE.

### Payload 1: Always-true condition

```sql
12321' AND 1=1--
```

### Payload 2: Always-false condition

```sql
12321' AND 1=2--
```

### Understanding the logic

If the application responds differently to these two payloads, we have evidence of a Boolean-based SQL injection vulnerability.

**Important:** The response difference is our source of information. We are not directly viewing the database query results.

---

## 6. Identifying the Database Type

Once the injection is confirmed, we can investigate which database management system is being used.

Different databases support different functions and syntax.

For example, we can use the `VERSION()` function and `SUBSTRING()` to test database-specific behavior.

### Example payload

```sql
12321' AND SUBSTRING(VERSION(),1,1)='8'--
```

### Understanding the payload

- `VERSION()`: Retrieves database version information.
- `SUBSTRING()`: Extracts a portion of a string.
- `1,1`: Extracts one character starting from the first position.
- `='8'`: Checks whether that character is `8`.
- `AND`: Combines the condition with the original query.

If the first character of the version string is `8`, the condition evaluates to TRUE.

### Example version strings

| Database | Example version information |
|---|---|
| PostgreSQL | PostgreSQL 16.4 |
| MySQL | 8.0.40 |
| Oracle | Oracle Database 19c |


---

## 7. Checking Whether the Administrator Exists

The database contains a `users` table.

We can use a subquery to check whether an administrator account exists.

### Payload

```sql
' AND (
    SELECT username
    FROM users
    WHERE username = 'administrator'
) = 'administrator'--
```

### Understanding the logic

1. The subquery searches the `users` table.
2. It looks for a row where the username is `administrator`.
3. If the username exists, the subquery returns `administrator`.
4. The outer condition compares the returned value with `administrator`.

**Expected behavior:**

- If the administrator exists, the condition evaluates to TRUE.
- If the administrator does not exist, the condition does not evaluate to TRUE.

The Welcome back message tells us whether the condition succeeded.

---

## 8. Determining the Password Length

After confirming the administrator account exists, we can determine the password length.

For this, we use SQL's `LENGTH()` function.

### Payload

```sql
' AND (
    SELECT LENGTH(password)
    FROM users
    WHERE username = 'administrator'
) = 20--
```

### Understanding the logic

- `LENGTH(password)`: Returns the number of characters in the password.
- `WHERE username = 'administrator'`: Selects the administrator's password.
- `= 20`: Tests whether the password contains exactly 20 characters.

By changing the number and observing the Welcome back message, we can determine the correct password length.

---

## 9. Key Concepts Learned

| Concept | Purpose |
|---|---|
| Blind SQL injection | Extracting information without directly viewing query results |
| Boolean-based SQLi | Using TRUE/FALSE conditions to infer information |
| Tracking cookie | Identifies the injection point |
| `AND` | Combines SQL conditions |
| `SUBSTRING()` | Extracts characters from a string |
| `VERSION()` | Retrieves database version information |
| `LENGTH()` | Determines string length |
| Subquery | Retrieves information from another query |
| Response validation | Uses application behavior to identify TRUE/FALSE conditions |

### Key Takeaway

In Boolean-based blind SQL injection, the application does not reveal database query results or error messages.

Instead, we manipulate SQL conditions and observe changes in the application's normal response.

In this lab, the **Welcome back** message acts as a Boolean indicator:

- Message appears = condition is TRUE.
- Message does not appear = condition is FALSE.

By repeatedly testing conditions, we can gradually extract information such as usernames, password lengths, and individual password characters.