url: http://cmput410project15.herokuapp.com/main/author/posts
### Example of a return of get post visible to current author:
##### url: `http://cmput410project15.herokuapp.com/main/author/posts` (This example result may not be in the most up-to-date version of the server, this is just an example)
##### curl example: curl -u user:pass http://cmput410project15.herokuapp.com/main/author/posts

##### return:

```javascript
{"posts":
    [{"content-type": "",
    "origin": "", 
    "comments": [], 
    "title": "work",
    "description": "please", 
    "source": "",
    "guid": "03d3fa38d1bb11e4b41d4ceb427382e1",
    "content": "!!!!!!!!!!!!!!!!!!!!!!!\r\n", 
    "author": 
        {"host": "cmput410project15.herokuapp.com", 
        "id": "e76a5a0ed1ba11e4b1774ceb427382e1",
        "url": "cmput410project15.herokuapp.com/main/author/e76a5a0ed1ba11e4b1774ceb427382e1", 
        "displayname": "ashley"}, 
    "visability": "PUBLIC",
    "pubdate": "2015-03-24"},

...

    {"content-type": "", 
    "origin": "", 
    "comments": [], 
    "title": "hi", 
    "description": "idk", 
    "source": "", 
    "guid": "2dcc39b4d26911e49b464ceb427382e1",
    "content": "idc",
    "author": 
        {"host": "cmput410project15.herokuapp.com", 
        "id": "e76a5a0ed1ba11e4b1774ceb427382e1", 
        "url": "cmput410project15.herokuapp.com/main/author/e76a5a0ed1ba11e4b1774ceb427382e1",
        "displayname": "ashley"}, 
    "visability": "PRIVATE",
    "pubdate": "2015-03-24"}
]}

```