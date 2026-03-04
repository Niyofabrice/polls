# Django Polls Tutorial - Parts 1, 2, & 3

This project follows the official Django tutorial to build a basic polling application.

## Part 1: Project Setup and Initial Views
* **Installation:** Setting up Django.
* **Project Creation:** Creating the initial project structure using `django-admin startproject`.
* **App Creation:** Creating the `polls` app using `python manage.py startapp polls`.
* **Writing Views:** Creating the first simple view in `polls/views.py` and mapping it to a URL in `urls.py`.
* **Development Server:** Running the app using `python manage.py runserver`.

## Part 2: Databases and Models
* **Database Configuration:** Configuring the database settings (default SQLite) in `settings.py`.
* **Creating Models:** Defining database models (Question, Choice) in `polls/models.py`.
* **Migrations:** Running `makemigrations` and `migrate` to create database tables.
* **Database API:** Using the Django shell (`python manage.py shell`) to create, query, update, and delete data using Python objects.
* **Django Admin:** Activating the admin site and registering models to manage data via a web interface.

## Part 3: Views and Templates
* **Writing Useful Views:** Creating views that perform logic (e.g., fetching the latest five questions).
* **Templates:** Separating design from Python code by using HTML templates in `polls/templates/polls/`.
* **The `render()` Shortcut:** Using `render()` to load a template, fill a context, and return an `HttpResponse` efficiently.
* **404 Error Handling:** Using `Http404` and the `get_object_or_404()` shortcut for cleaner error management.
* **Template Logic:** Using the Django Template Language (DTL) like `{% for %}` and `{% if %}`.
* **Namespacing URLs:** Using `app_name` in `urls.py` and the `{% url %}` tag to avoid hardcoding links.

## Key Files Covered
* `mysite/settings.py`: Configuration file.
* `polls/models.py`: Database schema definitions.
* `polls/views.py`: Application logic and view functions.
* `polls/urls.py`: URL configuration and namespacing.
* `polls/templates/polls/`: Directory for HTML templates.
* `manage.py`: Command-line utility for project management.