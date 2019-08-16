https://devcenter.heroku.com/articles/getting-started-with-nodejs#prepare-the-app

# Heroku

## Preparing the app
* Clone GitHub rep: contains app and package.json file.
* 'git clone https://github.com/heroku/node-js-getting-started.git
cd node-js-getting-started'

## Deploy the app
* 'heroku create' Create an app on Heroku, which prepares Heroku to receive your source code.
* Heroku is a git remote.
* Deploy with 'git push heroku master'.
* Use 'heroku ps:scale web=1' to see if at least one instance is running.
* See app with 'heroku open'

## View logs (https://devcenter.heroku.com/articles/logging)
* To view info about app 'heroku logs --tail'.
* Control+C to quit.