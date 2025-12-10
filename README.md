# Retool Inventory Manager

This project is a low-code internal tool built with **Retool**. It allows operations teams to manage product inventory (CRUD operations) via a user-friendly dashboard connected to a PostgreSQL database.

## Features
* **Data Grid:** View, sort, and filter inventory data.
* **Management:** Add new products and update stock levels.
* **Database:** Powered by Retool's managed PostgreSQL.

## How to Run
1.  **Sign up** for Retool.
2.  **Create a Table** in Retool Database named `products` with columns: `name`, `category`, `price`, `stock_quantity`.
3.  **Import App:** Go to the Apps dashboard > "Create new app" > "Import app".
4.  **Upload:** Select the `inventory-manager.json` file from this repository.