# Initialization
Edit file **config.json** on directory *config*
```
connection : {
 "host" : "localhost",
 "port" : 27017,
 "db" : "cermai",
 "user" : "",
 "pwd" : ""
}
```
* host : _host mongodb_
* port : _port on mongodb_
* db : _your database project_
* user : _user on mongodb_
* pwd : _password on mongodb_
* members : _member of replica mongodb_

# Using Replica
just add simple code like this on connection
```
"members" : [
 {
   "host" : "localhost",
   "port" : 27018
 },
 {
   "host" : "localhost",
   "port" : 27019
 }
]
```