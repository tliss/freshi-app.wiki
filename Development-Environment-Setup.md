The main app is a modified version of the app from [this tutorial](https://medium.com/@dushan14/create-a-web-application-with-python-flask-postgresql-and-deploy-on-heroku-243d548335cc)

# Windows Installation Guide

To setup your development environment, you will need to first install the following software:

* [Python](https://www.python.org/downloads/)
* [Git](https://gitforwindows.org/)
* [PostgreSQL](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)

When you install PostgreSQL, it will have you choose a username (default is postgres) and password. Make sure you don't forget the password because you will need it below.

Next, you should clone this repository and then create a virtual environment (venv) within it:

```
$ cd freshi-app
$ python3 -m venv venv
$ venv\Scripts\activate
```

Next, set up your environment variables. From the freshi-app directory, create a file called `.env` and put in the following information (changing the username and password of course):

```
APP_SETTINGS = config.DevelopmentConfig
DATABASE_URL = postgresql://YOUR_POSTGRES_USERNAME:YOUR_POSTGRES_PASSWORD@localhost/books_store
```

Now you need to do your migrations:

```
$ flask db migrate
$ flask db upgrade
```

You should now be ready to run the application. Give it a try by entering:

```
$ flask run
```
