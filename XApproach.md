**The Jedi QA** using approaches to create XPath queries. 

### What is an approache?

Each approach is **a javascript function** which return some value to improve a query. You can set a list of approaches in the 'Jedi QA' tab.

In order to create new approach initialize new object:
```
var nameApp = new XApproach('name', {arg1: 1, arg2: 'some value'});
```
And then it can be added to a set of approaches for creating of XPath queries.
You can create a specific set for a tag:
```
var commonSet = [nameApp];
var inputSet = [indexApp, titleApp];
var aSet = [anotherApp, [idApp, hrefApp]];
var settings = {
    input: inputSet, //$ only for an 'input' tag.
    a: aSet, //$ only for an 'a' tag.
    common: commonSet //$ for another tags.
};
settings; // Send settings to the XEngine.
```
If You will have some errors then You will see an alert message.

## The list of approaches:
### Attribute
Each attribute can become an approach. In this case, the query will contain, for example: div[@id = 'some id']
```
var idApp = new XApproach('id');
```
