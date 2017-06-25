# Authentication

## Create access token
```
POST /auth
Content-Type: application/json
{
  "username": "user1",
  "password": "pass1"
}
```
```
201 Created
Content-Type: application/json
{
  "access_token": "xxxxxxxxxxxx"
}
```

## Access protected resources without access token

```
POST /projects
Content-Type: application/json
{
  "name": "awesome-project",
  "description": "Awesome projects",
  "scope": "private"
}
```

```
HTTP 401 Unauthorized
Content-Type: application/json
WWW-Authenticaion: Bearer realm="Access token"
{
  "code": 401,
  "message": "Access token is required in header"
}
```

## Access protected resources with access token
```
POST /projects
Authorization: Bearer xxxxxxxxxxxxxx
Content-Type: application/json
{
  "name": "awesome-project",
  "description": "Awesome projects",
  "scope": "private"
}
```



# SSH Keys API
```
GET /keys
GET /keys/:id
POST /keys/:id
DELETE /keys:/id
```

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
```

# Repositories API
```
GET /projects/:id/repository
```