# University Student Information System Web Project

University Student Information System is a Django-based web application for managing student, instructor, and common academic workflows.

## Features

- Student, instructor, and account modules
- Django admin integration
- Template-based UI with shared base layout
- Static asset handling with WhiteNoise
- MySQL-backed database configuration

## Project Structure

- `accounts/` - authentication and account-related logic
- `common/` - shared models and pages
- `students/` - student-facing models, views, and templates
- `instructors/` - instructor-facing models, views, and templates
- `templates/` - shared templates
- `static/` - project static files

## Requirements

- Python 3.10+
- Django 5.1.6
- MySQL

## Setup

1. Create and activate a virtual environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Apply database migrations:

```bash
python manage.py migrate
```

4. Create a superuser if you need access to the admin panel:

```bash
python manage.py createsuperuser
```

5. Run the development server:

```bash
python manage.py runserver
```

## Notes

- The project is configured to use MySQL in `USI_system/settings.py`.
- If you want to deploy the project locally or to a new environment, review database credentials, secret key settings, and allowed hosts before starting the app.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.