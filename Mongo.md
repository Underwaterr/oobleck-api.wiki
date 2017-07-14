Install MongoDB via Homebrew
```bash
brew install mongodb
```

To run an instance
```bash
mongodb
```

But the first time it'll complain that there is no `/data/db` directory. <br>
So (maybe this isn't kosher?) make it via `sudo` <br>
Then give the user read/write access via `sudo chown $USER /data/db`

With the MongoDB service running in a different tab, interface with it via command line
```bash
mongo
```

To switch to / create a table
```bash
use oob
```

Then to insert into the table
```bash
db.submissions.insert({name: "Wow!", type: "Data?!" })
```

Note that the `submissions` collection gets created automatically by inserting something into it. <br>
Now let's look at it!
```bash
db.usercollection.find().pretty()
```