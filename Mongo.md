Install MongoDB via Homebrew
```bash
brew install mongodb
```

To run an instance
```bash
mongodb
```

But the first time it'll complain that there is no `/data/db` directory. <br>
So (maybe this isn't kosher?) make it via `sudo` and then give the user read/write access `sudo chown $USER /data/db`