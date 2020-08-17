## Client

```json

{
"version":"",
"basedir":"./",
"server":"http://localhost:8888",
"username":"user",
"password":"***",
"script":"test",
"ssl":0
}

```
## Server

```json

{
"version":"0.1",
"local":"http://localhost:8888",
"basedir":"./",
"baseurl":"localhost",
"port":8888,
"master":1,
"ssl":0,
"admin_enabled":1,
"plugins":["proteo","test","admin"],
"servers":["http://myserver1.cloud:8888","http://myserver2.cloud:8888"]
}

```