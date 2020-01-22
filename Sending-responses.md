node-xntp sends responses by a packages class included with Routing. Usage depends on single or multi line usages

Packages exist out of a Meta class (required and passed all over the place) and a string or array (not required);

## Sending a single line response
```javascript
Core.Routing.Send(new Core.Routing.Package(ConnData, Core.Response.Message(100)));
```
## Multi line reponse
```javascript
let response = new Core.Routing.Package(ConnData);
if (Core.Settings.posting) {
    response.Add(Core.Response.Message(200));
}
else {
    response.Add(Core.Response.Message(201));
}
Core.Routing.Send(response);
```
## Multi network packages
```javascript
response.Close();
Core.Routing.Send(response);
```