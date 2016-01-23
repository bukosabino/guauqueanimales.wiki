## Local settings:

set settings values in encuentra_perros_server/settings_local.py

TO_ADMIN_EMAIL = ('example@gmail.com',)

FROM_ADMIN_EMAIL = ['example1@gmail.com', 'example2@gmail.com',]

SECRET_KEY = 'key_example'




## Local set up:

$ pip install -r requirements.txt

$ python manage.py migrate

$ python manage.py runserver