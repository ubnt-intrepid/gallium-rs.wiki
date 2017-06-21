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

## 手順
Setup
```console
$ cp .env.sample .env
$ docker-compose up -d
$ ./scripts/diesel.sh setup
```

Build
```console
$ ./scripts/build.sh
$ docker-compose restart gallium
```

## TODO
- [x] dotenv 経由で設定を読み込む
- [x] 開発（ビルド、各種ツールの実行）用コンテナ？