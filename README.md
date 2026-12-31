![Publish Status](https://github.com/ether/etherpad-cli-client/workflows/Node.js%20Package/badge.svg) ![Backend Tests Status](https://github.com/ether/etherpad-cli-client/workflows/Backend%20tests/badge.svg)

# Etherpad CLI Client
Interact with Etherpad contents in real time from within Node and from your CLI.  

# IMPORTANT: Your Etherpad installation must be in loadTest mode for this client to work.  
TLDR; Set ``loadTest`` to ``true`` in your Etherpad settings.json

We hope in the future to support full editor functionality but for how functionality is limited.  See [Load testing](https://docs.etherpad.org/deployment.html#load-testing) in the Etherpad docs for how to enable it.
Want to fund some dev so this isn't required?  Get at me.

## 5 seconds getting started...
```
sudo npm install -g etherpad-cli-client
etherpad-cli https://beta.etherpad.org/p/clitest
```
Visit etherpad https://beta.etherpad.org/p/clitest in your browser and start typing...

## Installation
``sudo npm install -g etherpad-cli-client``

# CLI
## Get help
```
etherpad-cli
```

## Stream Pad to CLI
```
etherpad-cli http://127.0.0.1:9001/p/test
```

## Append contents to pad
```
etherpad-cli http://127.0.0.1:9001/p/test -a "hello world"
```

# NODE
## Basic Example

```
import {connect} from 'etherpad-cli-client';
const pad = connect(); // Note no host or padId, will connect to random pad Id on localhost

pad.on("connected", function(padState){
  console.log("Connected to ", padState.host);
});

pad.on("message", function(message){
  console.log("New message from Etherpad Server", message);
});

pad.on("disconnect", function(e){
  console.log("disconnected from pad", e);
  process.exit(code=0)
});
```

## Stream Pad Text contents to CLI
```
import {connect} from 'etherpad-cli-client';
const pad = connect("http://127.0.0.1:9001/p/test");
pad.on("newContents", function(atext){
  console.log("\u001b[2J\u001b[0;0H");
  console.log("Test Pad Contents", "\n"+atext.text);
});
```

## Append contents to Pad
```
import {connect} from 'etherpad-cli-client';
const pad = connect("http://127.0.0.1:9001/p/test");
pad.on("connected", function(){
  setInterval(function(){
    pad.append("hello world spam"); // Appends Hello to the Pad contents
  }, 200);
});
```

## Prefix contents to Pad
```ts
import {connect} from 'etherpad-cli-client';
const pad = connect("http://127.0.0.1:9001/p/test");
pad.on("connected", function(){
  pad.prepend("hello world spam"); // Prefixes the existing Pad contents
});
```

## Write contents to specific location in Pad
TODO

## Todo
Prefix Pad content
