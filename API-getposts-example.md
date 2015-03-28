### Example of a return to get all public posts:
##### url: `http://cmput410project15.herokuapp.com/main/getposts/` 
(This output may not be the most up-to-date version of the server, this is just an example)
##### curl example: curl -u user:pass http://cmput410project15.herokuapp.com/main/getposts/` 

##### return:
```javascript
{"posts": [{
    "guid": "03d3fa38d1bb11e4b41d4ceb427382e1",
    "visability": "PUBLIC",
    "content": "!!!!!!!!!!!!!!!!!!!!!!!\r\n", 
    "pubdate": "2015-03-24",
    "title": "work",
    "comments": [],
    "content-type": "", 
    "origin": "",
    "source": "",
    "author":
        {"host": "cmput410project15.herokuapp.com",
        "url": "cmput410project15.herokuapp.com/main/author/e76a5a0ed1ba11e4b1774ceb427382e1",
        "displayname": "ashley",
        "id": "e76a5a0ed1ba11e4b1774ceb427382e1"}, 
        "description": "please"},
    {"guid": "48ca2f0cd1bd11e4b42d4ceb427382e1", 
    "visability": "PUBLIC",
    "content": "hi",
    "pubdate": "2015-03-24", 
    "title": "hi", 
    "comments": [], 
    "content-type": "", 
    "origin": "", 
    "source": "", 
    "author": 
        {"host": "cmput410project15.herokuapp.com",
        "url": "cmput410project15.herokuapp.com/main/author/e76a5a0ed1ba11e4b1774ceb427382e1",
        "displayname": "ashley",
        "id": "e76a5a0ed1ba11e4b1774ceb427382e1"},
        "description": "hi"},
    {"guid": "60493934d1bd11e488b74ceb427382e1",
    "visability": "PUBLIC", 
    "content": "public", 
    "pubdate": "2015-03-24", 
    "title": "this",
    "comments": [], 
    "content-type": "",
    "origin": "", 
    "source": "",
    "author":
        {"host": "cmput410project15.herokuapp.com",
        "url": "cmput410project15.herokuapp.com/main/author/e76a5a0ed1ba11e4b1774ceb427382e1",
        "displayname": "ashley",
        "id": "e76a5a0ed1ba11e4b1774ceb427382e1"},
        "description": "is"}, 
    {"guid": "f21894a2d26911e4b2a44ceb427382e1", 
    "visability": "PUBLIC",
    "content": "hi", 
    "pubdate": "2015-03-24",
    "title": "hi",
    "comments": [], 
    "content-type": "",
    "origin": "",
    "source": "",
    "author": 
        {"host": "cmput410project15.herokuapp.com", 
        "url": "cmput410project15.herokuapp.com/main/author/9ef25d96d26711e48f434ceb427382e1",
        "displayname": "boo", 
        "id": "9ef25d96d26711e48f434ceb427382e1"},
    "description": "hi"}
]}