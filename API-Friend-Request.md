### Example of a return of friend request:
##### url: `https://cmput410project15.herokuapp.com/main/friendrequest` (This query may not be in the most up-to-date version of the server, this is just an example)
##### curl example: curl https://cmput410project15.herokuapp.com/main/friendrequest  -X POST  -H "Content-Type: application/json"  -H "Accept: */*"  -d '{"query":"friendrequest","author":{"id":"0","host":"http://127.0.0.1:8000/","displayname":"Greg"},"friend": {"id":"ef6728777e36445d8d45d9d5125dc4c6","host":"http://127.0.0.1:8000/","displayname":"Lara","url":"http://127.0.0.1:8000/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e"}}''


##### return:
either added or already friends