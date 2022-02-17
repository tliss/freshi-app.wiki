# Useful Links

* [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#install-the-heroku-cli)
* [Flask Testing Basics](https://flask.palletsprojects.com/en/2.0.x/testing/)
* [Heroku CI](https://devcenter.heroku.com/articles/heroku-ci)

# How to create a Heroku application to push to

Heroku CLI must be installed and you must have a Heroku account

```
$ heroku create NAME_OF_YOUR_NEW_APP
$ git remote add prod HEROKU_GIT_URL
$ heroku config:set APP_SETTINGS=config.ProductionConfig --remote prod
$ heroku addons:create heroku-postgresql:hobby-dev --app NAME_OF_YOU_NEW_APP
```
You can check the variables used on your app with this command:
```
$ heroku config --app NAME_OF_YOUR_APP
```
Push from your `master` branch to your Heroku `prod` branch
```
git push prod master
```
Run your database migrations:
```
heroku run flask db upgrade --app NAME_OF_YOUR_NEW_APP
```
