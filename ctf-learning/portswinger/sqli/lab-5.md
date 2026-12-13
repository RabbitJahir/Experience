- SQL injection UNION attack, retrieving data from other tables
- SQL injection attack, listing the database contents on Oracle
- SQL injection attack, listing the database contents on non-Oracle databases

> ### QUESTION:  
> - This lab contains a SQL injection vulnerability in the product category filter. The results from the query are returned in the application's response so you can use a UNION attack to retrieve data from other tables.
>
> - The application has a login function, and the database contains a `table` that holds `usernames` and `passwords`. You need to determine the `name of this table` and the columns it contains, then retrieve the contents of the table to obtain the username and password of all users.
>
> - To solve the lab, log in as the administrator user.

> ### UNDERSTADNING:  
> - need to find the table names
> - the general structure `SELECT table_name FROM information_schema.tables--` (mysql)
> - `SELECT table_name FROM all_tables--` (oracle)
>   - to find all table names
> - `select column_name from information_schema.columns where table_name = 'something' --` (mysql)
> `select column_name from all_tab_columns where table_name = 'something' --` (oracle)

> `select column1, column2 from table_name --`

- find the number of columns

