The main app is a modified version of the app from [this tutorial](https://medium.com/@dushan14/create-a-web-application-with-python-flask-postgresql-and-deploy-on-heroku-243d548335cc)

# Configuration Reading

This is worth a read to sort out the different Python package managers: https://stackoverflow.com/a/41573588/4298546

# Windows Installation Guide

## Git and Cloning the Repo

First, install [Git](https://gitforwindows.org/)

Next, open the command prompt and clone the repo to your local machine with the following command:

```
$ git clone https://github.com/tliss/freshi-app.git
```

## Python and Virtual Environment

To setup your development environment, you will need to first install [Python](https://www.python.org/downloads/). Make sure you are installing the version from python.org and _not_ the version from the [Windows app store](https://www.microsoft.com/en-us/p/python-39/9p7qfqmjrfp7#activetab=pivot:overviewtab). (This means you will use the `python` command and not the `python3` command on the command line.) Also, make sure to check the option to add python to your PATH.

After installing Python, you will need to setup a virtual environment. The following code will install pipx and add it to your PATH, then use pipx to install virtualenv, create an environment and activate it. Finally, it will install all of the packages included in the `requirements.txt` file.

```
$ python -m pip install --user pipx
$ python -m pipx ensurepath
$ python -m pipx install virtualenv
$ virtualenv venv
$ .\venv\Scripts\activate
$ python -m pip install -r requirements.txt
$ pip install pipenv
$ pipenv install
$ pipenv shell
$ activate
$ pip install jinja2 --upgrade
$ python app.py
```

If you run into any issues with pipx [this fix](https://stackoverflow.com/a/70080178/4298546) may help

## PostgreSQL

Next you need to install [PostgreSQL](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads) The installer will have you choose a username (default is `postgres`) and password. Make sure you don't forget the password because you will need it below.

## .env File

Next, set up your environment variables. From the freshi-app directory, create a file called `.env` and put in the following information (changing the username and password of course):

```
APP_SETTINGS = config.DevelopmentConfig
DATABASE_URL = postgresql://YOUR_POSTGRES_USERNAME:YOUR_POSTGRES_PASSWORD@localhost/books_store
```

## Database Configuration

Next, create the books database. Open the the PostgreSQL Shell that comes with your PostgreSQL installation and run this command:

```
CREATE DATABASE books_store;
```
You should see the output `CREATE DATABASE` if it worked correctly. You can check that it worked by listing all the available databases with the `\l` command.

![](https://i.imgur.com/TL5uY1I.png)

Now you need to do your migrations:

```
$ flask db migrate
$ flask db upgrade
```

You should now be ready to run the application. Give it a try by entering:

```
$ flask run
```
