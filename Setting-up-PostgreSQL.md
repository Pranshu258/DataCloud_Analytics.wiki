Run following commands in the terminal:

`sudo apt-get install postgresql postgresql-contrib`

`sudo apt-get install python3-psycopg2`

`sudo apt-get install libpq-dev`

In settings.py make sure that this is done:


DATABASES = {

    'default': {

        'ENGINE': 'django.db.backends.postgresql',

        'NAME': 'mydatabase',

        'USER': 'mydatabaseuser',

        'PASSWORD': 'mypassword',

        'HOST': '127.0.0.1',

        'PORT': '5432',

    }

}

