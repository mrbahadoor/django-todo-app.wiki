### 1. Create env
`python -m venv env`

### 2. Activate env
`source env/scripts/activate`

### 3. Install django
`pip install Django`

**To verify installed packages**<br/>
`pip freeze`

### 4. Start django project
`django-admin startproject todo_main .`

### 5. Launch django
`python manage.py runserver`

### 6. Run migration to access /admin page
`python manage.py migrate`

### 7. Create superuser for admin page access
`winpty python manage.py createsuperuser`<br/>
winpty needed to prevent error "Superuser creation skipped due to not running in a TTY"