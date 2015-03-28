### Example of a return that checks if two users are friends:
##### url: `http://cmput410project15.herokuapp.com/main/friends/9ef25d96d26711e48f434ceb427382e1/e76a5a0ed1ba11e4b1774ceb427382e1` (This exact friendship may not be in the most up-to-date version of the server, this is just an example)
##### curl example: curl -u user:pass http://cmput410project15.herokuapp.com/main/friends/9ef25d96d26711e48f434ceb427382e1/e76a5a0ed1ba11e4b1774ceb427382e1
##### return:

```javascript
{
    "query": "friends""authors": ["9ef25d96d26711e48f434ceb427382e1","e76a5a0ed1ba11e4b1774ceb427382e1"], 
    "friends": "YES" 
}:
```