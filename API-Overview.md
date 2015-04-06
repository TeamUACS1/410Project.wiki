# API is very likely to change
###### Some of these calls will need authentication
###Author

| CALL | URL Endpoint| Description      | Information and Example |
| ---- | ----------- | ---------------- | ------------------------|
| GET  | `main/author/posts` | Gets all posts that are visible to authenticated user.|[Wiki](https://github.com/TeamUACS1/410Project/wiki/API-Get-Posts-Visible-to-Current-User)| authenticated user can see.|
| GET  | `main/author/<AUTHOR_ID>/posts` | Gets all the posts made from author with id = AUTHOR_ID that the authenticated user can see.|[Wiki](https://github.com/TeamUACS1/410Project/wiki/API-Get-Posts-From-Author-ID)|
| GET  | `main/author/<AUTHOR_ID>` | Gets the profile of an author with given author ID.|[Wiki](https://github.com/TeamUACS1/410Project/wiki/API-Get-Author-Profile-by-Author-ID)| 
| GET  | `main/author/all` | Gets all the authors on the server,|[Wiki](https://github.com/TeamUACS1/410Project/wiki/API-Get-All-Author-Profiles)|

###Posts

| CALL | URL Endpoint| Description      | Information and Example |
| ---- | ----------- | ---------------- | ------------------------| 
| GET  | `/main/getposts/` | Gets all of the public posts.| [Wiki](https://github.com/TeamUACS1/410Project/wiki/API-Getposts-example)|
| GET  | `/main/posts/<post_id>/` | Gets access to a single post with id = POST_ID|[Wiki](https://github.com/TeamUACS1/410Project/wiki/API-Get-Post-By-Post-ID)|

###Friends

| CALL | URL Endpoint| Description      | Information and Example  |
| ---- | ----------- | ---------------- | -------------------------|
| GET  | `main/friends/<AUTHOR_ID1>/<AUTHOR_ID2>` | Checks if author1 with id = AUTHOR_ID1 is friends of author2 with id = AUTHOR_ID2.|[Wiki](https://github.com/TeamUACS1/410Project/wiki/API-Is-Friend-Example)|
| POST | `main/friends/<AUTHOR_ID>` | Gets the friends of an author with id = AUTHOR_ID.|[Wiki](https://github.com/TeamUACS1/410Project/wiki/API-Friends-of-Author-Example)|
| POST  | `main/friendrequest` | makes a friend request locally (unfriending is done locally)|[Wiki](https://github.com/TeamUACS1/410Project/wiki/API-Friend-Request)