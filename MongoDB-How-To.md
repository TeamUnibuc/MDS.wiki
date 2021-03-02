## We describe our MongoDB Databases and how to work with it

Our  MongoDB server can be found at `universityproject.ml:27017` 

Our DB has one admin user who, obviously can do anything. 
For production there is another user `fightBotAPI` which can read and write on the `FightBotDB` database.

For development however, everyone is free to create other users and databases. It is recommended to create one for yourself to not have conflicts with other people.
One such user is `dev_fightBotAPI` for the database `DevFightBotDB`

You can create other users by entering the mongo shell, or using some GUI app to connect to the database, and then do the following:

* First, authenticate as admin:
```JSON
use admin
db.auth("<admin_user>", "<admin_password>")
```

- Note: You can find all the current credentials including admin password in the drive folder [here](https://drive.google.com/drive/u/0/folders/1lZrBoTJ3CGJf8LrWeDbQiua3xe0SgNBY)

```JSON
use <db_name>
db.createUser(
  {
    user: "myTester",
    pwd:  "some_Password",   // or cleartext password
    roles: [ { role: "readWrite", db: "<db_name>" },
             { role: "read", db: "reporting" } ]
  }
)
```