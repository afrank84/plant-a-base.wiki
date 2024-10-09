### 1. **Users Table**

- **user_id** (Primary Key, Auto-increment)
- **username** (Unique)
- **email** (Unique)
- **password_hash**
- **date_joined**

### 2. **Plants Table**

- **plant_id** (Primary Key, Auto-increment)
- **plant_name** (e.g., Tomato, Snow Peas)
- **scientific_name**
- **plant_type** (e.g., Vegetable, Herb, Fruit)
- **zone** (Hardiness zone, e.g., 9b)
- **growth_season** (e.g., Spring, Fall)
- **sun_requirements** (e.g., Full Sun, Partial Sun)
- **watering_needs** (e.g., Low, Medium, High)
- **soil_type** (e.g., Sandy, Loamy, Clay)

### 3. **User_Plants Table** (to connect users with the plants they grow)

- **user_plant_id** (Primary Key, Auto-increment)
- **user_id** (Foreign Key referencing Users table)
- **plant_id** (Foreign Key referencing Plants table)
- **date_planted**
- **current_status** (e.g., Growing, Harvested, Dormant)

### 4. **Records Table** (for user logs on plant care and progress)

- **record_id** (Primary Key, Auto-increment)
- **user_plant_id** (Foreign Key referencing User_Plants table)
- **record_date**
- **notes** (User logs, e.g., watering, fertilizing, observations)
- **temperature** (Optional, if logged)
- **weather_conditions** (Optional, e.g., Sunny, Rainy)
- **growth_stage** (Optional, e.g., Seedling, Mature)

### 5. **Gardening_Tasks Table** (for optional task scheduling and reminders)

- **task_id** (Primary Key, Auto-increment)
- **user_plant_id** (Foreign Key referencing User_Plants table)
- **task_name** (e.g., Watering, Fertilizing)
- **due_date**
- **is_completed** (Boolean)

### 6. **Images Table** (optional, to store user-uploaded plant photos)

- **image_id** (Primary Key, Auto-increment)
- **user_plant_id** (Foreign Key referencing User_Plants table)
- **image_url** (Path to the image file)
- **upload_date**

### 7. **Zones Table** (for hardiness zone details)

- **zone_id** (Primary Key, Auto-increment)
- **zone** (e.g., 9b)
- **average_min_temp** (Lowest average winter temperature)
- **average_max_temp** (Highest average summer temperature)

### 8. **Weather_Logs Table** (optional, for storing daily weather logs based on location)

- **weather_log_id** (Primary Key, Auto-increment)
- **date_logged**
- **zone_id** (Foreign Key referencing Zones table)
- **temperature**
- **rainfall**
- **humidity**