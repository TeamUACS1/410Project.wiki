### Example of a return of get post by post ID:
##### url: `http://cmput410project15.herokuapp.com/main/posts/03d3fa38d1bb11e4b41d4ceb427382e1/` (This exact post may not be in the most up-to-date version of the server, this is just an example)
##### curl example: curl -u user:pass http://cmput410project15.herokuapp.com/main/posts/03d3fa38d1bb11e4b41d4ceb427382e1/
##### return:
```javascript
{"posts": [
    {"origin": "",
    "visability": "PUBLIC",
    "description": "please",
    "pubdate": "2015-03-24",
    "title": "work",
    "author":
        {"id": "e76a5a0ed1ba11e4b1774ceb427382e1",
        "host": "cmput410project15.herokuapp.com",
        "displayname": "ashley", "url": "cmput410project15.herokuapp.com/main/author/e76a5a0ed1ba11e4b1774ceb427382e1"},
        "content": "!!!!!!!!!!!!!!!!!!!!!!!\r\n",
        "guid": "03d3fa38d1bb11e4b41d4ceb427382e1",
        "source": "",
        "content-type": "",
        "comments": []
        }
]}
```