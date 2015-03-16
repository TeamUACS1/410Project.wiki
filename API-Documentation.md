# API is very likely to change
###### Some of these calls will need authentication
###Author

| CALL | URL     | Description      |
| ---- | ------- | ---------------- |
| GET  | `/author/<author_id>` | Gets information about the author from the author's id.|
| GET  | `/author/<author_id>/posts` | Gets all the posts from the author's id.|

###Posts

| CALL | URL     | Description      |
| ---- | ------- | ---------------- |
| GET  | `/posts` | Gets all of the public posts.|

###Friends

| CALL | URL     | Description      |
| ---- | ------- | ---------------- |
| GET  | `/friends/<author_id1>/<author_id2>` | Checks if two users are friends.|
| GET  | `/friends/<author_id>` | Gets the friends of an Author.|
| POST  | `/friendrequest` | makes a friend request locally (unfriending is done locally)|