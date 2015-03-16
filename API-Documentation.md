# API is very likely to change
###### Some of these calls will need authentication
###Author

| CALL | URL     | Description      |
| ---- | ------- | ---------------- |
| GET  | `/author/posts` | Gets all posts that are visible to authenticated user.|
| GET  | `/author/<AUTHOR_ID>` | Gets information about the author with id = AUTHOR_ID.|
| GET  | `/author/<AUTHOR_ID>/posts` | Gets all the posts made from author with id = AUTHOR_ID that the authenticated user can see.|

###Posts

| CALL | URL     | Description      |
| ---- | ------- | ---------------- |
| GET  | `/posts` | Gets all of the public posts.|
| GET  | `/posts/<post_id>` | Gets access to a single post with id = POST_ID|
| POST | `/posts/<post_id>` | Inserts a post with id = POST_ID|
| PUT  | `/posts/<post_id>` | Inserts/updates a post with id = POST_ID|

###Friends

| CALL | URL     | Description      |
| ---- | ------- | ---------------- |
| GET  | `/friends/<AUTHOR_ID1>/<AUTHOR_ID2>` | Checks if author1 with id = AUTHOR_ID1 is friends of author2 with id = AUTHOR_ID2.|
| GET  | `/friends/<AUTHOR_ID>` | Gets the friends of an author with id = AUTHOR_ID.|
| POST  | `/friendrequest` | makes a friend request locally (unfriending is done locally)|