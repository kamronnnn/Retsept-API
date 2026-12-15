# Retsept-API

A Django REST Framework recipe/cooking API, built as part of a Python/Django learning course.

## About this project
`Retsept-API` is a backend API for managing foods, recipes (`retsept`), and comments/grades. It was created as a course exercise ("7 - dars UV") to practice Django REST Framework (DRF). Preserved as part of my learning journey.

This project is not intended as a production product.

## Tech stack
- Python
- Django
- Django REST Framework (DRF)
- SQLite (development database)

## Models
- `Food` — food item (name, description, price, created)
- `Retsept` — recipe (text, linked to a food, created)
- `Comment` — comment/grade (content, user, grade, linked to a food)

## API endpoints
All API routes are mounted under `api/v1/`:
- `GET/POST /api/v1/...` — food, recipe, and comment endpoints (defined in `7 - dars UV/foods/retsept/urls.py`)

## Getting started
The project code lives inside the `7 - dars UV/foods/` folder.

```bash
git clone https://github.com/kamronnnn/Retsept-API.git
cd Retsept-API
cd "7 - dars UV/foods"

python -m venv venv
source venv/bin/activate
pip install django djangorestframework
python manage.py migrate
python manage.py runserver
```

> Note: single-commit course snapshot; no `requirements.txt` or `.gitignore` included. Install Django and DRF manually.

---
*Learning project — part of a Python/Django backend progression. Original repository name preserved.*