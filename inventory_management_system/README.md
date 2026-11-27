Inventory Management System – Group 4

Project Description

A Django-based web application designed to manage inventory, products, categories, stock quantities, purchases, sales, and low-stock alerts.

Features

- Dashboard displaying product, category, stock unit, and low-stock statistics.
- Product Management (Create, Read, Update, Delete).
- Category Management (Create, Read, Update, Delete).
- Search products by name, SKU, or category.
- Record stock purchases and sales.
- Automatically update stock quantities after transactions.
- Prevent sales when available stock is insufficient.
- Low-stock report.
- SQLite database.
- Responsive Bootstrap interface.
- Django form validation.
- Automated model tests.

Technologies Used

- Python
- Django
- HTML
- CSS
- Bootstrap
- SQLite
- Git and GitHub

Requirements

- Python 3.10 or newer
- pip
- Internet connection for Bootstrap CDN

Installation and Setup (Windows)

1. Download or clone the project from GitHub.

2. Open the "inventory_management_system" folder in VS Code (the folder containing "manage.py").

3. Open the VS Code terminal.

4. Create a virtual environment:

py -m venv venv

5. Activate the virtual environment:

venv\Scripts\activate

6. Install the required packages:

py -m pip install -r requirements.txt

7. Apply database migrations:

py manage.py migrate

8. Run the development server:

py manage.py runserver

9. Open the application in your browser:

http://127.0.0.1:8000/

Running Tests

Run the automated tests using:

py manage.py test inventory

The inventory application currently has five automated tests.

Admin Account (Optional)

Create an administrator account:

py manage.py createsuperuser

Then open:

http://127.0.0.1:8000/admin/

Main Application Pages

Page| URL
Dashboard| "/"
Products| "/products/"
Categories| "/categories/"
Stock Transactions| "/transactions/"
Low Stock Report| "/low-stock/"

Database Models

1. Category

Stores product category information.

2. Product

Stores product details, SKU, price, category, and current stock quantity.

3. StockTransaction

Records stock purchases and sales.

Group Members and Responsibilities

- Abdikarim – Product Management: creating, viewing, editing, and deleting products.
- Sakariye Maxamed – Category Management: creating, organizing, editing, and deleting product categories.
- Najax – Dashboard Development: displaying product statistics, category counts, total stock units, and low-stock alerts.
- Abdiqadir – Stock Transactions: recording purchases and sales and updating stock quantities.
- Mubarik Mustafe – Low Stock Report, product search, testing, and user interface improvements.

GitHub Collaboration

Each student should make at least three meaningful commits using their own GitHub account.

Examples of meaningful commit messages:

- Create product and category models.
- Build product CRUD pages.
- Add stock purchase and sale tracking.
- Improve dashboard statistics.
- Add inventory model tests.

Future Improvements

- User authentication and permissions.
- Improved security and deployment configuration.
- Additional reporting features.

Notes

This project is developed for learning purposes. Before using it in production, configure a secure secret key, disable DEBUG mode, implement authentication and permissions, and review deployment settings.

---

Project: Inventory Management System

Group: Group 4

Repository: https://github.com/cabdikarimyuusuf49-oss/Inventory_management_system