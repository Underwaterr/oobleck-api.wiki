## Everything I've Done! ##
**Environment Setup**
Install NodeJS, Git, etc… 

Install the Heroku Command Line Interface (via Homebrew)
```bash
brew install heroku
```

Check that it is installed:
```bash
heroku -h
```

Make the directory & move into it<br>
(Deets on bash operators like `&&` [here](https://stackoverflow.com/a/5130889))
```bash
mkdir oob && cd oob
```

Initialize git project
```bash
git init
```

Deal with .DS_Store 😤 <br>
Make a `.gitignore` file and write to it <br>
(While you're at it, add `node_modules/`, too)
```bash
echo ".DS_Store" >> .gitignore
```

Make this readme, too! 
```bash
touch README.md
```

Git commit, etc...<br>
(Note the space after the exclamation mark, [here's why](https://askubuntu.com/a/434840))
```bash
git add . 
git commit -m"First! "
```

If you're having an issue with needing to commit from a specific account...
```bash
git push 'https://[username]:[password]@github.com/underwaterr/oob.git'
```
I actually ended up deleting the other user from the OSX "Keychain Access" app.

Initialize the project with a `package.json` file, via NPM
```bash
npm init
```

## `package.json` Scripts
Edit `package.json` to get sweet 'start' and 'test' methods:
```json
"scripts": {
  "start": "node index.js",
  "test": "faucet ./test/"
}
```
Now you have an easy, consistent way to start (or test) your apps:
```bash
npm start
```