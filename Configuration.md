### Users Table

Here’s the SQL query to create the `Users` table with the specified columns:

```Mysql
CREATE TABLE Users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(255) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    date_joined TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

```

Explanation:

- `user_id` is the primary key and will auto-increment.
- `username` and `email` are both unique fields, meaning no two records can have the same value in these columns.
- `password_hash` stores the hashed password.
- `date_joined` automatically records the timestamp when the user is created with a default value of `CURRENT_TIMESTAMP`.