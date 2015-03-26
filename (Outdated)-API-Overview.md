# API is very likely to change
###### Some of these calls will need authentication
###Author

| CALL | URL     | Description      | Output Example  |
| ---- | ------- | ---------------- | ----------------|
| GET  | `/author/posts` | Gets all posts that are visible to authenticated user.|[Post](https://github.com/TeamUACS1/410Project/wiki/API---Post-example)| authenticated user can see.|
| GET  | `/author/<AUTHOR_ID>` | Gets information about the author with id = AUTHOR_ID.|[Author](https://github.com/TeamUACS1/410Project/wiki/API---Author-Example)|
| GET  | `/author/<AUTHOR_ID>/posts` | Gets all the posts made from author with id = AUTHOR_ID that the|[Post](https://github.com/TeamUACS1/410Project/wiki/API---Post-example)| authenticated user can see.|

###Posts

| CALL | URL     | Description      | Output Example  |
| ---- | ------- | ---------------- | ----------------| 
| GET  | `/posts` | Gets all of the public posts.| [Post](https://github.com/TeamUACS1/410Project/wiki/API---Post-example)|
| GET  | `/posts/<post_id>` | Gets access to a single post with id = POST_ID|[Post](https://github.com/TeamUACS1/410Project/wiki/API---Post-example)|
| POST | `/posts/<post_id>` | Inserts a post with id = POST_ID|[Post](https://github.com/TeamUACS1/410Project/wiki/API---Post-example)|
| PUT  | `/posts/<post_id>` | Inserts/updates a post with id = POST_ID|[Post](https://github.com/TeamUACS1/410Project/wiki/API---Post-example)|

###Friends

| CALL | URL     | Description      | Output Example  |
| ---- | ------- | ---------------- | ----------------|
| GET  | `/friends/<AUTHOR_ID1>/<AUTHOR_ID2>` | Checks if author1 with id = AUTHOR_ID1 is friends of author2 with id = AUTHOR_ID2.|[Friend](https://github.com/TeamUACS1/410Project/wiki/API---Friend-Example)|
| GET  | `/friends/<AUTHOR_ID>` | Gets the friends of an author with id = AUTHOR_ID.|[Author](https://github.com/TeamUACS1/410Project/wiki/API---Author-Example)|
| POST  | `/friendrequest` | makes a friend request locally (unfriending is done locally)|[Friend](https://github.com/TeamUACS1/410Project/wiki/API---Friend-Example)|