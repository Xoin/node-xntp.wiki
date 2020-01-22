**This can still change a lot.**

## Step 1
Add regex with example and unique name.
nntp/regex.js

```javascript
var Patterns = {
    "3977": {
        'HELP': {
            //HELP
            'help': /^HELP$/
        }
    }
}
```
## Step 2
Add a new js file in commands and add it to the commands.js as an include
nntp/commands.js
```javascript
const Commands = {
    Article: require("./commands/ARTICLE"),
...
    Xover: require("./commands/XOVER")
}
```

Add it as a case to the hub to call the function
```javascript
function Hub(commandid, ConnData, data) {
    switch (commandid) {
        //MODE READER 3977
        case "modereader":
            Commands.Mode(ConnData, data)
            break;
        //HELP 3977
        case "help":
            Commands.Help(ConnData, data)
            break;
        //3977
        default:
            break;
    }
}
```

## Step 3
You use the main function to redirect to the right version for the protocol and only expose the main function.

```javascript
const Core = {
    Regex: require("../regex"),
    Response: require("../response"),
    Routing: require("../../server/routing"),
    RFC: require("../../includes/settings").RFC
}

function Help(ConnData, params) {
    switch (Core.RFC) {
        case 977:
            break;
        case 3977:
            Help3977(ConnData, params);
            break;
        default:
            break;
    }
}

function Help3977(ConnData, params) {
    Core.Routing.Send(new Core.Routing.Package(ConnData, Core.Response.Message(100)));
}

module.exports = {
    Help: Help
};
```