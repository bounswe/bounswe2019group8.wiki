# Restoring the Database Dump
Create a database named "mercatus" in PostgreSQL. Then, in the command line, login as "postgres" (for example, by running `su - postgres`) and
then run:
```
psql -U <username> -d mercatus -1 -f database_dump.sql
```

# Backend
First of all, cd into the backend app folder.

To be able to run the backend app, you have to install Python3 along with the Django REST framework and a couple of more supporting libraries.

To avoid version and compatibility problems, we suggest that you use conda. Once you create an environment and activate it, run the following commands:

```
conda install -c conda-forge djangorestframework
conda install -c conda-forge django-filter
conda install -c conda-forge markdown
conda install pillow
conda install psycopg2
conda install -c conda-forge django-cors-headers
conda install requests
conda install -c conda-forge django-rest-swagger
```

Then, create a PostgreSQL database named mercatus. The app fetches the DB credentials from specific environment variables. To automatically create these variables, run the following and supply the DB credentials when asked:
python setup_db_creds.py

Finally, setup and initialize the database by running:
```
python manage.py makemigrations nova
python manage.py migrate
python manage.py loaddata nova/fixtures/*.json
```

When you want to start the server, just run

```
python manage.py runserver
```

# Frontend
To run the frontend app, you need to install the “serve” app, whose instructions can be found at https://github.com/zeit/serve. Then, cd into the web_app folder and run:

```
serve
```

This will run the frontend application. See serve’s documentation to learn about how to configure the port and other options.

# Mobile
Copy the apk file in the mobile app folder to your Android mobile phone and then double tap the file to install it.