# Introduction
This is a handfull of commands or scripts that make easy to use the mongo console. The intend of this wiki page is to help anyone out there who is using mongodb for the first time and its a bit lost like me.
_Please consider that this is not a usage manual but only some notes or clarifications I would like to made about using mongoDB_
##Basics
The most inportant command is help. This will fire all the documentation within the commandline, is the first source of information you should check.
``` 
help
```
There is also 
```
db.help() 
```
and
```
db.mycoll.help()
```
For collections and the very own database.
## Deleting all databases
This script is pasted on the mongo console and will REMOVE ALL your databases in the host. Very useful to clean everything after testing.
```
var dbs = db.getMongo().getDBNames()
for(var i in dbs){
    db = db.getMongo().getDB( dbs[i] );
    print( "dropping db " + db.getName() );
    db.dropDatabase();
}
```

[Return home](https://github.com/Arquisoft/Loader_i2b/wiki)

[Reference: StackOverflow](https://stackoverflow.com/questions/6376436/mongodb-drop-every-database)