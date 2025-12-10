# Retool Inventory Manager

This project is a low-code internal tool built with **Retool**. It allows operations teams to manage product inventory via a user-friendly dashboard connected to a PostgreSQL database.

## Project Overview

The goal of this project is to demonstrate the rapid development of internal tools using Low-Code platforms. It provides a full CRUD (Create, Read, Update, Delete) interface for managing inventory without writing extensive frontend or backend code.

**Key Features:**
* **Data Grid:** A responsive table to view, sort, and filter inventory data.
* **Product Management:** A form interface to add new products to the database.
* **Database Integration:** Directly connected to Retool's managed PostgreSQL database.
* **Real-time Updates:** The UI automatically refreshes to show the latest data after any modification.

## Prerequisites

* **Retool Account** (Free tier is sufficient)

## Setup & Installation

Since Retool is a cloud-based platform, there is no local code to run. You can import the application definition directly into your Retool workspace.

1.  **Sign up/Log in** to [Retool](https://retool.com/).
2.  **Create the Database Table:**
    * Go to **Resources** > **Retool Database**.
    * Create a new table named `products` with the following columns:
        * `id` (Integer, Primary Key)
        * `name` (String)
        * `category` (String)
        * `price` (Float)
        * `stock_quantity` (Integer)
        * `status` (String)

3.  **Import the App:**
    * Go to the **Apps** dashboard.
    * Click **"Create new app"** > **"Import app"**.
    * Upload the `inventory-manager.json` file provided in this repository.

## How to Use

1.  **View Inventory:** The main table displays all products currently in the database. You can sort by price or filter by name.
2.  **Add Product:**
    * Fill out the form with product details (Name, Price, etc.).
    * Click **"Save"**.
    * The new product will instantly appear in the table.

## Solution Architecture

This application uses a standard Low-Code architecture:

* **Frontend:** Retool's drag-and-drop UI builder (Table, Button, Form components).
* **Backend:** Retool Queries (SQL) that execute directly against the connected database.
* **Database:** Retool Database (PostgreSQL) for persistent storage.

## Data Schema

The application manages data for the `products` table:

| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | Integer | Unique identifier (Auto-increment) |
| `name` | String | Product name |
| `category` | String | Product category (e.g., Electronics) |
| `price` | Float | Unit price |
| `stock_quantity` | Integer | Available stock |
| `status` | String | Status tag (e.g., "In Stock", "Low Stock") |