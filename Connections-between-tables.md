### Connections between tables:

1. **Users → User_Plants**
    
    - A user can grow many plants, so the **Users** table connects to the **User_Plants** table via a one-to-many relationship.
    - **Users (1) → User_Plants (Many)**  
        **user_id** from **Users** is the FK in **User_Plants**.
2. **Plants → User_Plants**
    
    - A plant can be grown by many users, so the **Plants** table connects to **User_Plants** in a many-to-many relationship, represented by the **User_Plants** table.
    - **Plants (1) → User_Plants (Many)**  
        **plant_id** from **Plants** is the FK in **User_Plants**.
3. **User_Plants → Records**
    
    - A user can log multiple records for each plant they are growing, so the **User_Plants** table connects to the **Records** table via a one-to-many relationship.
    - **User_Plants (1) → Records (Many)**  
        **user_plant_id** from **User_Plants** is the FK in **Records**.
4. **User_Plants → Gardening_Tasks**
    
    - Each user-plant combination can have multiple scheduled tasks, so the **User_Plants** table connects to the **Gardening_Tasks** table via a one-to-many relationship.
    - **User_Plants (1) → Gardening_Tasks (Many)**  
        **user_plant_id** from **User_Plants** is the FK in **Gardening_Tasks**.
5. **User_Plants → Images**
    
    - Users can upload multiple images for each plant they grow, so the **User_Plants** table connects to the **Images** table via a one-to-many relationship.
    - **User_Plants (1) → Images (Many)**  
        **user_plant_id** from **User_Plants** is the FK in **Images**.
6. **Zones → Weather_Logs**
    
    - A zone can have many weather logs, so the **Zones** table connects to the **Weather_Logs** table via a one-to-many relationship.
    - **Zones (1) → Weather_Logs (Many)**  
        **zone_id** from **Zones** is the FK in **Weather_Logs**.