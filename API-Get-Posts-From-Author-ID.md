### Example of a return of get post by Author ID:
##### url: `http://cmput410project15.herokuapp.com/main/author/9ef25d96d26711e48f434ceb427382e1/posts` (This query may not be in the most up-to-date version of the server, this is just an example)
##### curl example: curl -u user:pass http://cmput410project15.herokuapp.com/main/author/0/posts

##### return:

```javascript
{"posts":[{
    "comments": [],
    "description": "hi",
    "visability": "PUBLIC", 
    "title": "hi", 
    "content": "hi",
    "origin": "",
    "guid": "f21894a2d26911e4b2a44ceb427382e1",
    "content-type": "",
    "author": {
        "url": "cmput410project15.herokuapp.com/main/author/9ef25d96d26711e48f434ceb427382e1", 
        "host": "cmput410project15.herokuapp.com",
        "id": "9ef25d96d26711e48f434ceb427382e1", 
        "displayname": "boo"},
    "pubdate": "2015-03-24", 
    "source": ""
}]}
```