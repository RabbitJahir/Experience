# SQL Injection Vulnerability Allowing Login Bypass

## 1. Lab Objective

### Question

This lab contains a SQL injection vulnerability in the login function.

**Goal:** Exploit the SQL injection vulnerability to log in to the application as the `administrator` user without knowing the administrator's password.

---

## 2. Understanding the Vulnerability

- **Attack type:** SQL injection.
- **Injection point:** Login form inputs.
- **Objective:** Manipulate the authentication query to bypass password verification.

### Initial testing approach

Before attempting an injection, identify where user input might reach the SQL query.

1. Test whether URL parameters can be manipulated.
2. Test whether the login form inputs can be manipulated.
3. Try injecting SQL syntax directly into the username and password fields.
4. Observe how the application responds.

---

## 3. Understanding the Login Query

A typical login function might execute a query similar to:

```sql
SELECT *
FROM users
WHERE username = 'INPUT_USERNAME'
AND password = 'INPUT_PASSWORD';
```

The application checks two conditions:

- The username must match.
- The password must match.

Both conditions must be true for authentication to succeed.

**Note:** This is a hypothetical query structure used to understand the vulnerability.

---

## 4. Login Bypass

### Payload

```sql
administrator' --
```

### How it works

The payload manipulates the username portion of the SQL query.

The resulting query becomes conceptually similar to:

```sql
SELECT *
FROM users
WHERE username = 'administrator' -- '
AND password = 'INPUT_PASSWORD';
```

The `--` comment syntax causes the remaining part of the SQL statement to be ignored.

Consequently:

- The username condition remains active.
- The password condition is commented out.
- The database only needs to find the administrator account.

**Result:** The application may authenticate the user as administrator without checking the password.

---


## 5. Key Takeaways

- Login forms can be SQL injection entry points.
- SQL injection can manipulate authentication logic.
- `--` comments out the remaining SQL statement.
- Authentication bypass can occur when password verification is removed from the effective query.
- Understanding the original SQL query is essential before constructing a payload.