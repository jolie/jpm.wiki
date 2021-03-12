```
{
   "name": "jolie-twice-with-name",
   "description": "",
   "author": "",
   "version": "1.0.0",
   "tags": [],
   "dependencies": {
      "mvn": {
        "groupid:artifactid": "version" 
      },
      "npm": {
        "@jolie/whatever": "1.0.0"
      },
      "jpm": {
         "jolie-twice": "1.0.0",
         "jolie-jwt": "0.1.0"
      }
   },
   "scripts": {
      "jolive": "npx nodemon --exec jolie ./server.ol",
      "clean": "rm ./hs_err_pid*",
      "postinstall": "npx jolie-postinstall"
   }
}
```