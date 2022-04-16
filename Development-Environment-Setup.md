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

After installing Python, you will need to setup a virtual environment. The following code will install pipenv which you can then use to install the packages from the `Pipfile` in the repo. Running the `shell` command will start your virtual environment (and you can end it with the `exit` command.)

```
$ pip install pipenv
$ pipenv install
$ pipenv shell
$ flask run
```

If you get any errors related to `jinja2`, run this command:

```
$ pip install jinja2 --upgrade
```

## PostgreSQL

Next you need to install [PostgreSQL](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads) The installer will have you choose a username (default is `postgres`) and password. Make sure you don't forget the password because you will need it below.

## [.env File](https://pypi.org/project/python-dotenv/)

Next, set up your environment variables. From the freshi-app directory, create a file called `.env` and put in the following information (changing the username and password of course):

```
FLASK_ENV=development
APP_SETTINGS=config.DevelopmentConfig
```
## [Instance Folder](https://uniwebsidad.com/libros/explore-flask/chapter-5/instance-folder)
Next, create an `instance` directory within the main project directory and create a `config.py` file within it. This file will hold all of our secret keys and should *never* be checked in to the GitHub. Within the file you will have something like this:

```
SQLALCHEMY_DATABASE_URI = "postgresql://postgres:taylor@localhost:5432/freshi"
if SQLALCHEMY_DATABASE_URI.startswith("postgres://"):
    SQLALCHEMY_DATABASE_URI = SQLALCHEMY_DATABASE_URI.replace("postgres://", "postgresql://", 1)
SECRET_KEY='dev'
```
Note that the part on the first line after the // is your username then a colon (:) and your password.

## MacOS

Start pipenv

```
pipenv shell
```

To start the Postgres server
```
pg_ctl -D /opt/homebrew/var/postgres -l logfile start
```

To stop the server:
```
brew services stop postgresql
```

To stop pipenv:
```
exit
```