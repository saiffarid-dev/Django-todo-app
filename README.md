Django Todo App

A simple and responsive Todo List web application built with Python and Django. It helps users organize their daily tasks by creating, updating, completing, and deleting tasks through a clean and easy-to-use interface.

Live Demo

Live Website: https://django-todo-app-pkh9.onrender.com

GitHub Repository: https://github.com/saiffarid-dev/Django-todo-app

Features

- Add new tasks with a title and description.
- View all tasks in one place.
- Edit existing tasks whenever needed.
- Mark tasks as completed.
- Delete tasks that are no longer required.
- Responsive user interface.

Technology| Purpose
Python| Backend programming
Django| Web framework
HTML5| Page structure
CSS3| Styling
JavaScript| Frontend functionality
Bootstrap| Responsive UI
SQLite| Database
Git & GitHub| Version control
Render| Deployment

Project Structure

Django-todo-app/
│
└── todoproject/
    │
    ├── todo/
    │   ├── migrations/
    │   ├── templates/
    │   │   └── todo/
    │   ├── __init__.py
    │   ├── admin.py
    │   ├── apps.py
    │   ├── models.py
    │   ├── tests.py
    │   ├── urls.py
    │   └── views.py
    │
    ├── todoproject/
    │   ├── __init__.py
    │   ├── asgi.py
    │   ├── settings.py
    │   ├── urls.py
    │   └── wsgi.py
    │
    ├── manage.py
    └── requirements.txt

Getting Started

Follow these steps to run the project locally.

1. Clone the Repository

git clone https://github.com/saiffarid-dev/Django-todo-app.git

2. Navigate to the Project Directory

cd Django-todo-app
cd todoproject

3. Create a Virtual Environment

python -m venv venv

Activate the virtual environment:

Windows:

venv\Scripts\activate

Linux / macOS:

source venv/bin/activate

4. Install Dependencies

pip install -r requirements.txt

5. Apply Database Migrations

python manage.py migrate

6. Run the Development Server

python manage.py runserver

Open your browser and visit:

http://127.0.0.1:8000/

Deployment

The application is deployed using Render and connected to the GitHub repository for deployment.

Production URL: https://django-todo-app-pkh9.onrender.com

What I Learned

While building this project, I worked with:

- Django project and app structure.
- Creating models and handling database operations.
- Writing views and configuring URL routing.
- Working with Django templates.
- Implementing CRUD operations.
- Connecting frontend templates with backend logic.
- Deploying a Django application on Render.

Author

Saif Farid

Python | Django | Full Stack Developer

- GitHub: https://github.com/saiffarid-dev

---

If you find this project useful, feel free to explore the repository and share your feedback.