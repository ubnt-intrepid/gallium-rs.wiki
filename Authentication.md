# memo
* 認証はアクセストークンを用いる
  - トークンの生成にはJWTを使用し、JWT本体はDBに保存しない
    + ブラックリストにjtiを保存することなどはありうる
* トークン生成用のエンドポイントにユーザ名とパスワードを投げるとトークンを返す
  - OAuthに従うのが望ましいが面倒なので当面は無視
* Git側の認証について
  - Basic認証

# Authentication Flow

## アクセストークンの生成

```http
POST /api/v1/auth HTTP/1.1
Host: localhost:3000
Content-Type: application/json

{
  "username": "user1",
  "password": "pass1"
}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "access_token": "xxxxxxxxxxxx"
}
```

## Access protected resources with access token
```http
POST /api/v1/projects HTTP/1.1
Host: localhost:3000
Authorization: Bearer xxxxxxxxxxxxxx
Content-Type: application/json

{
  "name": "awesome-project",
  "description": "Awesome projects",
  "scope": "private"
}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": 4,
  "name": "awesome-project",
  "description": "Awesome projects",
  "scope": "private",
  "user": {
    "id": 2,
    "name": "user2"
  },
  "http_repo_url": "http://localhost:3000/user2/awesome-project.git",
  "ssh_repo_url": "ssh://git@localhost:10022/user2/awesome-project.git"
}
```
