* OAuth2.0 の Resource Owner Password Credentials Grant に準拠
  - [RFC 6749](https://tools.ietf.org/html/rfc6749)
  - scope は無視
  - refresh token は無視

# Create access token
```http
POST /api/v1/auth
```

* Parameters (`application/x-www-form-urlencoded`)

| Attribute    | Type   | Description                   |
| ------------ | ------ | ----------------------------- |
| `grant_type` | string | Grant type (`"password"`)     |
| `username`   | string | User identifier of credential |
| `password`   | string | Password of credential        |

* Response (`application/json`)

| Attribute      | Type    | Description                               |
| -------------- | ------- | ----------------------------------------- |
| `access_token` | string  | Generated access token                    |
| `token_type`   | string  | Token type (`"bearer"`)                   |
| `expires_in`   | integer | The lifetime of access token (in seconds) |

# Generate Access Token
* Use JSON Web Token

## Claims Format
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

Private Claim (access token):

| Attribute | Type | Description | Value |
|:---------:|:----:|:-----------:|:-----:|
| `user_id` | integer | User ID | `1` |
| `scope` | string[] | Scope of the token (optional) | `[ "read", "write" ]` |

## memo
* トークンのブラックリスト・ホワイトリストについては当面は無視
  - トークン漏洩の対策として生存期間を短くする→リフレッシュトークンも必要？
* Git側の認証について
  - とりあえず現状はBasic認証を使用
    + credential helper を使ってるとはいえ，パスワードを毎回サーバに送信するのは望ましくない？
    + Personal Access Tokenを使用可能にする（GitHub方式）のはどうか？
