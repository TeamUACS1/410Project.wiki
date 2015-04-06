### Example of a return of get Author profile by Author ID:
##### url: `http://cmput410project15.herokuapp.com/main/author/d18d162edc7b11e4a9e84ceb427382e1/` (This exact Author may not be in the most up-to-date version of the server, this is just an example)
##### curl example: curl -u user:pass http://cmput410project15.herokuapp.com/main/author/d18d162edc7b11e4a9e84ceb427382e1/
##### return:
```javascript
{"author": [
    {"id": "d18d162edc7b11e4a9e84ceb427382e1",
    "url": "cmput410project15.herokuapp.com/main/author/d18d162edc7b11e4a9e84ceb427382e1", 
    "host": "cmput410project15.herokuapp.com",
    "displayname": "ashley"
    }
]}
```