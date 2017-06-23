## containers
* `gallium`
  - HTTPアプリケーションサーバ + SSHサーバ
  - `AuthorizationKeysCommand` 経由で公開鍵情報を取得する
    - `openssh-server`
    - `git` (`git-shell` が必要）
    - `AuthorizationKeysCommand` 用のコマンド（後で作る）
  - リポジトリのデータは `/data` にマウント
* `db`
  - PosrgreSQL
  - 今は公開鍵情報のみ
* `dev`
  - 開発用コンテナ

## 手順
Setup
```console
$ docker-compose up -d      # コンテナ起動
$ ./scripts/diesel.sh setup # DB初期化
```

Build
```console
$ ./scripts/build.sh
```

Update migration schema
```console
$ diesel migration generate ...
$ edit migrations/...
$ ./scripts/mkschema.sh  # regenerate src/schema.rs
```