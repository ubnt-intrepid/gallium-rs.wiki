# memo
* API側の認証はアクセストークンを使用
  - トークンの生成にはJWTを使用
    + JWT本体はDBに保存しない（ブラックリストにjtiを保存することなどはありうる）
  - トークン生成用のエンドポイントにユーザ名とパスワードを投げるとトークンを返す
    + OAuthに従うのが望ましいが面倒なので当面は無視
  - トークンのブラックリスト・ホワイトリストについては当面は無視
    - トークン漏洩の対策として生存期間を短くする→リフレッシュトークンも必要？
* Git側の認証について
  - とりあえず現状はBasic認証を使用
    + credential helper を使ってるとはいえ，パスワードを毎回サーバに送信するのは望ましくない？
    + Personal Access Tokenを使用可能にする（GitHub方式）のはどうか？

# Claims Format
* [RFC 7519](https://tools.ietf.org/html/rfc7519#section-4) に準拠
* Private Claim は `serde_json::Value` で保存
  - JWTの部分だけミドルウェア化しやすい

Registered Claim:

| Attribute | Type | Description | Value |
|:---------:|:----:|:-----------:|:-----:|
| `jti` | string | tokenの一意性を担保するID値 | `uuid()` |
| `iss` | string | tokenの発行者 | `"http://localhost:3000/"` |
| `aud` | string[] | tokenの利用者 | `["http://localhost:3000/"]` |
| `iat` | integer | tokenの発行日時 | `now()` |
| `nbf` | integer | tokenの使用開始日時 | `now()` |
| `exp` | integer | tokenの失効日時 | `now() + lifetime_of_token` |
| `sub` | string | tokenの用途 | `"access_token"` |
| `priv` | object | User defined claims (see below) | `{ ... }` |

Private Claim (access token):

| Attribute | Type | Description | Value |
|:---------:|:----:|:-----------:|:-----:|
| `user_id` | integer | User ID | `1` |
| `scope` | string[] | Scope of the token (optional) | `[ "read", "write" ]` |

Private Claim (refresh token):

| Attribute | Type | Description | Value |
|:---------:|:----:|:-----------:|:-----:|
| `user_id` | integer | User ID | `1` |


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
