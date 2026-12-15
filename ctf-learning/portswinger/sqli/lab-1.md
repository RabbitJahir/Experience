# SQL Injection in WHERE Clause Allowing Retrieval of Hidden Data

## 1. Lab Objective

This lab contains a SQL injection vulnerability in the product category filter.

When a user selects a category, the application executes a SQL query similar to:

```sql
SELECT * FROM products WHERE category = 'Gifts' AND released = 1;
```

The query retrieves products belonging to the selected category, but only those marked as released (`released = 1`).

**Goal:** Exploit the SQL injection vulnerability to make the application display one or more unreleased products.

---

## 2. Understanding the Vulnerability

- **Injection type:** In-band SQL injection.
- **Injection point:** Product category filter.
- **Important concepts:** SQL logic, operator precedence, and comment syntax.
- We need to understand the original SQL query before constructing an injection payload.

### Original SQL query

```sql
SELECT *
FROM products
WHERE category = 'Gifts'
AND released = 1;
```

### Understanding the filtering logic

The `WHERE` clause has two conditions:

1. `category = 'Gifts'` — Only retrieve products belonging to the Gifts category.
2. `released = 1` — Only retrieve products that have been released.

Since our objective is to retrieve unreleased products, we need to bypass the existing filtering logic.

---

## 3. Initial Approach: Targeting Unreleased Products

One approach is to modify the category condition while keeping the release condition.

**Example payload:**

```sql
any_product' AND released = 0--
```

This attempts to retrieve unreleased products belonging to the specified category.

However, this approach is restrictive because it still depends on knowing or specifying a valid product category.

---

## 4. Alternative Approach: Bypassing the WHERE Clause

Instead of targeting a specific category, we can manipulate the SQL logic using the `OR` operator.

### Modified SQL query

```sql
SELECT *
FROM products
WHERE category = '' OR 1=1 -- ';
```

### Understanding the logic

The original condition:

```sql
WHERE category = 'Gifts' AND released = 1
```

After injection, the effective condition becomes:

```sql
WHERE category = '' OR 1=1
```

- `category = ''` — Usually false for products with non-empty categories.
- `OR` — Returns true if either condition is true.
- `1=1` — Always evaluates to true.
- `--` — Comments out the remaining part of the SQL query.

Since `1=1` is always true, the overall `WHERE` condition evaluates to true for every row.

**Result:** The application can retrieve all products, including unreleased products.

---

## 5. Testing Through Burp Suite

The following URL-encoded payload can be used in the category parameter:

```text
'+OR+1=1--+
```

### URL encoding notes

- `+` represents a space when decoding form-style URL parameters.
- `--` starts an SQL single-line comment in the relevant SQL dialect.
- `OR 1=1` creates an always-true condition.

### Key takeaway

The important concept is not simply removing the `released = 1` condition.

It is manipulating the entire `WHERE` clause so that its filtering condition becomes **always true**, allowing both released and unreleased products to be retrieved.