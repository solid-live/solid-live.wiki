pm2 deployment

prerequisites

* mysql
* add mysql user

deploy ldnode

```
var ldnode = require('ldnode')
var ldp = ldnode.createServer({
    key: '../localhost.key',
    cert: '../localhost.cert',
    root: '../accounts/,
    verbose: true,
    webid: true
})
ldp.listen(8443, function() {
  // Started Linked Data Platform
})
```

```
[{
  "name"      : "LD Node",
  "script"    : "./ldnode.js",
  "args"      : "['-v']",
  "env": {
    "DEBUG": "*",
  }
}]
```

deploy webcredits