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
You can then go to the site via
```bash
heroku open
```
(This is a thing? " Ensure that at least one instance of the app is running"?)
```bash
heroku ps:scale web=1
```
## Logging
To see the logs (as they are updated)... 
```bash
heroku logs --tail
```

## Procfile
Dunno what that's about<br>
https://devcenter.heroku.com/articles/getting-started-with-nodejs#define-a-procfile

