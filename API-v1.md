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


# Users API
```
GET /users
GET /users/:id
POST /users
```

# Projects API
```
GET /projects
GET /projects/:id
POST /projects
DELETE /projects/:id
```

# Repositories API
```
GET /projects/:id/repository
```