### Example of a return of get post by post ID:
##### url: `http://cmput410project15.herokuapp.com/main/author/all/` (This exact Author may not be in the most up-to-date version of the server, this is just an example)
##### curl example: curl -u user:pass http://cmput410project15.herokuapp.com/main/author/all/
##### return:
```javascript
{"author": [
    {"host": "cmput410project15.herokuapp.com",
    "id": "0", "url": "cmput410project15.herokuapp.com/main/author/0", 
    "displayname": "admin"}, 
    {"host": "cmput410project15.herokuapp.com",
    "id": "d18d162edc7b11e4a9e84ceb427382e1",
    "url": "cmput410project15.herokuapp.com/main/author/d18d162edc7b11e4a9e84ceb427382e1", 
    "displayname": "ashley"}
]}
```