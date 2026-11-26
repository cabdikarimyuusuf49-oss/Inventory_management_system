# Inventory Management System – Group 4

A Django web application for managing products, categories, stock quantities, purchases, sales, and low-stock alerts.

## Features
- Dashboard with product, category, unit, and low-stock totals
- Product CRUD (create, read, update, delete)
- Category CRUD
- Search products by name, product code, or category
- Record purchases and sales; stock quantity updates automatically
- Prevent sales when available stock is insufficient
- Low-stock report
- SQLite database
- Bootstrap responsive interface
- Django form validation and navigation

## Requirements
- Python 3.10 or newer
- pip
- Internet connection for Bootstrap CDN (the application itself runs locally)

## Setup and run (Windows)
1. Extract the project ZIP.
2. Open the extracted `inventory_management_system` folder in VS Code.
3. Open Terminal in VS Code.
4. Create a virtual environment:
   `py -m venv venv`
5. Activate it:
   `venv\Scripts\activate`
6. Install Django:
   `py -m pip install -r requirements.txt`
7. Create database tables:
   `py manage.py makemigrations inventory`
   `py manage.py migrate`
8. Start the development server:
   `py manage.py runserver`
9. Open this address in your browser:
   `http://127.0.0.1:8000/`

## Optional admin account
Run `py manage.py createsuperuser` and follow the prompts. Then open `/admin/`.

## Main application pages
- `/` – Dashboard
- `/products/` – Products
- `/categories/` – Categories
- `/movements/` – Purchases and sales
- `/low-stock/` – Low-stock report

## Database models
- Category: product category information
- Product: product details and current stock quantity
- StockMovement: purchase/sale history

## Group members and responsibilities
Update this section with the actual work completed by each member:
- Abdikarim – [add actual responsibility]
- Sakariye Maxamed – [add actual responsibility]
- Najax – [add actual responsibility]
- Abdiqadir – [add actual responsibility]
- Mubarik Mustafe – [add actual responsibility]

## GitHub collaboration
Each student must make at least three meaningful commits using their own GitHub account. Commit only work you personally completed. Use clear messages such as:
- `Create product and category models`
- `Build product CRUD pages`
- `Add stock purchase and sale tracking`

## Notes
This is a learning/development project. Before production use, configure a secure secret key, disable DEBUG, add authentication/permissions, and review deployment settings.