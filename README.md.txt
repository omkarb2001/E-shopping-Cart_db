# E-Shopping Cart Database Project

This project contains the SQL scripts and database structure for an **E-shopping Cart Application**.

## Database Name
`ecommerce_db`

## Tables
The database consists of the following main tables:

1. **users** – Stores user information such as name, email, password, and contact details.  
2. **products** – Contains details of products including name, description, price, stock, and category.  
3. **categories** – Holds different product categories for better organization.  
4. **orders** – Keeps track of orders placed by users with order date and status.  
5. **order_items** – Contains details of individual products within each order, including quantity and price.  

## Tools Used
- **MySQL Workbench** – To manage the database visually.  
- **MySQL Server** – Backend database server.  

## How to Import the Database
Follow these steps to set up the database in MySQL Workbench:

1. Open **MySQL Workbench**.  
2. Go to **Server → Data Import**.  
3. Select the `ecommerce_db.sql` file.  
4. Click **Start Import**.  
5. Once the import is complete, you can explore the tables and run queries.  

## Notes
- Make sure MySQL Server is running before importing.  
- After import, you can connect your application (frontend or backend) to `ecommerce_db` to start testing your E-commerce Cart functionalities.  

## License
This project is free to use for learning and practice purposes.  
