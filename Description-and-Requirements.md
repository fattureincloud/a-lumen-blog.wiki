- [Data structure](#data-structure)
  - [User](#user)
  - [Post](#post)
  - [Comment](#comment)
- [Required endpoints](#required-endpoints)
- [Error handling](#error-handling)
- [Authentication](#authentication)


## Data structure
The structure of our blog is based on three entities:
- User
- Post
- Comment

To store data we will use a MySQL database: each entity will have a dedicated table (eg. `users` for User entity).

### User

| Property     | Type               | Default | Unique | Notes                                                                  |
| ------------ | ------------------ | ------- | ------ | ---------------------------------------------------------------------- |
| id           | unsigned int       |         | yes    | Incremental                                                            |
| first_name   | string             | null    | no     |                                                                        |
| last_name    | string             | null    | no     |                                                                        |
| email        | string             |         | yes    | Must be a valid email                                                  |
| password     | string             |         | no     | Don't save the clear password on DB, use Hash facade provided by Lumen |
| api_token    | string(64)         |         | yes    | Random generated string used as API token                              |
| picture      | string             | null    | no     | Will contain the URL of the picture                                    |
| subscription | enum(free,premium) | free    | no     |                                                                        |
| created_at   | timestamp          |         | no     | Generated and handled by Lumen model                                   |
| updated_at   | timestamp          |         | no     | Generated and handled by Lumen model                                   |

### Post

| Property   | Type         | Default | Unique | Notes                                |
| ---------- | ------------ | ------- | ------ | ------------------------------------ |
| id         | unsigned int |         | yes    | Incremental                          |
| user_id    | unsigned int |         | no     | Foreign key to users.id              |
| title      | string       |         | no     |                                      |
| content    | string       |         | no     |                                      |
| created_at | timestamp    |         | no     | Generated and handled by Lumen model |
| updated_at | timestamp    |         | no     | Generated and handled by Lumen model |

### Comment

| Property   | Type         | Default | Unique | Notes                                |
| ---------- | ------------ | ------- | ------ | ------------------------------------ |
| id         | unsigned int |         | yes    | Incremental                          |
| user_id    | unsigned int |         | no     | Foreign key to users.id              |
| post_id    | unsigned int |         | no     | Foreign key to posts.id              |
| content    | string       |         | no     |                                      |
| created_at | timestamp    |         | no     | Generated and handled by Lumen model |
| updated_at | timestamp    |         | no     | Generated and handled by Lumen model |

***

## Required endpoints

| Endpoint                   | Type   | Description                                                                                                                             | Requires authentication |
| -------------------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| /posts                     | GET    | Returns a list posts, with comments number and base creator info (id, email, first_name, last_name, full_name and picture).             | no                      |
| /posts/{postId}            | GET    | Return details of a post, with base creator info. You can specify whether or not to load post's comments using comments=1 as parameter. | no                      |
| /posts                     | POST   | Allows you to create a new post. Returns the same response as a GET on a single post.                                                   | yes                     |
| /posts/{postId}            | PUT    | Allows you to edit a post you own. Returns the same response as a GET on a single post.                                                 | yes                     |
| /posts/{postId}            | DELETE | Allows you to delete a post you own. Returns an empty response ([])                                                                     | yes                     |
| /comments?post_id={postId} | GET    | Returns information about comments of a single post specified by ID, with base creator info.                                            | no                      |
| /comments/{commentId}      | GET    | Returns information about a single comment specified by ID, with base creator info.                                                     | no                      |
| /comments                  | POST   | Allows you to add a comment on a post. Returns the same response as a GET on a single comment.                                          | yes                     |
| /comments/{commentId}      | PUT    | Allows you to edit a comment you own on a post. Returns the same response as a GET on a single comment.                                 | yes                     |
| /comments/{commentId}      | DELETE | Allows you to delete a comment you own. Returns an empty response ([])                                                                  | yes                     |
| /auth/register             | POST   | Allows you to register to the blog as a user.                                                                                           | no                      |
| /auth/login                | POST   | Allows you to retrieve your access_token using email and password.                                                                      | no                      |

**N.B.:** use all the features of the Lumen templates you have available to achieve the required result for the various endpoints. Among these certainly play an important role Middlewares and Relationships and, in some cases, Mutators and Accessors.
> What would you use Middleware for? What about Relationships? While Mutators when we could use them?

**Additional hint:** Eloquent, the ORM used in Lumen, is stupid: don't expect it to perform joins between entities. Instead, it will make separate queries for each entity, filtering for the keys in the relationship.
You might want to have middleware that logs queries, so that you can monitor how the extractions occur, especially in lists, and optimize them using [eager loading](https://laravel.com/docs/8.x/eloquent-relationships#eager-loading).

***

## Error handling

Use the Exception Handler for handling errors of any kind with these error codes:
- 422 request payload validation error
- 404 resource not found
- 405 method not allowed
- 401 unauthorized
- 409 other uncategorized reasons
- 500 other unhandled and unexpected server errors

***

## Authentication
Use API Request Headers to pass the access token (`api_token`) as the value of the `Authorization` header.

***

**Well done!**   
If you've made it this far then you'll have a basic API service ready to handle the backend of a blog.   
Take your time to review any unclear points and refactor the code you've written so far and buckle up, because in the [bonus section](Bonus-steps) you'll find new technologies and new ideas that will make your project ready for production!