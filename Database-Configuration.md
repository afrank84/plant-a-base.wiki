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

### `Plants` Table

```sql
CREATE TABLE Plants (
    plant_id INT AUTO_INCREMENT PRIMARY KEY,
    parent VARCHAR(255) NOT NULL,
    variety VARCHAR(255) NOT NULL,
    type VARCHAR(255),
    dtg VARCHAR(255),
    dth VARCHAR(255),
    img_seed_filename VARCHAR(255),
    img_plant_filename VARCHAR(255),
    img_flower_filename VARCHAR(255),
    img_fruit_yield VARCHAR(255),
    img_customer_filename VARCHAR(255),
    seed_spacing VARCHAR(255),
    row_spacing VARCHAR(255),
    depth_to_sow VARCHAR(255),
    notes_directions TEXT,
    growing_season_1 VARCHAR(255),
    growing_season_2 VARCHAR(255),
    growing_season_3 VARCHAR(255),
    growing_season_4 VARCHAR(255),
    growing_season_5 VARCHAR(255),
    growing_season_6 VARCHAR(255),
    growing_season_7 VARCHAR(255),
    growing_season_8 VARCHAR(255),
    growing_season_9 VARCHAR(255),
    growing_season_10 VARCHAR(255),
    growing_season_11 VARCHAR(255),
    growing_season_12 VARCHAR(255),
    growing_season_13 VARCHAR(255),
    seed_link VARCHAR(255)
);

```

### `User_Plants` Table (To connect users with the plants they grow)

```sql
CREATE TABLE User_Plants (
    user_plant_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    plant_id INT NOT NULL,
    date_planted DATE,
    current_status VARCHAR(50),
    FOREIGN KEY (user_id) REFERENCES Users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (plant_id) REFERENCES Plants(plant_id) ON DELETE CASCADE
);
```

### `Records` Table (For user logs on plant care and progress)

```sql
CREATE TABLE Records (
    record_id INT AUTO_INCREMENT PRIMARY KEY,
    user_plant_id INT NOT NULL,
    record_date DATE NOT NULL,
    notes TEXT,
    temperature DECIMAL(5, 2),
    weather_conditions VARCHAR(50),
    growth_stage VARCHAR(50),
    FOREIGN KEY (user_plant_id) REFERENCES User_Plants(user_plant_id) ON DELETE CASCADE
);
```

### `Gardening_Tasks` Table (For optional task scheduling and reminders)

```sql
CREATE TABLE Gardening_Tasks (
    task_id INT AUTO_INCREMENT PRIMARY KEY,
    user_plant_id INT NOT NULL,
    task_name VARCHAR(255),
    due_date DATE,
    is_completed BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (user_plant_id) REFERENCES User_Plants(user_plant_id) ON DELETE CASCADE
);
```

### `Images` Table (Optional, for storing user-uploaded plant photos)

```sql
CREATE TABLE Images (
    image_id INT AUTO_INCREMENT PRIMARY KEY,
    user_plant_id INT NOT NULL,
    image_url VARCHAR(255),
    upload_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_plant_id) REFERENCES User_Plants(user_plant_id) ON DELETE CASCADE
);
```

### `Zones` Table (For hardiness zone details)

```sql
CREATE TABLE Zones (
    zone_id INT AUTO_INCREMENT PRIMARY KEY,
    zone VARCHAR(10) NOT NULL,
    average_min_temp DECIMAL(5, 2),
    average_max_temp DECIMAL(5, 2)
);
```

### `Weather_Logs` Table (Optional, for storing daily weather logs based on location)

```sql
CREATE TABLE Weather_Logs (
    weather_log_id INT AUTO_INCREMENT PRIMARY KEY,
    date_logged DATE NOT NULL,
    zone_id INT NOT NULL,
    temperature DECIMAL(5, 2),
    rainfall DECIMAL(5, 2),
    humidity DECIMAL(5, 2),
    FOREIGN KEY (zone_id) REFERENCES Zones(zone_id) ON DELETE CASCADE
);
```

### Explanation:
- Each table has a primary key (`AUTO_INCREMENT`) for unique identification.
- Foreign keys are set up to establish relationships:
  - `User_Plants` connects users and plants with `user_id` and `plant_id` foreign keys.
  - `Records`, `Gardening_Tasks`, and `Images` tables reference the `User_Plants` table with `user_plant_id`.
  - `Weather_Logs` links to the `Zones` table via `zone_id`.
- `ON DELETE CASCADE` ensures that deleting a record in a parent table deletes associated records in child tables.