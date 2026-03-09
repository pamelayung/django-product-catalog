# Django Product Catalog – COGS 185 Homework 5

This project is a simple Django web application for managing a product catalog.

The application allows users to:
- Add new items to the database
- View all items in a list
- Validate required fields and unique serial numbers
- Display the catalog using Bootstrap styling

## Requirements

Python 3.x  
Django

## Installation

Navigate to the project folder:

cd product_catalog

Create a virtual environment:

python3 -m venv venv

Activate the environment:

Mac/Linux:

source venv/bin/activate

Install Django:

pip install django

## Database Setup

Run migrations to create the database schema:

python manage.py makemigrations  
python manage.py migrate

## Running the Server

Start the Django development server:

python manage.py runserver

Open the application in your browser:

http://127.0.0.1:8000/add  
http://127.0.0.1:8000/items

## Adding Sample Data

You can add items through the `/add` page or using the Django shell:

python manage.py shell

Example:

from catalog.models import Item  
from datetime import date  

Item.objects.create(name="Milk", serial_number="SN001", quantity=5, expiry_date=date(2026,3,15))

## Project Structure

product_catalog/
    manage.py
    db.sqlite3
    catalog/
        models.py
        views.py
        forms.py
        urls.py
        templates/
            catalog/
                add_item.html
                items.html

## Author

Pamela Yung  
COGS 185 – Advanced Machine Learning Methods