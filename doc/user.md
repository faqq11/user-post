# User API Spec

## Register

Endpoint: POST /api/register

Request Body:

```json
{
  "username": "user",
  "password": "12345"
}
```

Response Body (Success):

```json
{
  "data": {
    "username": "user"
  }
}
```

Response Body (Failed):

```json
{
  "errors": "Username already registered"
}
```

## Login

Endpoint: POST /api/login

Request Body:

```json
{
  "username": "user",
  "password": "12345"
}
```

Response Body (Success):

```json
{
  "data": {
    "username": "user",
    "access_token": "jwt_token"
  }
}
```

Response Body (Failed):

```json
{
  "errors": "Invalid credential"
}
```

## Get All User

Endpoint: GET /api/users

Headers:

- authorization: token

Response Body (Success):

```json
{
  "data": [
    {
      "username": "user"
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

## Get User By ID

Endpoint: GET /api/users/:id

Headers:

- authorization: token

Response Body (Success):

```json
{
  "data": {
    "id": "1",
    "username": "user"
  }
}
```

Response Body (Failed):

```json
{
  "errors": "User not found"
}
```

## Update User

Endpoint: PUT /api/users/:id

Headers:

- authorization: token

Request Body:

```json
{
  "username": "user_updated"
}
```

Response Body (Success):

```json
{
  "data": {
    "id": "1",
    "username": "user_updated"
  }
}
```

Response Body (Failed):

```json
{
  "errors": "User not found"
}
```

## Delete User

Endpoint: DELETE /api/users/:id

Headers:

- authorization: token

Response Body (Success):

```json
{
  "data": {
    "message": "User deleted successfully"
  }
}
```

Response Body (Failed):

```json
{
  "errors": "User not found"
}
```
