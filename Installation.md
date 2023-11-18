### Create env
`python -m venv env`

### Activate env
`source env/scripts/activate`

### Install django
`pip install Django`

**To verify installed packages**<br/>
`pip freeze`

### Start django project
`django-admin startproject todo_main .`

### Launch django
`python manage.py runserver`

### Run migration to access /admin page
`python manage.py migrate`

### Create superuser for admin page access
`winpty python manage.py createsuperuser`