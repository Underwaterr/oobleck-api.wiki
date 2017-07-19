Install the Heroku CLI: https://devcenter.heroku.com/articles/heroku-cli

Login from terminal w/ Heroku CLI
```bash
heroku login
```
Create an app on Heroku
```bash
heroku create
```
A git remote, called heroku, is created with the current git repo, so to push:
```bash
git push heroku master
```
If the Heroku app is already created, but it's not a remote in the git repo:
```bash
heroku git:remote -a [heroku app name]
```
You can then go to the site via
```bash
heroku open
```

## Logging
To see the logs (as they are updated)... 
```bash
heroku logs --tail
```

## Procfile
Dunno what that's about<br>
https://devcenter.heroku.com/articles/getting-started-with-nodejs#define-a-procfile

## Dynos
How many things are running. A free app is usually one.
You can actually set it to zero:
```bash
heroku ps:scale web=0
```
Now the app will error on visit. To fix:
```bash
heroku ps:scale web=1
```

