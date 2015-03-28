### Example of a return of get friends by author ID:
##### url: `http://cmput410project15.herokuapp.com/main/friends/e76a5a0ed1ba11e4b1774ceb427382e1` (This query may not be in the most up-to-date version of the server, this is just an example)
##### curl example: curl http://cmput410project15.herokuapp.com/main/friends/0 -X POST -H "Content-Type: application/json" -H "Accept: */*" -d '{"query":"getpost","id":"85e54cf61c8d45c5ac0d7aa31d563ab0","author":"0","authors":["0487aae780e44ce8a614e86ea7d3d9aa","9e4ac346d9874b7fba14f27b26ae45bb"]}'


##### return:

```javascript
{"author": [ 
    {"url": "cmput410project15.herokuapp.com/main/author/9ef25d96d26711e48f434ceb427382e1",
    "host": "cmput410project15.herokuapp.com", 
    "id": "9ef25d96d26711e48f434ceb427382e1", 
    "displayname": "boo" 
    }]
}
```