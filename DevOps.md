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
# Heroku Pipelines
Some highlights from the [heroku pipelines](https://devcenter.heroku.com/articles/pipelines) page:

>A common pipeline workflow has the following steps:
> 1. A developer creates a pull request to make a change to the codebase.
> 2. Heroku automatically creates a review app for the pull request, allowing developers to test the change.
> 3. When the change is ready, it’s merged into the codebase’s master branch.
> 4. The master branch is automatically deployed to the pipeline’s staging app for further testing.
> 5. When the change is ready, a developer promotes the staging app to production, making it available to the app’s end users.