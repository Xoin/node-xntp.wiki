[C] is data form the client, [S] is data send by the server.
Example data:
```
[C] MODE READER\r\n
[S] 200 Reader mode, posting permitted\r\n
```
Depending on the Session state(s) "\r\n" gets stripped out and the entire string gets split by spaces. The first in that array gets looked up in patterns.

```javascript
var Patterns = {
    "3977": {
        'HELP': {
            //HELP
            'help': /^HELP$/
        },
        'ARTICLE': {
            //ARTICLE 12345
            'article': /^(ARTICLE) ([0-9]+)$/
        },
        'MODE': {
            //MODE READER
            'modereader': /^MODE READER$/
        }
    }
}
```
The parser looks if the text exists, if not send a response that the command is invalid. It then loops through the subitems. If it does not match it will return syntax invalid, but if it matches you get a Objects of the regex match for further use. Keep a valid command example there for showing what the regex matches.