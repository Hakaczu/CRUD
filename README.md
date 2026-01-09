# Pharmacy CRUD Project

**Code by Sebastian "Sisa" Szypulski**

> **📝 Historical Note:** This was my first CRUD (Create, Read, Update, Delete) project and is kept for historical and learning purposes. The code in this repository does not reflect my current skill level and coding practices. It serves as a milestone in my learning journey.

## About

A simple pharmacy inventory management system built with PHP, MySQL, and Bootstrap. This web application allows users to manage pharmacy items by performing basic CRUD operations (Create, Read, Update, Delete) on product records.

## Features

- ✅ **Create** new pharmacy items (name and quantity)
- 📖 **Read** and display all items in inventory
- ✏️ **Update** existing item information
- 🗑️ **Delete** items from inventory
- 📱 Responsive design using Bootstrap framework
- 🎨 Clean and simple user interface

## Requirements

- PHP 5.6 or higher
- MySQL 5.0 or higher
- Apache or Nginx web server
- Web browser (Chrome, Firefox, Safari, etc.)

## Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Hakaczu/CRUD.git
   cd CRUD
   ```

2. **Set up the database:**
   - Create a MySQL database for the project
   - Import the database schema from the `SQL/db_pharmacy.sql` file:
     ```bash
     mysql -u your_username -p your_database_name < SQL/db_pharmacy.sql
     ```
   - Or use phpMyAdmin to import the `SQL/db_pharmacy.sql` file

3. **Configure database connection:**
   - Open `_db/db_connect.php`
   - Update the database credentials (host, username, password, database name) to match your local setup

4. **Deploy to web server:**
   - Copy the project files to your web server's document root (e.g., `htdocs` for XAMPP, `www` for WAMP)
   - Or configure a virtual host pointing to the project directory

5. **Access the application:**
   - Open your web browser and navigate to: `http://localhost/CRUD/` (adjust the path based on your setup)

## Project Structure

```
CRUD/
├── _action/        # CRUD action handlers (create, read, update, delete)
├── _db/            # Database connection and operations
├── _layout/        # HTML layout components (header, footer, menu, forms)
├── _view/          # View logic and data presentation
├── SQL/            # Database schema file
├── index.php       # Main application entry point
└── README.md       # This file
```

## Basic Usage

1. **View Items:** The home page displays all pharmacy items in a table
2. **Add Item:** Click the "Add New Item" button, fill in the form with item name and quantity, then submit
3. **Update Item:** Click the "Edit" button next to any item, modify the details, and save
4. **Delete Item:** Click the "Delete" button next to any item to remove it from inventory

## Technologies Used

- **Backend:** PHP
- **Database:** MySQL
- **Frontend:** HTML, CSS, JavaScript
- **Framework:** Bootstrap 3.x

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Copyright © 2018 Sebastian Szypulski**
