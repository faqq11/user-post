# Post API Spec

## Create Post

Endpoint: POST /api/posts

Headers:

- authorization: token

Request Body:

```json
{
  "caption": "My first post",
  "hashtag": "#travel #photography"
}
```

Response Body (Success):

```json
{
  "data": {
    "id": 1,
    "caption": "My first post",
    "hashtag": "#travel #photography",
    "userId": 1
  }
}
```

Response Body (Failed):

```json
{
  "errors": "Unauthorized"
}
```

## Get All Posts

Endpoint: GET /api/posts

Headers:

- authorization: token

Response Body (Success):

```json
{
  "data": [
    {
      "id": 1,
      "caption": "My first post",
      "hashtag": "#travel #photography",
      "userId": 1
    },
    {
      "id": 2,
      "caption": "Another post",
      "hashtag": "#nature",
      "userId": 2
    }
  ]
}
```

Response Body (Failed):

```json
{
  "errors": "Unauthorized"
}
```

## Get Post By ID

Endpoint: GET /api/posts/:id

Headers:

- authorization: token

Response Body (Success):

```json
{
  "data": {
    "id": 1,
    "caption": "My first post",
    "hashtag": "#travel #photography",
    "userId": 1
  }
}
```

Response Body (Failed):

```json
{
  "errors": "Post not found"
}
```

## Get Posts by User ID

Endpoint: GET /api/posts/user/:userId

Headers:

- authorization: token

Response Body (Success):

```json
{
  "data": [
    {
      "id": 1,
      "caption": "My first post",
      "hashtag": "#travel #photography",
      "userId": 1
    },
    {
      "id": 3,
      "caption": "My second post",
      "hashtag": "#food",
      "userId": 1
    }
  ]
}
```

Response Body (Failed):

```json
{
  "errors": "User not found"
}
```

## Update Post

Endpoint: PUT /api/posts/:id

Headers:

- authorization: token

Request Body:

```json
{
  "caption": "Updated caption",
  "hashtag": "#updated #tags"
}
```

Response Body (Success):

```json
{
  "data": {
    "id": 1,
    "caption": "Updated caption",
    "hashtag": "#updated #tags",
    "userId": 1
  }
}
```

Response Body (Failed):

```json
{
  "errors": "Post not found"
}
```

## Delete Post

Endpoint: DELETE /api/posts/:id

Headers:

- authorization: token

Response Body (Success):

```json
{
  "data": {
    "message": "Post deleted successfully"
  }
}
```

Response Body (Failed):

```json
{
  "errors": "Post not found"
}
```
