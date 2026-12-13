- SQL injection UNION attack, retrieving multiple values in a single column

> ### QUESTION:  
> This lab contains a SQL injection vulnerability in the product category filter. The results from the query are returned in the application's response so you can use a UNION attack to retrieve data from other tables.
> 
> The database contains a different table called users, with columns called username and password.
>
> To solve the lab, perform a SQL injection UNION attack that retrieves all usernames and passwords, and use the information to log in as the administrator user.

> ### UNDERSTANDING:  
> - When we call for a column, the data type must match with the one in the database
> - doing ` union select usernmae, password from users --` wont work
> - see the data types the columns accepting and returning, 