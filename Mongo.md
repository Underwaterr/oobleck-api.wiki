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

If MongoDB is running in the background, find it via `top` and end it with `kill [process id]`.

With the MongoDB service running in a different tab, interface with it via command line
```bash
mongo
```
To view the list of databases
```
show dbs
```

To switch to / create a database
```
use oob
```

To view the collections in the current database
```
show collections
```

Then to insert into the table
```
db.submissions.insert({name: "Meow" })
```

Note that the `submissions` collection gets created automatically by inserting something into it. <br>
Now let's look at it!
```
db.usercollection.find().pretty()
```

Let's update the entry
```
db.submissions.updateOne({name: "Meow"}, { $set: {name: "Woof"} })
```