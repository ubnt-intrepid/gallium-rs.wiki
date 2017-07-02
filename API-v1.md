# General
* 時刻フォーマット: `Sat Jul  1 16:20:27 2017`
* Content type of request body is `application/json`
* Error format:
  ```json
  {
    "error": "server_error",
    "error_description": "Some message"
  }
  ```

# Users API
## List users
```http
GET /users
```

```json
[
  {
    "id": 1,
    "name": "user1",
    "created_at": "Sat Jul  1 16:20:27 2017"
  }
]
```

## Get a single user
```http
GET /users/:id
```
```json
{
  "id": 1,
  "name": "user1",
  "created_at": "Sat Jul  1 16:20:27 2017"
}
```

## Create a new user
```http
POST /users

{
  "name": "user1",
  "screen_name": "User 1",
  "password": "user1"
}
```

Parameters:

* `name` - username (required)
* `password` - password (required)
* `screen_name` - screen name of user (optional)


# Projects API

## List projects
```
GET /projects
```

## Get a single project
```
GET /projects/:id
```

## Create a new project
```
POST /projects
```

## Remove a project
```
DELETE /projects/:id
```


# Repositories API
Note: recursive tree has not supported yet.

## Response Types
* `TreeEntry`
  ```json
  {
    "id": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "name": "README.md",
    "type": "blob",
    "filemode": "100644"
  }
  ```

* `Blob`
  ```json
  {
    "size": 38,
    "encoding": "base64",
    "content": "YXBwOgogIGltYWdlOiBnaXRsYWIvZ2l0bGFiLWNlOmxhdGVzdAo=",
    "sha": "e5a5d8dd53ddba7f3ccc105938e16406b4f4a50e"
  }
  ```

## List repository tree
Get a list of repository files and directories in the repository.

```
GET /projects/:id/repository/tree
```

## Get a blob from repository

```http
GET /projects/:id/repository/blobs/:sha
```

```http
GET /projects/:id/repository/blobs/:sha/raw
```

# SSH Keys API
SSH Keys API (`/keys`) provides endpoints to access SSH keys.

## Response type
Name: `PublicKey`

Attributes:

| Attribute | Type | Description |
|:---------:|:----:|:-----------:|
| `id` | integer | The ID of SSH key |
| `created_at` | string | Time instance when the SSH key was created |
| `user_id` | integer | The User ID linked with the SSH key |
| `title` | string | Title of the SSH key |
| ` key` | string | Body of the SSH key |

## List SSH Keys
Get a list of all user's SSH keys.
```
GET /keys
```
Parameters:
- none

Response:
- a list of `PublicKey`s

## Get single SSH key
```
GET /keys/:id
```
Parameters:

| Attribute | Type | Description |
|:---------:|:----:|:-----------:|
| `id` | integer | The ID of SSH key |

Response:
- a `PublicKey`

## Create SSH key
```
POST /keys/:id
```
Parameters:

| Attribute | Type | Description |
|:---------:|:----:|:-----------:|
| `id` | integer | The ID of SSH key |
| `user_id` | integer | |
| `title` | string | |
| `key` | string | |

## Remove SSH key
```
DELETE /keys:/id
```
Parameters:

| Attribute | Type | Description |
|:---------:|:----:|:-----------:|
| `id` | integer | The ID of SSH key |
